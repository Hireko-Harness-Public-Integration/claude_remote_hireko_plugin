# Hireko for Claude

Find a job by title in Claude, then open its **Results** page in [Hireko](https://hireko.ai). Sign in to the recruiter dashboard to find the participant, play an available interview video or read the **AI Summary**. The skill looks up job records. Playback and summaries stay in Hireko.

## Try the lookup skill

Use the `hireko-recruiting` skill. In Claude Code, type `/hireko-open-plugin:hireko-recruiting` followed by your request.

- “Find our Data Engineer openings.”
- “Show the creation dates and IDs for the two Platform Engineer jobs.”
- “Give me the Hireko Results link for the opening I selected.”

## Recording and consent

Hireko conducts AI interviews. Before the interview starts, participants must accept Hireko’s Terms and Conditions. The linked terms explain that Hireko may record audio and video for evaluation. The Claude plugin does not start a recording or access the camera or microphone.

## What the hosted connector can access

The bundled skill uses job title search. It requests job titles, IDs and creation dates on behalf of the signed-in recruiter. It does not retrieve recordings, summaries or individual assessment results into chat.

The hosted MCP server also exposes tools outside this skill. It can create interview invitations and return candidate contact details, assessment scores and percentiles. Asking for a link alone does not restrict what a separate call to those tools returns. Use the lookup skill to find the job, then view the record in Hireko under your own dashboard permissions.

## Install and connect

In Claude Code, install the hosted plugin from this repository.

```text
/plugin install hireko-open-plugin --marketplace Hireko-Harness-Public-Integration/claude_remote_hireko_plugin
```

1. On the web or in Claude Desktop, install the **Hireko** plugin when available. It includes the hosted connector.
2. Connect Hireko:
   - **Claude on the web or Claude Desktop:** open **Customize → Connectors**, find **HirekoOpenPlugin** (added by the Hireko plugin) and choose **Connect**.
   - **Claude Code:** run `/mcp`, choose **HirekoOpenPlugin** and then **Authenticate**.
3. On Hireko's sign-in page, enter your **company** (the `<company>` in your recruiter site address `recruiter-<company>.hireko.ai`) and sign in with your recruiter account. Hireko returns you to Claude.
4. Invoke the lookup skill with a job title. If more than one job matches, select the correct opening using its date and ID. Open the Results link in your browser.

To change company, disconnect Hireko and connect again. Enter credentials only on Hireko’s sign-in page.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| Claude says you need to sign in, or your session expired | Connect Hireko again from **Customize → Connectors**, or run `/mcp` in Claude Code. |
| You signed in to the wrong company | Disconnect Hireko, connect again and enter the correct company. |
| A tool reports insufficient permissions | Ask your Hireko administrator for access. |
| A job search returns nothing | Try a shorter job title or check that you are signed in to the correct company. |
| No video or summary appears | Confirm you opened the correct published job. A matching job may have no recording or summary available. |

If the problem continues, email developer_hireko@hireko.ai with the error message. Do not send passwords or candidate data.

For the local helper and browser loopback sign-in, use the [Claude desktop plugin](https://github.com/Hireko-Harness-Public-Integration/claude_local_harness_hireko_plugin).

[Privacy policy](https://hireko.ai/privacy) · [MIT license](LICENSE) · Support: developer_hireko@hireko.ai
