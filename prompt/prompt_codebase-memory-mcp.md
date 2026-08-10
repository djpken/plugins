# Code Search & Navigation — Structural vs Semantic vs Exact

When searching code, choose the right tool based on query type:

- **Exact / keyword search** (function name, variable, string literal, file path):
  Use `grep` via Bash or the Explore agent.

- **Structural / relational query** (who calls X, what does X depend on, what breaks if I change X, call chain, import graph):
  **MUST** use `mcp__codebase-memory-mcp__*` tools first. Do NOT grep or read files manually for dependency/call questions.

## codebase-memory-mcp tools (structural queries)

| Tool                                         | When to use                                       |
| --------------------------------------------- | -------------------------------------------------- |
| `mcp__codebase-memory-mcp__search_graph`     | Find functions/classes/routes by name or label    |
| `mcp__codebase-memory-mcp__trace_path`       | Trace call chains, data flow, cross-service paths |
| `mcp__codebase-memory-mcp__get_code_snippet` | Fetch exact source for a qualified symbol         |
| `mcp__codebase-memory-mcp__query_graph`      | Complex Cypher queries against the code graph     |
| `mcp__codebase-memory-mcp__get_architecture` | Project-level structure overview                  |
| `mcp__codebase-memory-mcp__search_code`      | Graph-augmented text/pattern search               |
| `mcp__codebase-memory-mcp__index_repository` | Build or refresh the structural index             |
| `mcp__codebase-memory-mcp__index_status`     | Check whether the index is up-to-date             |

## Combined usage pattern

For deep analysis, chain both: use **codebase-memory-mcp** to map structural scope (callers, impact)
