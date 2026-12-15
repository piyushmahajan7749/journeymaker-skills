# From overview to local draft

A draft is ordinary JSON. It has no workspace, credentials, linked screens or permission to write. Show it in chat or save a new file such as `preview-draft.json` at the user's request.

1. Use the overview title for `name`. Group consecutive moments under the same stage, keeping rows in order. Each stage has a `name` and `scenes`.
2. Map each row to a scene using the table below. Preserve the wording. Leave out unrelated notes and contact information.
3. Show the user the result. Indicate which fields came from the source and which are estimates. Keep open questions in accompanying notes. Resolve missing ratings before proposing a hosted import.
4. Accept an explicit five-point score such as `2/5` as the integer 2, even if the column says `Feeling (estimated)`. Preserve the estimate note outside the import. Ask about a different scale, ambiguous value or missing rating. Do not round or silently rescale.
5. If the user wants to connect, follow [setup](SETUP.md) and the [import procedure](SKILL.md). Check the live limits and schema. Match stable IDs from the existing project when revising it.

| Overview field | Draft field | How to interpret it |
| --- | --- | --- |
| Stage | Stage `name` | A phase of the journey |
| Scene | Scene `name` | A moment in that phase |
| Setting | `setting` | Time and place |
| Doing | `doing` | Observable action |
| Thinking | `thinking` | The person's perspective |
| Feeling | `feeling` | Integer 1 to 5, from frustrated to delighted |
| Opportunity | `opportunity` | One possible improvement |

[See the text-only draft](example-draft.json). Its three stages contain four scenes. Plan has two distinct moments, Choose a task and Set timer. There are no screenshot IDs. To include real screens later, follow [screen transfer](TRANSFER.md).

The name and stages are only part of a hosted preview request. A connected client obtains project and revision identifiers from JourneyMaker and adds an operation ID. Preparing this file must never submit it or apply a proposal.
