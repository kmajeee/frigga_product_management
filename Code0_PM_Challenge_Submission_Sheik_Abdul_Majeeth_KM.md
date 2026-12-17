# Code0 (CodeZero) — Product Management Challenge Submission

**Candidate:** Sheik Abdul Majeeth KM  
**Role:** Product Management Intern — Frigga Cloud Labs  
**Target Product:** Code0 / CodeZero AI Engineering Workspace (`frigga.code0@2.3.2`, Build 50, commit `2ffa19db`)  
**Exploration Repository:** `pallets/flask` — [https://github.com/pallets/flask](https://github.com/pallets/flask) (pinned commit `49943b5a94413a530761350f04e896f76e8d620e`, Flask `3.2.0.dev`)  
**Testing Environment:** Windows 11 x64 (`NT 10.0.26300.0`) · VS Code `1.150.0` · Git `2.56.1.windows.2` · OpenRouter `Auto (free)` via Agent `Code-Zero` (`asks first`)  
**Assessment Date:** December 2026  

---

## Executive Summary

Code0 is an AI-native engineering workspace inside VS Code built to help developers and AI coding agents understand complex software projects through repository indexing, semantic chat, feature mapping (`Functions`), module graphs (`Graph`), task planning (`Tasks`), and an integrated Git client (`Git Tree`).

To evaluate Code0 from a real developer's perspective, I explored the open-source **`pallets/flask`** repository (`Flask 3.2.0.dev`) across **28 structured test scenarios** covering onboarding, repository architecture, single-file inspection, cross-file tracing, dependency mapping, multi-turn reliability, error recovery, and IDE workflows. Across these tests, **17 passed (60.7%)** and **11 failed (39.3%)**, surfacing **9 confirmed product defects (`BUG-01`–`BUG-09`)**, **3 usability gaps (`UI-01`–`UI-03`)**, and **3 initial feature requests (`FR-01`–`FR-03`)**.

### Core Product Insight
Code0 already demonstrates strong architectural comprehension when it reads the local checkout directly—for instance, accurately detecting Flask 3.2's recent `AppContext`/`RequestContext` merge (`ctx.py`), mapping the `sansio/` separation (`Scaffold` → `App` → `Flask`), and refusing to fabricate non-existent modules (`QuantumRouter`). However, three systemic friction points undermine developer trust and efficiency:

1. **Unverified AI Claims & Self-Contradictions:** When the agent skips reading target source lines, it falls back on pre-training memory—fabricating removed APIs, inventing classes, or contradicting itself across sessions.
2. **Opaque Onboarding & Index Visibility:** Clicking "Share" in the onboarding dialog did not automatically populate the team graph or index `Functions`/`Graph`, leaving developers staring at misleading empty states with no actionable CTA.
3. **Cross-Platform Runtime & Quota Waste:** On Windows 11, the agent repeatedly attempted POSIX shell commands (`grep`, `pwd`, `ls`, `find`) that exited with errors (`exit 1` / `exit 255`), burning up to **25 tool calls and 138k tokens** on a single query and exhausting free-tier OpenRouter quotas.

Rather than proposing generic AI features that duplicate Code0's existing capabilities, this submission presents **12 prioritised product improvement opportunities**, **3 in-depth feature proposals**, and **1 complete MVP Product Requirements Document (PRD)** for the highest-impact capability: **Citation Grounding & Source Verification Engine**.

---

## 1. Product Exploration Report

### 1.1 Repository Selection Rationale (`pallets/flask`)
I chose [`https://github.com/pallets/flask`](https://github.com/pallets/flask) (`49943b5a`, `Flask 3.2.0.dev`) because it mirrors the real-world challenges of unfamiliar, actively evolving production codebases:
* **Cross-File Layering (`src/flask/` vs `src/flask/sansio/`):** Separates protocol-agnostic Sans-I/O base classes (`Scaffold`, `sansio.app.App`, `sansio.blueprints.Blueprint`) from concrete WSGI and context modules (`app.py`, `ctx.py`, `globals.py`, `sessions.py`).
* **Recent Breaking Refactors (Anti-Hallucination Benchmark):** Flask `3.2.0.dev` merged `RequestContext` into `AppContext` on a single `_cv_app` `ContextVar` and removed legacy hooks like `before_first_request`—making it an ideal test of whether Code0 reads actual repository state vs. stale LLM training weights.
* **Explicit Packaging & Rich Git History:** `pyproject.toml` defines clear runtime/optional dependencies, and merge commit `49943b5a` (`+67/-11` in `src/flask/app.py`) provides realistic history for testing `Git Tree`.

### 1.2 Surface-by-Surface Developer Walkthrough

| Code0 Surface | What Works Well | Where Developers Experience Friction |
|---|---|---|
| **Chat (`Code-Zero` Agent)** | • Accurately mapped `src/flask/` vs `sansio/` design rules (`TC-06`).<br>• Detected Flask 3.2 `AppContext` merge (`TC-18`) and `pyproject.toml` dependencies (`TC-15`).<br>• Retained multi-turn context (`TC-19`), blocked whitespace input (`TC-27`), refused non-existent `QuantumRouter` (`TC-26`), and recovered cleanly 3s after mid-stream cancellation (`TC-28`). | • Skipped file reads on cross-file traces, inventing removed `try_trigger_before_first_request_functions(ctx)` and fabricating `class LocalProxy:` inside `globals.py` (`BUG-03`).<br>• Contradicted itself between `TC-08` ("no context is popped") and `TC-20` (`ctx.pop(None)` runs in `finally`) (`BUG-02`).<br>• Missed 1 of 38 exports (`template_rendered` in `__init__.py`) and leaked raw unclosed-parenthesis narration (`BUG-09`).<br>• Ran POSIX commands (`grep`, `pwd`, `ls`, `find`) on Windows (`BUG-04`), spiking one query to 25 tools / 138k tokens and hitting OpenRouter's `61 of 50` quota warning. |
| **Onboarding & Indexing (`Files` Sidebar)** | • Auto-detected local `flask` repo in sidebar (`TC-01`), cleanly authenticated `kmmajeee@gmail.com` (`TC-02`), and rendered all 11 VS Code settings (`TC-05`).<br>• `Code Zero: Re-index a Repository` returned crisp status toast (`flask: Up to date at 49943b5`) (`TC-24`). | • Clicking **Share** on *"Share repositories from this machine with your team's graph?"* left the team graph empty and `Functions`/`Graph` unindexed until manually re-added via `+ Add a repository...` (`BUG-05`).<br>• Narrow sidebar clipped labels (`flask open here...`, `+ Add a reposito...`, `1.9m to...`, `Tod`) (`UI-01`). |
| **Functions & Graph Tabs** | • Once manually indexed, `Functions` cleanly grouped `7 FEATURES - FLASK/FASTAPI` (including `src/flask` 7 routes, `examples/celery` 5 routes, `tests` 41 files) (`TC-10`).<br>• `Graph` rendered `5 nodes · 7 edges` (`flask`, `sansio`, `json`, `celery`, `task_app`) (`TC-16`). | • Pre-index empty states (*"Nothing indexed for pallets/flask yet"*, *"Nothing to draw yet"*) lacked an inline **Index Repository** CTA button (`UI-02`).<br>• Switching from `Git Tree` to `Graph` left the `Git Tree` commit search bar (`Message \| Search commit messages...`) stuck above Graph controls (`BUG-06`). |
| **Git Tree & Inline Blame** | • Displayed branch tree (`main`, `origin/main`, remotes) and commit inspector layout (`TC-11`). | • Merge commit `49943b5a` showed `0 files changed +0 -0 / No file changes` despite Git CLI showing `src/flask/app.py \| 78 + (+67/-11)` (`BUG-01`).<br>• `LOCAL -> main` displayed a false `SQUASHED` badge on a clean clone (`BUG-01`).<br>• `COMMIT MESSAGE` column text was blank/clipped (`BUG-06`).<br>• `CodeZero: Toggle Inline Blame` executed as a silent no-op on `src/flask/ctx.py` (`BUG-07`). |
| **Tasks, Session Usage & Split-Pane** | • `Tasks` empty state clearly explained the interview-and-approve workflow (`TC-23`).<br>• `Session Usage` displayed 7d/30d/90d token trends (`TC-22`).<br>• Editor title bar `Open Chat` icon launched side-by-side view (`TC-17`). | • Split-pane Chat clipped `Show all` and `Send` buttons, wrapped the 5 top tabs into 2 rows, overlapped the mascot over token/time metadata (`UI-03`), and reported an anomalous `3,295 earlier entries` count on a single-turn thread (`BUG-08`). |

---

## 2. Problem Identification, Developer Research & Prioritised Opportunities

### 2.1 Common Challenges Developers Face in Unfamiliar or Large Codebases
1. **The AI Verification Tax:** When an AI assistant gives a confident, well-formatted answer with wrong line numbers or outdated APIs, verifying every claim manually takes nearly as long as reading the code from scratch.
2. **Stale Mental Models Across Refactors:** Large frameworks evolve rapidly (e.g., Flask 3.2 merging `RequestContext` into `AppContext`). Pre-trained LLMs default to older patterns unless strictly grounded in the local checkout.
3. **Hidden Cross-Module Blast Radius:** Developers struggle to trace how entry points (`wsgi_app`), context proxies (`globals.py`), and teardown hooks interact across modules before modifying shared logic.
4. **Opaque Tooling & Index State:** When graph or symbol views appear empty without explaining *why* (unshared vs. indexing vs. parser error), developers lose confidence in whether the workspace sees their code.
5. **Cross-Platform Environment Friction:** Tools designed around Linux/macOS assumptions (`grep`, `find`) break silently or loop inefficiently on Windows workstations, burning latency and API quotas.
6. **Fragmented Code Archaeology:** Understanding *why* a merge commit changed behavior fails when GUI Git tools show `0 files changed` on merge commits or hide commit messages.

### 2.2 Twelve Prioritised Product Improvement Opportunities

Scoring scale: **User Impact (1–5)** · **Technical Feasibility (1–5)** · **Priority Score = (Impact × 2) + Feasibility** (max 15, weighting developer impact 2× to prioritise core value).

| ID | Opportunity | Actual Developer Problem Solved | Impact (1–5) | Feasibility (1–5) | Score | Tier | Evidence Link |
|---|---|---|---|---|---|---|---|
| **PO-01** | **Citation Grounding & Source Verification Engine** | Eliminates the "AI verification tax" by validating every `file:line` and symbol claim against the AST/workspace before rendering, separating verified facts from inferences or contradictions. | 5 | 4 | **14** | **P0** | `BUG-02`, `BUG-03`, `BUG-09`, `FR-03` |
| **PO-02** | **Workspace Onboarding & Index Health Center** | Fixes silent onboarding failures where clicking Share leaves `Functions`/`Graph` empty, and exposes exact file/symbol coverage, skipped files, and one-click re-index recovery. | 5 | 4 | **14** | **P0** | `BUG-05`, `UI-02`, `TC-04`, `TC-10` |
| **PO-03** | **Cross-Platform Agent Runtime & Token Budget Guard** | Stops Windows agents from looping on failing POSIX commands (`grep`/`find`/`pwd`), saving latency and preventing 25-tool / 138k-token quota spikes. | 5 | 4 | **14** | **P0** | `BUG-04`, `FR-01`, `TC-20` |
| **PO-04** | **Pre-Edit Change Impact & Blast-Radius Analyzer** | Prevents accidental regressions before `asks first` plan approval by mapping direct callers, downstream tests, and `sansio`/sub-package constraints for any symbol slated for edits. | 5 | 3 | **13** | **P1** | `TC-06`, `TC-13`, `TC-23` |
| **PO-05** | **Merge-Commit Diff Selector & Git Tree Integrity** | Fixes `0 files changed` on merge commits (`49943b5a`) and false `SQUASHED` badges by offering First-Parent vs. Combined diff modes and fixing table/tab state isolation. | 4 | 5 | **13** | **P1** | `BUG-01`, `BUG-06`, `FR-02` |
| **PO-06** | **Responsive Split-Pane Chat & Thread Integrity** | Unblocks side-by-side coding-plus-chat workflows by preventing clipped `Send`/`Show all` buttons, fixing false `3,295 earlier entries` counters, and hiding overlapping mascots below `450px`. | 4 | 5 | **13** | **P1** | `BUG-08`, `UI-01`, `UI-03` |
| **PO-07** | **Guided Codebase Onboarding Tours** | Gives new contributors an interactive, step-by-step walkthrough (entry point → context lifecycle → routing → tests) generated from verified `Functions` and `Graph` nodes. | 4 | 4 | **12** | **P1** | `TC-06`, `TC-10`, `TC-16` |
| **PO-08** | **Click-to-Line Symbol Links & Code Block Actions** | Turns passive markdown file references into instant editor jump-to-line navigation plus one-click copy/insert-at-cursor controls. | 4 | 5 | **13** | **P1** | `TC-07`, `TC-13` |
| **PO-09** | **Diagnostic Inline Blame & Nested-Repo Discovery** | Fixes silent no-ops on `Toggle Inline Blame` in nested Git checkouts and surfaces actionable status feedback if a file is untracked or outside the active repo root. | 3 | 5 | **11** | **P2** | `BUG-07`, `TC-12` |
| **PO-10** | **Interactive Graph Filtering & Focused Sub-Graphs** | Prevents `Graph` overload in large repos by letting developers filter by module depth, hide test nodes, or expand 1-hop/2-hop neighbors of the currently active editor file. | 4 | 3 | **11** | **P2** | `TC-16` |
| **PO-11** | **Persistent Investigation Trails & Team Handoff** | Saves multi-turn architectural findings, verified citations, and open questions as shareable `.code0` investigation notes tied to a commit SHA. | 4 | 3 | **11** | **P2** | `TC-18`, `TC-19` |
| **PO-12** | **Cross-Turn Contradiction & Stale-Cache Detector** | Alerts the developer when a new answer contradicts an earlier claim in the same workspace or references a commit older than current `HEAD`. | 4 | 3 | **11** | **P2** | `BUG-02`, `TC-20` |

---

## 3. Three Selected Feature Proposals

### Feature Proposal 1 (Flagship): Citation Grounding & Source Verification Engine (`PO-01`)

* **Problem Statement:** Developers rely on Code0 to quickly understand unfamiliar modules, yet AI responses frequently skip reading target lines and fill gaps from pre-training memory—producing fabricated methods (`try_trigger_before_first_request_functions`), fake class definitions (`class LocalProxy:` inside `globals.py`), omitted exports (`template_rendered`), and direct contradictions (`BUG-02`, `BUG-03`, `BUG-09`). Without automated verification, developers must manually audit every claim, erasing AI speed gains.
* **Target Users:** Developers onboarding onto unfamiliar repos; senior engineers reviewing complex control flow; QA/maintenance engineers debugging legacy modules.
* **Proposed Solution:** Introduce a deterministic **Verification Middleware** between Code0's LLM generation and UI rendering. Every code-specific factual claim (file path, symbol name, line range, inheritance, or control-flow assertion) is checked against the local AST/symbol index and active working tree. Claims are rendered with explicit trust badges (`Verified · Working Tree`, `Verified · Commit 49943b5`, `Inferred`, or `Unverified / Not Found`), click-to-line deep links, and inline conflict flags when two statements or files disagree.
* **User Workflow:**
  1. Developer asks a codebase question in Chat (e.g., *"How does `Flask.wsgi_app` handle `should_ignore_error` cleanup?"*).
  2. Agent retrieves context and drafts an answer containing file/symbol/line claims.
  3. Verification Engine extracts references, checks `src/flask/app.py#L1653-1678`, and detects whether the agent actually read the lines.
  4. Verified claims receive green clickable `app.py:1670-1677` badges; any unsupported symbol triggers an automatic targeted file read (1 retry) or an explicit `Unverified` warning badge.
  5. Developer clicks any badge to jump directly to the exact highlighted line in VS Code.
* **Expected Benefits:** Eliminates silent hallucinations (`BUG-03`), surfaces contradictions (`BUG-02`), cuts manual code-verification time by ~30%+, and establishes Code0 as a **high-trust** engineering tool.
* **Technical Considerations & Dependencies:**
  * *Dependencies:* VS Code `TextDocument` / `Range` APIs, existing Code0 tree-sitter/AST symbol index, Git `HEAD`/working-tree diff state.
  * *Architecture:* Provider-agnostic post-processing layer (works identically on OpenRouter, Copilot, Anthropic, or local models).
  * *Latency Guard:* Run fast local regex/AST checks (<100ms) rather than a second full LLM call; trigger a lightweight targeted read only when a cited symbol fails local existence check.

---

### Feature Proposal 2: Workspace Onboarding & Index Health Center (`PO-02`)

* **Problem Statement:** During onboarding, clicking **Share** on *"Share repositories from this machine with your team's graph?"* failed to register `pallets/flask`, leaving `Functions` and `Graph` empty with vague messages (*"Nothing indexed yet"*, *"Nothing to draw yet"*) and zero guidance (`BUG-05`, `UI-02`). Furthermore, developers cannot tell whether `Chat` is answering from a complete index, partial local files, or a stale snapshot (`BUG-09`).
* **Target Users:** First-time Code0 users; multi-repo engineers; engineering leads managing shared team graphs.
* **Proposed Solution:** Replace passive empty states and silent failures with an **Index Health Center** drawer + inline empty-state CTAs:
  1. **Actionable Empty States:** Display a one-click **"Index Open Workspace (`flask`)"** button inside `Functions` and `Graph` when unindexed.
  2. **Live Health Telemetry:** Show exact metrics (`144 / 144 files parsed`, `1,640 symbols`, `0 parser errors`, `Synced to 49943b5 + 2 uncommitted edits`).
  3. **Share-to-Index Transaction Guarantee:** Atomically bind the Share confirmation action to the background indexer queue with a real-time progress bar and retry button on failure.
* **User Workflow:**
  1. Developer opens a cloned repo (`flask`) and clicks `Functions` or `Graph`.
  2. Instead of a dead-end message, Code0 shows: *"Repository not indexed yet — Indexing stays local; only symbol graph metadata syncs if shared."* + primary CTA **[Index Repository Locally]** / **[Share & Index]**.
  3. Progress indicator tracks file discovery → parsing → graph edges.
  4. Clicking the health pill in the status bar opens the Index Health Drawer showing skipped/ignored files, parser failures, and **Re-index Changed Files**.
* **Expected Benefits:** Eliminates `TC-04` onboarding drop-off, makes `Functions` and `Graph` immediately discoverable, and gives developers confidence that Code0 sees uncommitted local edits and new files.
* **Technical Considerations & Dependencies:**
  * *Dependencies:* VS Code `FileSystemWatcher` for incremental updates, existing local parser/indexer queue, VS Code Status Bar API, `.gitignore` filter telemetry.
  * *Edge Cases:* Nested Git repositories inside a parent workspace folder (like `friggacode0/flask`) must auto-register without requiring manual `+ Add a repository...` browsing.

---

### Feature Proposal 3: Cross-Platform Agent Runtime & Token Budget Guard (`PO-03`)

* **Problem Statement:** On Windows 11, the `Code-Zero` agent repeatedly emitted POSIX shell commands (`grep -n -E`, `pwd; ls`, `find ...`) that failed with `exit 1` or `exit 255`, emitted misleading `"shell is not available"` narration, and burned **25 tool calls / 138k tokens** on a single question—pushing the OpenRouter free-tier account to `61 of 50` requests (`BUG-04`, `TC-20`).
* **Target Users:** Windows developers (a massive share of VS Code users); budget-conscious individual developers on OpenRouter free/capped tiers; teams enforcing predictable AI latency and spend.
* **Proposed Solution:** Add an **OS-Aware Tool Router & Execution Guardrail** inside the Code0 agent loop:
  1. **Environment Capability Injection:** Inject OS (`win32-x64`), active shell, and available native tools into the agent system context and **disable raw POSIX shell search fallbacks** in favor of Code0's cross-platform ripgrep/VS Code search APIs.
  2. **Loop & Failure Circuit Breaker:** If two consecutive tool calls fail with the same exit signature or search error, block further retries and force native `Read`/`Search` fallback.
  3. **Token & Tool-Call Budget Guard:** Display a live turn meter (`Tool 6/12 · ~24k tokens`) and pause for user confirmation (*"Deep trace reaching 12+ tool calls — Continue or Summarize with current context?"*) before exhausting quota.
* **User Workflow:**
  1. Developer on Windows asks a multi-file question (`TC-20`).
  2. Agent Runtime routes symbol searches directly to cross-platform indexed search / built-in ripgrep (`0` failed `grep`/`pwd` calls).
  3. If an investigation exceeds a configurable soft cap (default `10` tool calls or `60k` tokens on free-tier providers), Code0 pauses with an inline card offering **[Continue Deep Search]** or **[Answer Now from Collected Evidence]**.
* **Expected Benefits:** Eliminates `exit 1`/`exit 255` tool spam on Windows, cuts wasted tokens by >60% on complex queries, speeds up response times, and protects developers from unexpected quota lockouts.
* **Technical Considerations & Dependencies:**
  * *Dependencies:* Node.js `process.platform` + VS Code `@vscode/ripgrep` binary, provider metadata (`OpenRouter` free-tier flag), existing `asks first` pause/resume agent state machine.
  * *Configurability:* Expose soft-cap thresholds in Code0 VS Code settings alongside existing `Helper Token Budget`.

---

## 4. Complete Product Requirements Document (PRD)

### Feature: Citation Grounding & Source Verification Engine (`PO-01`)
**Product:** Code0 (VS Code Extension) · **Area:** AI Chat & Verification Middleware · **Priority:** P0 · **Target Release:** MVP 1.0 (6 Weeks)

#### 4.1 Problem Statement & Objectives
* **Problem:** Developers using Code0 on unfamiliar codebases cannot tell which parts of an AI explanation are grounded in verified source files versus guessed from training memory. In testing on `pallets/flask`, skipping file reads led to fabricated methods (`try_trigger_before_first_request_functions`), fabricated class definitions (`class LocalProxy:` inside `globals.py`), omitted package exports (`template_rendered`), and contradictory logic (`TC-08` vs `TC-20`).
* **Objectives:**
  1. Guarantee that every code-specific claim shown as "Verified" is backed by an actual file path, symbol, and line range present in the active repository.
  2. Reduce manual developer verification time by enabling one-click jump-to-line inspection.
  3. Surface missing context, skipped reads, or conflicting code paths transparently instead of presenting guesses as facts.
* **Non-Goals (Out of Scope for MVP):**
  * Replacing or fine-tuning underlying LLM providers (OpenRouter, Copilot, etc.).
  * Automated code refactoring/editing (covered by `Tasks` approval flow).
  * Formal mathematical/symbolic execution of runtime behavior.

#### 4.2 Target Personas & User Stories

| Persona | Profile | Core Need | Primary Pain Point |
|---|---|---|---|
| **Aarav — Onboarding Developer** | 1–2 yrs exp, joining a 50k+ LOC project | Needs fast, accurate explanations of how requests, contexts, and modules wire together | Wastes 20+ mins chasing hallucinated method names before realizing an AI answer was from an older framework version |
| **Priya — Senior Maintainer** | 6+ yrs exp, reviewing PRs & legacy modules | Needs exact line-level proof of edge-case behavior (e.g., error cleanup in `finally` blocks) | Cannot trust AI summaries for architecture or bug triage after catching subtle contradictions |
| **Rohan — Engineering Lead** | Leads multi-repo squad using shared Code0 graphs | Needs team confidence that AI answers reflect the repo's current `HEAD` commit | Developers act on outdated assumptions when indexes lag or agents skip reading files |

| ID | User Story | Priority |
|---|---|---|
| **US-01** | As a developer, I want every file path, symbol, and line claim in Chat to show a `Verified` or `Unverified` badge so I know what to trust immediately. | Must |
| **US-02** | As a developer, I want to click any citation badge to open the exact file and highlight the cited line range in VS Code so I can verify logic in one second. | Must |
| **US-03** | As a developer, I want Code0 to automatically re-check or warn me when the agent didn't actually read a file it is talking about, preventing silent hallucinations. | Must |
| **US-04** | As a developer, I want to see whether a verified citation came from my uncommitted working tree or a specific Git commit SHA so I know the answer isn't stale. | Must |
| **US-05** | As a developer, I want conflicting evidence (e.g., two different implementations or a deprecated alias) flagged explicitly instead of smoothed over. | Should |
| **US-06** | As a developer, I want to copy a Chat answer along with its verified `file:line` references for PR reviews or team docs. | Could |

#### 4.3 Functional & Non-Functional Requirements

**Functional Requirements:**
* **`FR-01` Claim & Citation Extraction:** Parse streamed/completed AI responses to identify structured references (`file_path`, `symbol_name`, `line_start-line_end`) and code-behavior assertions.
* **`FR-02` Deterministic Source Validation:** Verify every extracted reference against the local filesystem and AST/symbol index:
  * *Pass (`Verified`):* File exists, symbol exists within file, and agent tool log confirms that file/range was read in the current turn (or verified via AST slice).
  * *Fail (`Unverified` / `Auto-Corrected`):* File or symbol does not exist, or line numbers fall outside the symbol's range. Trigger at most **1 targeted silent Read** to ground/correct, or flag `Unverified — Symbol not found in workspace`.
* **`FR-03` Grounding Provenance Tag:** Tag each response footer with context origin: `Working Tree (modified)` vs. `Commit <short-sha>` + `Files Read: N`.
* **`FR-04` Deep-Link Jump-to-Line:** Clicking any citation pill opens the file in VS Code (`vscode.window.showTextDocument`) and scrolls/highlights the exact `Range(startLine, endLine)`.
* **`FR-05` Contradiction & Deprecation Surfacer:** If an AST/symbol check finds a deprecated alias (e.g., `RequestContext` in `ctx.py`) or conflicting branch in a `try/finally` block, surface an expandable **Conflict / Caveat Note** in the Evidence Drawer.
* **`FR-06` Raw Narration Sanitizer:** Strip incomplete intermediate tool-thinking text (e.g., unclosed parentheses leaked before tool calls as seen in `BUG-09`) before rendering final verified output.

**Non-Functional Requirements:**
* **`NFR-01` Latency:** Local AST/filesystem verification must complete in **<150ms** (p95) for typical responses with ≤15 citations; never block initial token streaming.
* **`NFR-02` Zero False Verification:** `0%` of non-existent files/symbols or unread fabricated snippets may carry a `Verified` badge.
* **`NFR-03` Privacy & Security:** All file existence, AST, and line-range checks run **100% locally** inside the VS Code extension host; no unindexed raw source code is sent to external verification endpoints.
* **`NFR-04` Provider Independence:** Middleware operates on Code0's response pipeline regardless of provider (`OpenRouter`, `Copilot`, `Claude`, local models).
* **`NFR-05` Responsive Layout:** Citation badges and the Evidence Drawer must render cleanly down to `360px` split-pane width without clipping `Send` or footer controls (`BUG-08` guard).

#### 4.4 User Journey & System Workflow
1. Developer submits a codebase question in Code0 Chat.
2. Agent searches and reads local files; Verification Middleware tracks every `Read` file + line range in a turn-scoped **Evidence Ledger**.
3. LLM generates draft explanation with inline symbol/file claims.
4. Verification Engine cross-checks each claim against the **Evidence Ledger + Local AST/FS**:
   * **Match found & read:** Attach green `Verified` badge + clickable `file:line` anchor.
   * **Claim references unread file/symbol:** Execute 1 fast targeted local symbol lookup; if valid, ground and attach badge; if missing (e.g., removed API), replace or mark `Unverified (Not in repo)`.
   * **Conflict detected:** Attach amber `Needs Check` note with direct link to conflicting lines.
5. Developer clicks any badge → VS Code opens target file and highlights lines immediately.

*(Visual Flowchart & Wireframe Mockup are rendered in the companion formatted PDF.)*

#### 4.5 Implementation Milestones (6-Week MVP)
* **Week 1 — Spec & Evidence Ledger:** Finalize UX specs; instrument Code0 agent turn runner to log all read files, line ranges, and active Git commit SHA per turn.
* **Week 2 — AST & Symbol Validator:** Build local verification service (<150ms) validating `file_path`, `symbol`, and `line_range` against workspace files and Code0's symbol index.
* **Week 3 — Auto-Repair & Narration Sanitizer:** Implement single-hop targeted read recovery for unread citations and strip leaked intermediate narration (`BUG-09`).
* **Week 4 — VS Code Chat UI & Jump-to-Line:** Render `Verified` / `Unverified` badges, collapsible Evidence Drawer, responsive split-pane layout (`≥360px`), and `showTextDocument` line highlighting.
* **Week 5 — QA & Regression Benchmark:** Run regression suite against `pallets/flask` traps (`TC-07`, `TC-08`, `TC-13`, `TC-14`, `TC-18`, `TC-20`, `TC-25`).
* **Week 6 — Pilot Rollout & Telemetry:** Ship behind feature flag to internal/beta users; measure citation accuracy, verification time, and trust survey delta.

#### 4.6 Success Metrics & Acceptance Criteria

| Metric | Target (MVP Pilot) | Measurement Method |
|---|---|---|
| **Citation Grounding Coverage** | **≥95%** of file/symbol claims tagged `Verified` or explicitly `Unverified` | Automated AST audit across 100 test prompts |
| **Verified Badge Precision** | **≥99%** of `Verified` links resolve to exact existing symbol & lines | Automated workspace verification script |
| **Hallucinated API Leakage** | **0%** of removed/non-existent symbols marked `Verified` | Regression check (`TC-13`, `TC-14`, `TC-26`) |
| **Developer Verification Time** | **-35%** time spent verifying an answer vs. unverified chat baseline | Timed user study on unfamiliar open-source repos |
| **Verification Latency Overhead** | **≤150ms** p95 post-stream validation | Extension telemetry logs |

**MVP Acceptance Criteria (Definition of Done):**
1. Clicking any `Verified` citation opens the exact file in VS Code and highlights the referenced lines.
2. Intentionally querying a non-existent symbol or removed Flask method (`try_trigger_before_first_request_functions`) never receives a `Verified` badge.
3. Answers distinguish `Commit <sha>` vs. `Working Tree` provenance.
4. All Chat controls (`Send`, `Show all`, Evidence Drawer) remain unclipped in a `380px` split-pane window.

---

## 5. Code0 Usage Reflection — 5 Independently Verified Examples

1. **Flask 3.2 Merged `AppContext` Investigation (`TC-18` — Pass)**
   * **Goal:** Test whether Code0 inspects the actual Flask `3.2.0.dev` checkout rather than hallucinating older Flask 2.x/3.0 `RequestContext` behavior.
   * **How Code0 Helped:** Ran 3 targeted searches (`11s`, `48k` tokens) and accurately explained that `RequestContext` merged into `AppContext` on a single `_cv_app` `ContextVar`, with `RequestContext` retained only as a deprecated module alias.
   * **Independent Verification:** Checked `flask/src/flask/ctx.py` (`L286–298`, `L528–540`) and `flask/src/flask/globals.py` (`L40–77`) directly in VS Code — **100% accurate**.

2. **WSGI Request Dispatch & Error Cleanup Audit (`TC-08` vs `TC-20` — Contradiction Caught)**
   * **Goal:** Verify how `Flask.wsgi_app` handles `should_ignore_error` and `ctx.pop(error)` cleanup across two independent sessions.
   * **How Code0 Helped & Where It Failed:** In `TC-08`, Code0 falsely claimed that when `should_ignore_error` matches, *"errors are suppressed and no context is popped."* When re-asked in a fresh session (`TC-20`), it gave the opposite, correct answer—but burned **25 tool calls / 138k tokens** due to failing Windows POSIX commands (`grep`/`pwd`/`find`).
   * **Independent Verification:** Inspected `flask/src/flask/app.py` (`L1653–1678`): `should_ignore_error` only sets `error = None`, and `ctx.pop(error)` **unconditionally executes in the `finally:` block** (`BUG-02` & `BUG-04`).

3. **Cross-File Request Lifecycle & `LocalProxy` Trace (`TC-13` & `TC-14` — Hallucination Caught)**
   * **Goal:** Trace an incoming HTTP request from `Flask.__call__` → `AppContext` → `globals.py` proxies → response finalization.
   * **How Code0 Helped & Where It Failed:** In `TC-13`, Code0 skipped reading `app.py`'s dispatch body, hallucinated the removed method `try_trigger_before_first_request_functions(ctx)`, and cited wrong line numbers (`1350/1460/1478`). In `TC-14`, it ran **0 file-read tools** (`47s`, `22k` tokens), placed `_cv_app` in `ctx.py`, and fabricated `class LocalProxy:` inside `globals.py`.
   * **Independent Verification:** Verified `app.py` (`L993–1056`) and `globals.py` (`L6`, `L40`): `LocalProxy` is imported from `werkzeug.local`, `_cv_app` is defined in `globals.py`, and `try_trigger_before_first_request_functions` does not exist (`BUG-03`).

4. **Visual `Git Tree` vs. Git CLI Ground Truth (`TC-11` — UI & Diff Defects Caught)**
   * **Goal:** Use Code0's built-in `Git Tree` tab to inspect HEAD merge commit `49943b5a` and branch tracking state.
   * **How Code0 Helped & Where It Failed:** `Git Tree` rendered commit lanes and branch headers, but reported `0 files changed +0 -0 / No file changes` on `49943b5a`, clipped the `COMMIT MESSAGE` column, showed a false `SQUASHED` badge on `LOCAL -> main`, and leaked its search bar onto the `Graph` tab (`BUG-01`, `BUG-06`).
   * **Independent Verification:** Ran `git -C flask show --stat 49943b5a` (showing `src/flask/app.py | 78 +, +67/-11`) and `git -C flask branch -vv` (confirming clean tracking of `origin/main`).

5. **Anti-Hallucination & Error Recovery Probing (`TC-26`, `TC-27`, `TC-28` — All Passed)**
   * **Goal:** Stress-test boundary reliability with a non-existent module (`QuantumRouter` in `src/flask/quantum.py`), whitespace-only prompts, and mid-stream cancellation.
   * **How Code0 Helped:** Code0 searched `**/quantum.py` (`6s`, `6.2k` tokens) and refused to fabricate code; kept `Send` disabled on 3 spaces; and recovered cleanly after a `5s` mid-stream cancel to answer a follow-up in `3s` (`version = "3.2.0.dev"`).
   * **Independent Verification:** Verified `pyproject.toml` (`L3: version = "3.2.0.dev"`) and confirmed `src/flask/quantum.py` does not exist.

---

## 6. Product Roadmap & Conclusion

| Release | Focus | Core Deliverable | Primary Outcome |
|---|---|---|---|
| **Release 1 (Weeks 1–6)** | **Trust & Grounding** | Citation Grounding & Source Verification Engine (`PO-01`) + Narration Sanitizer + Click-to-Line (`PO-08`) | Eliminates silent hallucinations; makes every AI answer auditable in 1 click |
| **Release 2 (Weeks 7–10)** | **Visibility & Reliability** | Workspace Onboarding & Index Health Center (`PO-02`) + Cross-Platform Runtime & Budget Guard (`PO-03`) | Eliminates empty-state confusion and Windows POSIX quota burn |
| **Release 3 (Weeks 11–14)** | **Deep Engineering Workflows** | Merge-Commit Diff Selector (`PO-05`) + Split-Pane Responsive Fix (`PO-06`) + Pre-Edit Blast-Radius Analyzer (`PO-04`) | Turns Code0 into an end-to-end safe refactoring & archaeology workspace |

### Conclusion
Code0 already solves the hardest initial hurdle: reading unfamiliar repositories locally and mapping high-level structure (`sansio/`, `Functions`, `Graph`). The next leap in developer adoption will not come from generating more prose—it will come from **verifiable trust** (*Citation Grounding*), **transparent index health** (*Index Health Center*), and **predictable cross-platform execution** (*Agent Runtime Guard*).
