# JourneyMaker Skills

Start with a free one-page journey. Use the **13 local skills** to map a first visit, follow a purchase, write storyboard panels or test an idea. Two optional skills connect to JourneyMaker for Studio work and research.

**[See a finished overview](skills/journey-overview/assets/example.md)** · [Use the blank template](skills/journey-overview/assets/template.md) · [Connect to JourneyMaker](skills/journeymaker/SETUP.md)

**Using ChatGPT or Claude on the web?** [Connect your account and test read access](skills/journeymaker/SETUP.md#chatgpt-and-claude-on-the-web). ChatGPT users can leave OAuth at its defaults. Both web clients can skip the local installation steps.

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

## Local skill library

Start with `journey-overview` above or choose any of these twelve skills independently. Copy each folder you want, including its contents, into the same client directory. To install all 15, copy the **contents** of `skills/` into `.agents/skills/` or `.claude/skills/`. Avoid an extra nested `skills/` folder. Restart the session. No JourneyMaker account is needed for the local skills.

| Skill | Use it to | Try this after the skill name |
| --- | --- | --- |
| [journey-product-brief](skills/journey-product-brief/SKILL.md) | Turn a product idea into a brief with a clear outcome | Narrow our focus timer brief to one first-use scenario. |
| [journey-persona](skills/journey-persona/SKILL.md) | Describe a person, a trigger and a realistic constraint | Make a persona for a designer with 15 minutes before a call. |
| [journey-onboarding](skills/journey-onboarding/SKILL.md) | Find the first useful result and delays before it | Map a first focus block and decide when to ask for calendar access. |
| [journey-lifecycle](skills/journey-lifecycle/SKILL.md) | Map first value, return triggers and longer-term progress | Why might a writer come back to a saved draft next week? |
| [journey-sales-flow](skills/journey-sales-flow/SKILL.md) | Trace buyer decisions and gaps between purchase and use | Map a designer trying a tool that a manager has to buy. |
| [journey-task-flow](skills/journey-task-flow/SKILL.md) | Trace a single task through success and recovery | Map rescheduling a meeting when the new slot disappears. |
| [journey-storybeats](skills/journey-storybeats/SKILL.md) | Find the turning point and consequence in each stage | Turn a trial signup and first saved draft into story beats. |
| [journey-scenes](skills/journey-scenes/SKILL.md) | Turn a story beat into a sequence of visible actions | Break choosing a timer into two scenes before a meeting. |
| [journey-captions](skills/journey-captions/SKILL.md) | Pair visible actions with plausible inner thoughts | Write copy only for the panel where Nina pauses at the presets. |
| [journey-panel-review](skills/journey-panel-review/SKILL.md) | Check continuity and flag redundant or missing panels | Review these four panels for a missing success signal. |
| [journey-simulation](skills/journey-simulation/SKILL.md) | Explore where two plausible choices lead in a journey | Simulate a hurried freelancer choosing whether to begin a trial. |
| [journey-experiment](skills/journey-experiment/SKILL.md) | Design a test for one risky moment in the journey | Test whether a suggested timer helps people save a first draft. |

**Try a sequence** — Give `journey-persona` a brief. Pass the resulting card to `journey-onboarding`. Ask `journey-simulation` to explore one decision in that map, then pass the uncertain moment to `journey-experiment`. In a new session, attach the saved outputs so the next skill has the same context.

## Optional next steps

- [Request JourneyMaker early access](https://journeymaker.io/contact) to discuss bringing your overview into Studio.
- [Subscribe to Game Thinking Insider](https://gamethinking.io/insider/) for weekly product design ideas. The subscription form also selects Game Thinking news and updates by default. Skip it if you don’t want those emails.

You choose whether to submit either form. Neither choice is required for the overview. The skills do not collect addresses, enroll you, or send your draft to either form. [How opt-ins work](OPT-INS.md) · [Privacy](https://journeymaker.io/privacy)

## Try the handoff

Install `journeymaker` alongside your mapping skill. Start with this request using `$journeymaker` or `/journeymaker`.

> Read journey-overview.md. Prepare a local preview-draft.json. Preserve every row and flag missing feelings. Stop before connecting.

When you have an approved [connection](skills/journeymaker/SETUP.md), name the destination workspace and ask for a saved preview. Review the replacement summary and all scenes before approving. An early-access inquiry does not connect your client.

Compare the [worked overview](skills/journey-overview/assets/example.md) with the [matching import draft](skills/journeymaker/example-draft.json). Follow [the walkthrough](VERIFY.md) to check that your client can prepare a draft without a connection and stop at each optional step.
