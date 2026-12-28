# Mailgulp skills

Skills that help AI agents use [Mailgulp](https://app.mailgulp.com), which gives them read-only access to email. They use the open [Agent Skills](https://agentskills.io) format.

| Skill | What it does |
|---|---|
| `mailgulp` | Shows an agent how to connect, find an alias, wait for a message, search, read records and explain held mail |

## Install

```bash
npx skills add Mailgulp/skills
```

The installer sends anonymous usage data. To turn that off:

```bash
DISABLE_TELEMETRY=1 npx skills add Mailgulp/skills
```

To install by hand, copy the `mailgulp` skill folder into your client's skills folder.

The skill does not connect your client to Mailgulp. To do that, open the **MCP tokens** page in the [dashboard](https://app.mailgulp.com), which shows the exact setup for each client.

## Use

Ask your agent, for example:

- "Check my Mailgulp inbox."
- "Wait for the backup report and summarize it."
- "Total this month's invoices by vendor."

Never paste a Mailgulp token into a chat.

## Publish (maintainers)

The skill is written and tested in the main Mailgulp repository. Make changes there, not in the public `Mailgulp/skills` repository.

1. Run the tests for the MCP package. They compare the skill with the real tools.
2. Release any server change that the skill describes (Backend) first.
3. Copy the files to the public repository: this file to `README.md`, and the skill to `skills/mailgulp/SKILL.md`.
4. Commit and push there. Then run the install command in an empty project and check that `mailgulp` is found.
5. Then release the dashboard (Frontend) and the website, because both show that command.

Links to the website can be restored once it is live.
