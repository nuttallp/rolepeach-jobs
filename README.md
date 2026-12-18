# Rolepeach

![Rolepeach](assets/peach.png)

Rolepeach lets an AI assistant search US jobs and internships, compare the pay employers post, and, once you connect your Rolepeach account, have Peach write each application from your own résumé. It is a remote MCP server. There is nothing to install or run.

Server URL:

```
https://rolepeach.com/mcp
```

Transport is Streamable HTTP. The server has 29 tools. The 11 search tools only read public listings and need no account or key. The 18 account tools act on your own Rolepeach account and ask you to connect it the first time one is used (OAuth 2.0 with dynamic client registration and PKCE): six of them read it, twelve change it, and three of those twelve send an application to an employer.

## What you can ask

- "Find marketing jobs in Chicago that list pay."
- "Find summer 2027 software engineering internships."
- "How many data analyst jobs are open right now, and what do they pay?"
- "Compare the pay and location of these three postings."
- "Which companies are hiring registered nurses in Texas right now?"
- "I manage a retail store. What roles could I move into next?"
- "Have Peach write my application for the first job, then show me where my applications stand."

## Search tools (no account)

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

## Account tools (after you connect your Rolepeach account)

| Tool | What it does |
| --- | --- |
| get_profile | Read your profile, the answers already saved and the answers still missing. |
| save_resume | Save your résumé from text, replacing the résumé already saved. Sends nothing to anyone. |
| save_answers | Save answers you give, word for word. An answer already saved under the same key is replaced. |
| save_form_answers | Save your answers to an employer's own questions. An answer already saved for the same question is replaced. |
| open_questions | List the employer questions that wait on you. |
| saved_form_answers | List the answers you gave to employers' questions. |
| save_job | Keep a job in your saved list for later. Writes no application and sends nothing. |
| draft_application | Peach writes the cover letter and the answers to the employer's questions for one job you pick, from the résumé saved in your account. Sends nothing. Each application written counts toward your Rolepeach plan allowance. |
| edit_application | Replace the letter or the answers of one application with your words. The earlier words are overwritten. Sends nothing, and is refused once the application is on its way. |
| preview_application | See exactly what would be sent, its version and its history. |
| approve_application | Send one application after you have seen that exact version and said yes. It counts as sent only when the employer confirms. |
| queue_application | Send one application under a standing permission you gave in Rolepeach. It cannot create or widen one. |
| apply_to_job | Write and send the application for one job you chose, under a standing permission you set up in Rolepeach. Without that permission, or for a job whose form Peach cannot fill in itself, it refuses. Each application written counts toward your Rolepeach plan allowance. |
| application_status | Where each application stands, with the employer's confirmation when there is one. |
| application_receipt | The employer's own confirmation for one application. |
| stop_application | Stop one application that has not gone out yet. |
| pause_everything | Stop every application that has not gone out yet, until you turn Peach back on in Rolepeach. |
| end_permission | End one standing permission. It cannot be switched back on. |

Ten of the account tools are marked destructive in the server's annotations. `save_resume`, `save_answers`, `save_form_answers` and `edit_application` replace what was saved before. `stop_application`, `pause_everything` and `end_permission` cancel something. `approve_application`, `queue_application` and `apply_to_job` send an application to an employer. `save_job` and `draft_application` add to your account without replacing anything, and the other six account tools only read.

## What it covers, and what it does not do

- Search runs on a live index of more than a million US listings gathered from employers' own career sites. Counts change every day.
- Posted pay appears only when the employer published it. Annual and hourly pay are never converted.
- A posting that is still listed is in the index today; that does not guarantee the employer is still taking applications.
- Nothing is sent to an employer until you approve that exact application. The one exception is a standing permission, which you set up yourself in Rolepeach and which a chat cannot create or widen: `queue_application` and `apply_to_job` send only under it. Peach sends applications itself only to employers that use Greenhouse. For any other employer you get the employer's link with each part ready to copy, and you hand it in yourself.
- An application counts as sent only when the employer confirms it.
- It does not predict your chances of an interview or an offer.
- It covers US listings only.

Full documentation: https://rolepeach.com/mcp-server

## Connect it

**Claude (claude.ai and Claude Desktop):** Settings, then Connectors, then Add custom connector. Paste the server URL. Search works at once; the first account tool asks you to connect Rolepeach.

**Claude Code**, as a plugin (adds the server and the job-search skill):

```
/plugin marketplace add nuttallp/rolepeach-jobs
/plugin install rolepeach-jobs --marketplace nuttallp/rolepeach-jobs
```

or the server alone:

```bash
claude mcp add --transport http rolepeach https://rolepeach.com/mcp
```

**ChatGPT and Codex:** this repository is an Agent Plugins bundle (a root manifest, a server entry and one skill).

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

**Codex:**

```bash
codex mcp add rolepeach --url https://rolepeach.com/mcp
```

**Any other MCP client:** add a remote Streamable HTTP server with the URL above. Search needs no authentication; the account tools use OAuth 2.0.

## What is in this repository

The plugin manifests, the job-search skill, and the registry metadata for the hosted server. The server itself runs at rolepeach.com and is not part of this repository.

## Privacy, terms and support

- Privacy: https://rolepeach.com/privacy.html
- Terms: https://rolepeach.com/terms.html
- Support: https://rolepeach.com/support.html

## License

The files in this repository are released under the MIT License. See the LICENSE file.
