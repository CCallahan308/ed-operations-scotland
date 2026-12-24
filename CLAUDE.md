<!-- CODEGRAPH_START -->
## CodeGraph

This repo is set up for [CodeGraph](https://github.com/colbymchenry/codegraph), a local code graph that answers code questions in one call instead of many searches and file reads.

When a `.codegraph/` directory exists at the repo root, use CodeGraph before grep, find or reading files to locate or understand code:

- **MCP tool:** `codegraph_explore` returns the relevant symbols' current source plus the call paths between them. If it is listed but deferred, load it by name with tool search.
- **Shell:** `codegraph explore "<symbol names or question>"` prints the same output.

If there is no `.codegraph/` directory, skip CodeGraph. Building the index is the owner's choice.

Setup, once per machine:

```bash
npm i -g @colbymchenry/codegraph
codegraph telemetry off
```

Then run `codegraph init` in this repo. The index stays in `.codegraph/`, which git ignores.
`.mcp.json` starts the server with telemetry off.
<!-- CODEGRAPH_END -->
