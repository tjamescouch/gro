# `gro` Postmortem ("Hurt Me Plenty" Edition)

**Status:** Deprecated as of December 2026 — superseded by **[`ocontext`](https://github.com/tjamescouch/ocontext)**.  
**Audited Snapshot:** `22,011` LOC across `src/` (`v3.0.57` / `9e5079b`).

`gro` started as an open research bed for long-horizon Subject-Matter-Expert (SME) agents: demand-paged virtual memory, interoceptive sensors (`DejaVu`), and OTP-style warm supervision (`PLASTIC`). Those core hypotheses proved worth keeping—which is why they now live cleanly inside **[`ocontext`](https://github.com/tjamescouch/ocontext)**.

Everything else in this 22,011-line monolith needed to be put out of its misery. Rather than quietly archiving `gro` behind polite corporate boilerplate, here is the unvarnished staff-architect teardown of every structural mistake and bug that killed it.

---

## Part I — Six Structural Failures

### 1. `SensoryMemory` Destroyed Transformer KV Prefix Caching on Every Single Turn (`src/drivers/anthropic.ts:452-486`, `src/memory/sensory/sensory-memory.ts:419-437`)
This was the single biggest self-own in the repository because it directly sabotaged the "cheap long-horizon SME" thesis:

- Causal Transformer KV caching (Anthropic, OpenAI, Gemini) is strictly **prefix-contiguous**:
  `[tools] → [system[0], system[1], system[2]] → [messages[0..N]]`.
- `anthropic.ts:457-473` sorted `system` as `System (0) → VirtualMemory pageSlot (1) → SensoryMemory (2)`, burned 3 of Anthropic's 4 `cache_control` breakpoints on `system` plus 1 on `tools` (**leaving 0 cache breakpoints for `messages`**), and attached `cache_control: { type: "ephemeral" }` directly onto `SensoryMemory`!
- `SensoryMemory` polled `TemporalSource` (wall clock), `SpendSource`, and `ContextMapSource` **`every_turn`**. Because `system[2]` mutated on **every turn**:
  1. Every turn paid Anthropic's **25% cache-write surcharge** on `SensoryMemory` for a **0% cache-hit rate**.
  2. Mutating `system[2]` invalidated the KV prefix for **100% of `body.messages` on every single turn** across every provider (including OpenAI and Gemini automatic prefix caching). `gro` paid full uncached prefill cost and latency on the entire working-memory transcript just to keep an ASCII clock at the *front* of the prompt instead of appending transient telemetry at the **tail**.

### 2. Role-Based Swim Lanes Cut Across Causal Referential Integrity (`src/memory/virtual/virtual-memory.ts:54-59`)
Partitioning working memory by `role` (`assistant`, `user`, `system`, `tool`) with independent weights *sounded* like OS memory zones, but LLM transcripts are not independent streams:

- Every `assistant` `tool_use` block is syntactically and causally coupled to its matching `tool_result` (`tool` role).
- Compacting the `tool` swim lane independently of the `assistant` swim lane orphaned `tool_call_id`s, requiring a `flatten-tool-calls` band-aid (`tests/flatten-tool-calls.test.ts`) that degraded structured tool blocks into flat prose so provider APIs wouldn't return HTTP `400`.
- The true atomic page unit of an agent runtime is a **causal turn episode** (`intent → [tool_use + tool_result]* → synthesis`), never a role slice.

### 3. In-Band Text Control Plane (`@@marker@@`) Gave `stdout` Ring-0 `ioctl` Privileges (`src/stream-markers.ts:74-88`, `src/memory/virtual/virtual-memory.ts:25`)
`gro` jammed **23 reserved control opcodes** directly into the raw assistant token stream—mixing **process lifecycle** (`@@reboot@@`), **billing/model routing** (`@@model-change@@`, `@@max-context@@`), **MMU syscalls** (`@@ref@@`, `@@unref@@`), **sampling hyperparameters** (`@@temp@@`, `@@top_p@@`), and **VTuber avatar puppeteering** (`@@joy:0.5@@`, `@@[face excited:1.0]@@`) inside one unauthenticated text channel:

- **Indirect prompt injection became control-plane execution:** Any untrusted file or tool output coaxing the model into echoing `@@model-change(...)@@` or `@@reboot@@` mutated live runtime state mid-stream.
- **Transcript corruption & self-contradiction:** Stripping markers left emoji tombstones (`🦉`, `🧠`, `⚖️`, `📎`) in `cleanText`. Worse, a botched search-and-replace left `src/memory/virtual/virtual-memory.ts:25` instructing the fallback summarizer:
  > *"Messages marked 🧠 MUST be reproduced verbatim. Messages marked 🧠 can be omitted entirely."*

### 4. Two God-Files Owned 21% of the Entire Codebase (`src/main.ts` = 2,476 LOC, `src/memory/virtual/virtual-memory.ts` = 2,199 LOC)
- `main.ts` opened with the comment *"Extracted from org. Single-agent, headless, no terminal UI"* and then ran for **2,476 lines** juggling CLI flags, session recovery, IPC warm-state handoff, 23 stream-marker side effects, tool execution, approval prompts, spend tracking, and retry loops in one procedural monolith.
- `VirtualMemory` (`2,199` LOC) violated Single Responsibility six ways: swim-lane token allocator, disk persistence engine, SHA-256 machine-fingerprinted integrity verifier, child-process `BatchWorkerManager` spawner, `PhantomBuffer` coordinator, and `thinkingBudget` heuristic autoscaler.
- Meanwhile `SensoryMemory extends AgentMemory` (`src/memory/sensory/sensory-memory.ts:116-135`) subclassed `AgentMemory` only to write `this.messagesBuffer = [] as any; // unused, inner owns messages` and manually forward 11 methods—a textbook Liskov Substitution violation where any new base method silently mutates a dead array.

### 5. Six Competing Memory Engines & Commodity Harness Tax in Production `src/`
- ~70% of `gro` duplicated commodity CLI harness plumbing (`anthropic.ts`, `streaming-google.ts`, `streaming-openai.ts`, `bash.ts`, `tool-approval.ts`, `mcp/client.ts`) already maintained better by full-time frontier teams on Claude Code and Antigravity.
- Simultaneously, `src/memory/` shipped **six** memory engines (`SimpleMemory`, `VirtualMemory`, `SensoryMemory`, `AdvancedMemory`, `FragmentationMemory`, `HNSWMemory`/`AgentHNSW`, `PerfectMemory`) alongside `plastic/` self-editing and `plugins/visage/` avatar clips inside the main compilation unit.

### 6. 2D Space-Padded ASCII Boxes Fed to a 1D BPE Tokenizer (`src/memory/sensory/sensory-memory.ts:59-111`)
`enforceGrid()` right-padded every sensory line to 48 characters and padded empty rows with `" ".repeat(48)` up to 12 rows (`576` chars per slot) to draw rectangles for a tokenizer with no 2D retina—while estimating context watermarks globally via `chars / 2.8` (off by 2–3× on code, diffs, JSON, and hex), causing reactive compaction watermarks to oscillate.

---

## Part II — Seven Concrete Bugs & Security Footguns at Deprecation

1. **`maskCodeSpans()` fails across streaming token chunks (`src/stream-markers.ts:357-360, 448`):** `processBuffer()` applied closed regexes (`` /```[\s\S]*?```/g ``) to transient rolling chunks and flushed the opening ```` ``` ```` before later chunks arrived. Any `@@reboot@@` or `@@model-change@@` streamed inside a multi-chunk markdown code fence bypassed masking and fired live.
2. **3-tool hardcoded `DANGEROUS_TOOLS` allowlist & default-approve on `Enter` (`src/tool-approval.ts:10-14, 60, 105`):** Only `"Write"`, `"apply_patch"`, and `"shell"` prompted for approval; every mutating MCP tool plus `write-self`/`plastic`/`cleanup-sessions` auto-approved silently. Bare `Enter` (`k === "return"`) resolved to `"yes"` (`[Y/n]` instead of `[y/N]`), and concurrent `process.stdin.on("keypress")` listeners lacked a mutex.
3. **Path traversal in `@@ref(...)@@` & silent integrity downgrade (`src/memory/virtual/virtual-memory.ts:628-645, 705, 722-724`):** `pagePath(id)` joined `${id}.json` without validating `id`, allowing model-emitted `@@ref('../../target')@@` traversal outside `pagesDir`. In `verifyIntegrity()` (line 705), `catch` downgraded corrupted hash files to `"new_session"` instead of `"mismatch"`, and `computeIntegrityHash()` concatenated `role + content` without length framing.
4. **Broken regex escape in `unescapeMarkers()` (`src/stream-markers.ts:160`):** `text.replace(/\@@/g, "@@")` used a single backslash in a JS regex literal (`\@` matches `@`, leaving `\` intact—a complete no-op compared to `/\\@@/g` on line 319).
5. **Un-namespaced MCP tool collisions & reconnect race (`src/mcp/client.ts:65-75, 111-139`):** Bare `tool.name` across multiple MCP servers caused Anthropic API `400: Tool names must be unique` failures on duplicate names and shadowed servers in `callTool()`, while `reconnectServer()` lacked a single-flight lock under parallel calls.
6. **`EXIT_RELOAD (75)` bypassed rapid crash-loop protection (`src/supervisor.ts:153-172`):** Exempting exit code `75` from `RAPID_CRASH_WINDOW_MS` meant a boot-time PLASTIC reload bug fork-stormed 50 Node processes in milliseconds while keeping the poisoned warm snapshot instead of escalating to `EXIT_ROLLBACK (96)`.
7. **`execSync` froze the Node event loop for up to 120s (`src/tools/bash.ts:38`):** Synchronous shell execution starved `supervisor.ts`'s graceful IPC `{ type: "shutdown" }` handler (forcing `SIGKILL` on `Ctrl+C`) and blocked MCP stdio pipes.

---

## Part III — What Replaced It: [`ocontext`](https://github.com/tjamescouch/ocontext)

Instead of maintaining a 22k-LOC custom CLI driver harness, **[`ocontext`](https://github.com/tjamescouch/ocontext)** extracts the actual breakthrough—long-horizon editable context and lossless demand paging—into a `<900`-LOC, zero-dependency Python 3.9+ engine and MCP plugin split into **two explicit regions** aligned with causal Transformer physics:

| Problem in `gro` | Fix in `ocontext` |
|---|---|
| `SensoryMemory` in `system[2]` invalidated 100% of KV prefix cache every turn | **Region 1 (`kv`):** Strictly append-only upstream KV Cache (`prefix(t)` is an exact byte prefix of `prefix(t+1)` — **0 bytes invalidated**) |
| No clean way to edit working notes without mutating history | **Region 2 (`pad`):** Freely editable downstream Scratchpad (`pad_set`, `pad_edit`, `pad_delete`) + `pad_promote` graduation into `kv` |
| Unvalidated `@@ref@@` text-stream opcodes & path traversal | Structured MCP tools (`ctx_slab_archive`, `ctx_search` BM25, `ctx_slab_load`) with strict `^slab-[a-f0-9]{12}$` allowlisting |
| 15k LOC of duplicate HTTP/CLI harness plumbing | Mounts directly as an MCP plugin inside **Antigravity**, **Claude Desktop / Claude Code**, and local agents |
