# JourneyMaker Skills

Map a customer’s first few minutes with your product. Find the moment they might quit and pick one change to test. Start with a Markdown file you can keep, edit or share with your team.

**[See a finished overview](skills/journey-overview/assets/example.md)** · [Use the blank template](skills/journey-overview/assets/template.md) · [Connect to JourneyMaker](skills/journeymaker/SETUP.md)

## Start with one journey

The overview needs no JourneyMaker account, server connection or email address. Your chosen AI client still processes your prompt under its own settings and usage terms. You can also fill out the template by hand.

1. [Download the skills](https://github.com/piyushmahajan7749/journeymaker-skills/archive/refs/heads/main.zip) and unzip the folder, or clone this repository.
2. Inside `skills/`, copy the **whole** `journey-overview` folder into the project where you want to use it. Create the parent folders if needed. If a skill with that name already exists, compare the files first.
3. Open a new session in that project and type the invocation for your tool.

| Client | Project path after copying | Invoke |
| --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/journey-overview/SKILL.md` | `$journey-overview` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/journey-overview/SKILL.md` | `/journey-overview` |

Try this prompt after the skill name.

> I’m building a timer for freelancers who keep switching tasks. Map the journey from opening the app to finishing a first focus session. Ask me what’s missing, then make a one-page Markdown overview. Mark assumptions and suggest one test. Keep it in this project.

The package contains instructions, templates and example data. There is no installer to run. Remove the copied folder to uninstall a skill. Review your project's Git status before committing any generated drafts.

## Choose what to add

| Skill | What you get | What it needs |
| --- | --- | --- |
| [journey-overview](skills/journey-overview/SKILL.md) | A one-page journey, a likely point of friction and a test | Your brief |
| [journeymaker](skills/journeymaker/SKILL.md) | Bring a Markdown overview or screens into Studio, edit a single cell, compare journeys or request scene art | An approved MCP connection for hosted actions |
| [rea-pmf](skills/rea-pmf/SKILL.md) | Reconstruct a competitor journey from public sources and adapt it to your product | Staging access, a quote and permission to spend before starting |

For an optional skill, copy its folder to the same skills directory. Invoke it by its folder name with `$` in Codex or `/` in Claude Code. Installation alone grants no access. The [connection guide](skills/journeymaker/SETUP.md) covers sign-in, workspace choices and revocation. The [tool catalog](skills/journeymaker/CATALOG.md) distinguishes staging from the limited production pilot.

## Optional next steps

- [Request JourneyMaker early access](https://journeymaker.io/contact) to discuss bringing your overview into Studio.
- [Subscribe to Game Thinking Insider](https://gamethinking.io/insider/) for weekly product design ideas.

You choose whether to submit either form. Neither choice is required for the overview. The skills do not collect addresses, enroll you, or send your draft to either form. [How opt-ins work](OPT-INS.md) · [Privacy](https://journeymaker.io/privacy)

## Try the handoff

Compare the [worked overview](skills/journey-overview/assets/example.md) with the [matching import draft](skills/journeymaker/example-draft.json). Follow [the walkthrough](VERIFY.md) to check that your client can prepare a draft without a connection and stop at each optional step.
