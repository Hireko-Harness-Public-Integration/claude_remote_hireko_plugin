# Hireko AI Interviewer for Claude

Turn a job title into a draft video interview invitation. Review the details in Claude, then confirm to create the job and its interview link in [Hireko](https://hireko.ai). You can also find existing openings and open their recordings and summaries in the signed-in Hireko dashboard.

## Try it with your recruiter account

Use the `hireko-recruiting` skill. In Claude Code, type `/hireko-open-plugin:hireko-recruiting` followed by a request.

| Goal | Example request |
| --- | --- |
| Draft a job description | “Draft a video interview for a Data Engineer. Suggest responsibilities and show me a preview.” |
| Adjust the draft | “Make it 20 minutes and keep the invitation open for two weeks. Show me the changes before creating it.” |
| Retrieve a link | “Is the interview link ready for the setup we just submitted?” |
| Find a job | “Find our Platform Engineer openings. Show the dates and job IDs.” |
| Search by skill | “Which jobs require both Python and AWS?” |
| Review a recording | “Give me the Results link for the job I selected.” |

## Two links for different people

**Participant interview link.** Start with the job title. The skill can suggest a description, location, length and availability window. Confirm the company and recruiter email privately. Check the dates, time zone and other details in the final preview. Approving it creates a job and an interview link. You choose whom to share the link with. The skill does not email participants.

**Recruiter Results link.** Select the right opening by title, date and ID. Open **Results** for the published job in Hireko, find the participant, then choose **Play** or **AI Summary** when available. Keep this link private. A job can exist before anyone completes an interview.

## AI interviews and recording consent

Tell participants before sharing an invitation that Hireko conducts the interview using AI and may record audio and video for evaluation. On the interview setup page, participants must accept Hireko’s Terms and Conditions before continuing. The linked terms explain recording and data use. The Claude plugin itself does not use the camera or microphone.

## What the skill and connector can access

The skill searches jobs, creates a job and invitation after confirmation, and retrieves existing links. It leaves playback and summaries in Hireko and does not score, rank or recommend applicants.

The shared connector also offers assessment tools outside this skill. A separate call to those tools can return candidate contact details, scores and percentiles to Claude, even if the chat reply only shows a link. The skill’s instructions do not change the account’s permissions on the server.

## Install and connect

In Claude Code, install the hosted plugin from this repository.

```text
/plugin install hireko-open-plugin --marketplace Hireko-Harness-Public-Integration/claude_remote_hireko_plugin
```

1. In Claude on the web or Claude Desktop, install the **Hireko** plugin when available. It includes the hosted connector.
2. In **Customize → Connectors**, choose **HirekoOpenPlugin** and select **Connect**. In Claude Code, use `/mcp`, select **HirekoOpenPlugin**, then **Authenticate**.
3. Enter the company name from your Hireko recruiter address and sign in on Hireko’s page. Never enter credentials in chat. Disconnect and reconnect to change companies.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| Sign-in expired or the company is wrong | Reconnect Hireko in Claude and select the correct company. |
| Access denied | Ask your Hireko administrator to check your permissions. |
| No matching job | Try a shorter title or fewer skills. Check that you selected the right company. |
| Invitation pending | Keep the setup group ID and ask Claude to check it later. Avoid creating a duplicate. |
| Setup stopped | Check the existing job in Hireko. Review and approve a fresh setup only if you need to start over. |
| No video or summary | Check the published job’s Results page. Recordings and summaries may be unavailable. |

For help, email developer_hireko@hireko.ai with the error message. Leave out credentials, invitation links and candidate data.

## Connect without the plugin

To use the hosted server directly, add a custom connector named **Hireko** under **Customize → Connectors**. Use the URL below, select **Connect** and choose **Register automatically** if prompted. This connects the server without installing the guided skill.

```text
https://g9i0f9d0uk.execute-api.us-west-1.amazonaws.com/hirekomcpoauthservice/stage/prod/tenant/alltenants/mcp
```

For local sign-in, see the [Claude desktop plugin](https://github.com/Hireko-Harness-Public-Integration/claude_local_harness_hireko_plugin).

[Privacy policy](https://hireko.ai/privacy) · [MIT license](LICENSE) · Support: developer_hireko@hireko.ai
