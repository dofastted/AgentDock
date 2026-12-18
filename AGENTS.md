<!-- TRELLIS:START -->
# Trellis Instructions

These instructions are for AI assistants working in this project.

This project is managed by Trellis. The working knowledge you need lives under `.trellis/`:

- `.trellis/workflow.md` — development phases, when to create tasks, skill routing
- `.trellis/spec/` — package- and layer-scoped coding guidelines (read before writing code in a given layer)
- `.trellis/workspace/` — per-developer journals and session traces
- `.trellis/tasks/` — active and archived tasks (PRDs, research, jsonl context)

If a Trellis command is available on your platform (e.g. `/trellis:finish-work`, `/trellis:continue`), prefer it over manual steps. Not every platform exposes every command.

If you're using Codex or another agent-capable tool, additional project-scoped helpers may live in:
- `.agents/skills/` — reusable Trellis skills
- `.codex/agents/` — optional custom subagents

Managed by Trellis. Edits outside this block are preserved; edits inside may be overwritten by a future `trellis update`.

<!-- TRELLIS:END -->

## 代码图谱 MCP（CodeGraphContext）与共享 LSP（lspmux）

### 三者分工

- **优先 `codegraphcontext` MCP**（共享单实例 `~/.local/bin/cgc-mcp-shared`，`127.0.0.1:8765`，已启用 `SCIP_INDEXER=true`）：跨文件 3~5 层调用链（`find_all_callers` / `find_all_callees` / `call_chain`）、模块依赖（`find_importers` / `module_deps`）、陌生模块摸底、符号定位。
- **优先 LSP**：重构改名、接口/Trait 动态派发、精确类型推导与全部引用校验。
  - 本机 Rust LSP 通过 **`lspmux` v0.3.0**（原 `ra-multiplex`，LaunchAgent `com.mci777.lspmux` 常驻 `127.0.0.1:27631`，空闲 300s 自动销毁）共享复用：Claude Code（`rust-analyzer-lsp` 插件）与 OMP（`~/.omp/agent/lsp.json`）均走 `/opt/homebrew/bin/lspmux client --server-path /opt/homebrew/bin/rust-analyzer` 复用同一实例；其他支持 LSP 的 Agent/编辑器统一用相同参数接入；`scip-rust` 走直连不受影响；可用 `lspmux status` 查看常驻实例与空闲时间。
- **仍用 `rg`**：配置键、字面量/日志字符串、测试文件（本机 `IGNORE_TEST_FILES=true`）、未索引文件。

### 标准工作流与红线（8 核心工具）

核心 MCP 工具：`list_indexed_repositories`、`add_code_to_graph`、`check_job_status`、`find_code`、`analyze_code_relationships`、`watch_directory`、`find_dead_code`、`execute_cypher_query`。

1. **确认索引**：先调 `list_indexed_repositories`；主仓未索引则调 `add_code_to_graph`（**仅传主仓绝对路径 `/Users/mci777/project/workspace/AgentDock`，严禁索引临时 git worktree**），并用 `check_job_status` 确认建图完成。
2. **定位符号**：调 `find_code`（**必传 `repo_path`**，精确符号名优先 `fuzzy_search: false`；因 `INDEX_SOURCE=false`，命中后直接 `Read` 返回的 `path:line_number`）。
3. **分析关系**：调 `analyze_code_relationships`（**必传 `repo_path`**，同名方法必传 `context` 文件绝对路径消歧）。
4. **持续编辑**：需要实时同步图谱时按需调 `watch_directory`（传主仓 `repo_path`）。
5. **Go/Rust 类型盲区**：`find_code` 仅查 `:Function`/`:Class`/`:Variable`，查 `:Struct`/`:Interface`/`:Trait`/`:Enum` 用 `execute_cypher_query`（带 `s.path STARTS WITH '/Users/mci777/project/workspace/AgentDock/'`）或 `rg`。
6. **过滤弱启发式边**：关键影响面排查用 `execute_cypher_query` 过滤 `WHERE r.source = 'scip' OR r.resolution_tier <= 6`；`find_dead_code` 无法感知框架回调/路由/反射，仅作候选清单，禁止据此直接删代码。
7. **CLI 与故障红线**：**禁止在 Bash 直接跑 `cgc find/index`**（KuzuDB 单进程独占锁冲突）或 `cgc mcp setup`；MCP 不可用时直接向用户上报，不假装查过。

完整手册见本机 skill `codegraphcontext`（`~/Library/Application Support/AgentDock/magpie/library/skills/codegraphcontext/SKILL.md`）。
