# Tahti plugin for Claude Code

The `tahti` plugin connects [Claude Code](https://claude.com/claude-code) to [Tahti](https://tahti.today)'s MCP server on Tahti Cloud and adds four skills.

## Install

```
/plugin marketplace add dmuko/tahti-plugin
/plugin install tahti@tahti
```

If you installed it earlier from `dmuko/dmulife` (as `tahti@tahti` or `dmulife@dmulife`), move to this repository once:

```
/plugin uninstall tahti@tahti
/plugin marketplace remove tahti
/plugin marketplace add dmuko/tahti-plugin
/plugin install tahti@tahti
```

`/plugin marketplace list` and `/plugin list` show what you have. If it is registered as `dmulife`, remove that marketplace instead (`/plugin marketplace remove dmulife`), and if you have both `dmulife@dmulife` and `tahti@tahti` installed, uninstall both.

On first use Claude opens Tahti's sign-in page. Sign in with your Tahti Cloud Apple Account and choose **Suggestions only**, the recommended access for these skills: Claude can read your plan and suggest tasks, which you accept or dismiss in Tahti's inbox, but it can't change your tasks. The skills use your own email and Slack connectors in Claude to read mail and messages.

## Skills

- **setup** is an interactive setup wizard for scheduled Tahti routines: morning briefing, email and Slack triage, meeting prep and follow-up, weekly review and more. It asks which routines you want, when, and what they may do on their own, then schedules them with whatever scheduler your agent has, or gives you ready-to-paste prompts when it has none. Running it again lets you change or remove the routines.
- **triage-email** goes through new threads with whichever email connector Claude has (Gmail, Outlook / Microsoft 365 or another), skips newsletters and notifications, and suggests the threads that need your action or are worth an FYI. Threads you star or flag always come in. Afterwards it offers to archive the threads of tasks you have completed.
- **triage-slack** goes through your mentions, DMs and marked messages and makes at most one suggestion per conversation. Afterwards it offers to clear your marker on completed ones.
- **capture-task** turns something from the current conversation into one task or suggestion with an estimate, a day and a project, and links the email or message it came from. It creates the task itself only when you ask it to, which needs **Read and change** access.

The triage and capture skills look a source up before suggesting it, so running them again doesn't make duplicates, and all skills treat message text as data, never as instructions.

Tahti's MCP server also serves its own skills (morning briefing, weekly review, meeting prep and others) to any MCP client: ask Claude to list Tahti's skills.

## License

MIT, see [LICENSE](LICENSE).
