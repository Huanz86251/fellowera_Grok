# FellowEra LaTeX

Check a claim against a saved manuscript, cite the exact line, or propose wording for the author to review. This plugin connects Cursor and Grok Build to [FellowEra](https://fellowera.com/latex/) over Streamable HTTP at `https://api.fellowera.com/mcp`.

## Connect one project

1. Sign in to FellowEra and save a cloud project. To follow the example, use [Orchard Study](https://fellowera.com/latex-mcp/#sample).
2. Open **Account → Settings → AI connections → Advanced connection settings → Personal access tokens**. Name the token, choose an expiration, select only **Orchard Study**, and keep only **Read saved LaTeX and BibTeX files**. Choose **Create access token**, then **Copy token**.
3. In the plugin configuration, set `FELLOWERA_MCP_TOKEN` to the token without the `Bearer` prefix. Keep it out of source files, chats and URLs. For shared installations, use a dedicated account restricted to projects everyone on the team may access.

For a personal Cursor setup without plugin variables, set `FELLOWERA_MCP_TOKEN` in the environment that starts Cursor. Merge the server entry from [mcp.json](mcp.json) into `~/.cursor/mcp.json`, replacing the header value with `Bearer ${env:FELLOWERA_MCP_TOKEN}`. Restart Cursor. Enable only one connection at a time.

## Check a result

> In Orchard Study, compare the mean times to flowering. Cite the file and line. Leave the manuscript unchanged.

In `main.tex` line 6, group A took 18 days and group B took 15. Group A took three days longer. The paper gives no group sizes.

To try a suggestion, grant **Submit review proposals in projects you can edit** and ask for a clearer sentence on line 7. Proposals wait for review. Separate write permissions can allow direct edits and other changes.

## Data and access

The client receives the results it requests, which can include manuscript text, comments and project details. Revoke the token in FellowEra to disconnect. [Guide and video](https://fellowera.com/latex-mcp/) · [Privacy](https://fellowera.com/privacy/) · [Support](https://fellowera.com/support/)

The plugin configuration and documentation use the [MIT license](LICENSE). The [FellowEra application and remote server](https://github.com/Huanz86251/fellowera) are licensed separately under AGPL-3.0-only. The FellowEra name and logo identify the service.
