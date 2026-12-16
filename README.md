# Hireko for Claude

Connect your Hireko recruiter account to search jobs and create interview links. Works in Claude on the web, Claude Desktop and Claude Code. Nothing runs on your computer: the plugin connects Claude to Hireko's hosted server, and you sign in on Hireko's own page.

## Install and connect

1. Install the **Hireko** plugin from the Claude directory. The plugin brings the Hireko connector with it, so there is no URL to type.
2. Connect Hireko:
   - **Claude on the web or Claude Desktop:** open **Customize → Connectors**, find **HirekoOpenPlugin** (added by the Hireko plugin) and choose **Connect**.
   - **Claude Code:** run `/mcp`, choose **HirekoOpenPlugin** and then **Authenticate**.
3. On Hireko's sign-in page, enter your **company** (the `<company>` in your recruiter site address `recruiter-<company>.hireko.ai`) and sign in with your recruiter account. Hireko returns you to Claude.
4. Ask Claude to search for a job using skills you specify, or to create an interview link.

To change company, disconnect Hireko and connect again.

## Example prompts

- **Find jobs by skill:** "Find my open Hireko jobs that need Python and AWS."
- **Narrow a search:** "Show up to 20 Hireko jobs that need both React and TypeScript, newest first, including expired ones."
- **Create an interview link:** "Create a 30-minute Hireko interview link for a Backend Engineer at Acme in Austin, open from 1 March to 31 March. Use recruiter@example.com as the recruiter email. Here is the job description: ..."
- **Check on an interview link:** "Is the interview link for job group ID `<job group ID>` ready yet?"

Claude asks for any required details you leave out before it creates an interview link.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| Claude says you need to sign in, or your session expired | Connect Hireko again from **Customize → Connectors**, or run `/mcp` in Claude Code. |
| You signed in to the wrong company | Disconnect Hireko, connect again and enter the correct company. |
| A tool reports insufficient permissions | Ask your Hireko administrator for access. |
| A job search returns nothing | Include at least one skill. Try fewer or broader skills, match any skill instead of all, or include expired jobs. |
| An interview link is still being created | Wait a little, then ask Claude to check it using the job group ID it gave you. Do not create a second one. |
| Interview setup stopped | That setup cannot resume. Tell Claude if you want to start over with a new link. |

If the problem continues, email developer_hireko@hireko.ai with what you asked Claude to do and the error message. Do not send passwords or candidate data.

## Tell candidates about AI and recording

Hireko interviews are conducted by AI and can be recorded on video. Before you share an interview link, tell candidates both of these things and follow the consent and recording laws that apply to them.

## Without the plugin

You can also add Hireko as a custom connector. Open **Customize → Connectors**, add a custom connector named **Hireko** with the URL below and choose **Connect**. If Claude asks how to register the OAuth client, select **Register automatically**.

```text
https://g9i0f9d0uk.execute-api.us-west-1.amazonaws.com/hirekomcpoauthservice/stage/prod/tenant/alltenants/mcp
```

## Data and access

Claude sends tool requests to Hireko on behalf of the signed-in recruiter, and results can include candidate details and scores even when you ask Claude to display only a link. Claude keeps the sign-in; enter credentials only on the Hireko sign-in page, never in chat. If your session expires, Claude asks you to connect Hireko again. If a tool reports insufficient permissions, ask your Hireko administrator for access.

For the local helper and browser loopback sign-in, use the [Claude desktop plugin](https://github.com/Hireko-Harness-Public-Integration/claude_local_harness_hireko_plugin).

[Privacy policy](https://hireko.ai/privacy) · [MIT license](LICENSE) · Support: developer_hireko@hireko.ai
