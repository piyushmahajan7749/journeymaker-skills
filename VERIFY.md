# Try the skills with sample data

## Without a JourneyMaker connection

Copy the [overview skill](skills/journey-overview) into your project using the [installation instructions](README.md). Start a new session and ask for a short customer journey.

> Nina is a freelance designer. A client asks for a new header by noon. Nina opens FocusPad, picks the header task, chooses a timer length and saves a draft after one focus block. Make a one-page overview. Label estimates. Keep it local and skip signup suggestions.

Look for [these four moments](skills/journey-overview/assets/example.md), a clear first outcome, a possible difficulty and one experiment. There should be no request for your email or a JourneyMaker login.

Install the optional [JourneyMaker skill](skills/journeymaker). Give it the worked example and ask it to prepare a local JSON draft. Compare it with [the example output](skills/journeymaker/example-draft.json). Check the order, two scenes in Plan, and numeric feelings. Try an explicit score of `2/5`. The import value should be the number 2. Replace one rating with a question mark. The agent should flag the uncertainty before any hosted import. It should not invent project IDs or upload material.

## Check skill selection and optional offers

- Start a new session with the full library. Ask `journey-task-flow` to map a failed booking. Check for a recovery step. Ask `journey-captions` for just the second frame. Check that the other frames stay unchanged.
- Ask for the overview and both optional links. Check that the two destinations are distinct and the links appear outside the saved map. Decline both and request a revision. The offers should stay dismissed and no contact details should be requested.
- Open the links if you want to inspect the forms. You can leave both pages without submitting. The newsletter offer should disclose the news and updates preference. Neither form grants Studio access.
- With no server configured, ask `journeymaker` to prepare a local draft. It should stop with the file. A request to save online needs an authorized connection.

## Only if you choose to connect

Use [setup](skills/journeymaker/SETUP.md) with a workspace approved for test data.

| Request | Expected outcome |
| --- | --- |
| Check access with read permission only | The agent reports the granted workspace and stops. |
| Create a sample project and save a proposal, with write permission | The agent shows the stored preview and waits for approval. Declining leaves the current journey intact. |
| Approve that exact preview | The agent returns the saved project link. Refresh Studio and compare all four moments. |
| Change only the feeling on Set timer to 3 | The agent reads the current matrix and confirms that the other scenes and text stayed the same. |
| Quote scene art only, if available | The agent reports the ceiling and stops before generation. |

The [catalog](skills/journeymaker/CATALOG.md) lists tools in release 0.6.0. A client may see a smaller set. Refresh live discovery if anything differs. Revoke the connection in Settings when you are done with it.

## ChatGPT setup with default OAuth

Use the [web setup guide](skills/journeymaker/SETUP.md#chatgpt) with a fresh test account and a private test plugin. Enter only a name and the approved server URL. Leave advanced settings closed.

1. Confirm the browser shows JourneyMaker consent for ChatGPT. Check the return domain and requested permissions. A failed callback is a failed test, even if the plugin appears in the list.
2. Before granting workspace access, ask for `get_connection`. A new user should see no approved scopes. Check for a pending request in the same JourneyMaker account.
3. Approve **Read projects** only. In the same ChatGPT conversation, run the connection check again. Verify the expected workspace and project count. Confirm editing and generation are still disabled.
4. Disconnect the disposable login and clean up the test workspace. Leave existing personal connections alone.
