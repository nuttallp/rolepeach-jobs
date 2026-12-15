# Rolepeach job search

![Rolepeach](assets/peach.png)

Rolepeach lets an AI assistant find US jobs and internships, compare posted pay, and plan a cover letter and interview answers from the duties in a real posting. It is a remote MCP server. There is nothing to install or run, and no account or API key is needed.

Server URL:

```
https://rolepeach.com/mcp
```

Transport is Streamable HTTP. All eleven tools are read-only.

## What you can ask

- "Find marketing jobs in Chicago that list pay."
- "Find summer 2027 software engineering internships."
- "How many data analyst jobs are open right now, and what do they pay?"
- "Compare the pay on these three postings."
- "Is this job still listed? Show me the requirements."
- "Which companies are hiring registered nurses in Texas right now?"
- "I manage a retail store. What roles could I move into next?"
- "Plan a cover letter and interview answers for this posting."

## Tools

| Tool | What it does |
| --- | --- |
| find_jobs | Search current US listings by title, place, pay, schedule, level and employer. |
| find_internships | Find US internships, co-ops and externships by field, place, season and year. |
| market_snapshot | Count open listings for a title, with published pay quartiles, top employers and top locations. |
| get_job | Read one posting's duties, requirements and pay from the employer's page. |
| compare_jobs | Compare two to four postings side by side, including published pay. |
| career_paths | Turn one to three kinds of work you have done into related job ideas. |
| find_employers | Look up exact employer names with counts of their active listings. |
| company_updates | Recheck up to 20 named employers for active, recent and changed listings. |
| build_shortlist | Build a shortlist of up to 100 postings across one to three job titles. |
| application_briefs | Plan cover letters and interview answers for one to ten chosen postings. |
| check_saved_jobs | Recheck up to 100 saved posting IDs to see which are still listed. |

## What it covers

Rolepeach searches a live index of roughly 350,000 US listings from about 11,000 employers, gathered from employer career pages and public job boards. The numbers change every day. Posted pay appears only when the employer published it. A posting that is still listed is in the index today; that does not guarantee the employer is still taking applications.

Full documentation: https://rolepeach.com/mcp-server

## What it does not do

- It does not submit applications. You apply on the employer's own site.
- It does not create an account, store a résumé, or contact employers for you.
- It does not predict your chances of an interview or an offer.
- It covers US listings only.

## Connect it

**Claude (claude.ai and Claude Desktop):** Settings, then Connectors, then Add custom connector. Paste the server URL.

**Claude Code**, as a plugin (adds the server and the job-search skill):

```
/plugin marketplace add nuttallp/rolepeach-jobs
/plugin install rolepeach-jobs --marketplace nuttallp/rolepeach-jobs
```

or the server alone:

```bash
claude mcp add --transport http rolepeach https://rolepeach.com/mcp
```

**ChatGPT and Codex:** this repository is an Agent Plugins bundle (a root manifest, a server entry and one skill). Developers can also connect the server URL directly with authentication set to none.

**Cursor / Grok Build:** add this to your MCP configuration.

```json
{
  "mcpServers": {
    "rolepeach": {
      "url": "https://rolepeach.com/mcp"
    }
  }
}
```

**VS Code:**

```bash
code --add-mcp '{"name":"rolepeach","type":"http","url":"https://rolepeach.com/mcp"}'
```

**Gemini CLI:**

```bash
gemini extensions install https://github.com/nuttallp/rolepeach-jobs
```

or, without the extension:

```bash
gemini mcp add --transport http rolepeach https://rolepeach.com/mcp
```

**Codex:**

```bash
codex mcp add rolepeach --url https://rolepeach.com/mcp
```

**Any other MCP client:** add a remote Streamable HTTP server with the URL above and no authentication.

## What is in this repository

This repository holds the plugin manifests, the job-search skill, and the registry metadata for the hosted server. The server itself runs at rolepeach.com and is not part of this repository.

## Privacy, terms and support

- Privacy: https://rolepeach.com/privacy.html
- Terms: https://rolepeach.com/terms.html
- Support: https://rolepeach.com/support.html

## License

The files in this repository are released under the MIT License. See the LICENSE file.
