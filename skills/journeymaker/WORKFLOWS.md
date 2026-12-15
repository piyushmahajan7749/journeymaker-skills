# Optional JourneyMaker workflows

## Persona illustrations

Check for `sceneImageJobs` and `generatedImages`. Read the approved persona appearance, settings and scene actions. Call `quote_scene_images` for the project. Default to missing illustrations. To regenerate one existing scene, select its exact ID in `sceneIds` and use `replaceExisting: true`. Include a portrait only if requested. Show the selected targets and `maximumBudgetUsd`. Stop for quote-only requests.

Once spending is authorized, start `start_scene_images` with the same selection, quote revision, stable operation ID and an authorized `maxBudgetUsd`. Use `advance_scene_images` and `get_scene_images` on the same generation ID. Respect retry intervals. Stop on failure or unknown provider outcome. Do not launch a second job after a timeout. Use `cancel_scene_images` to cancel remaining work when requested.

Inspect drafts with `read_scene_image`. Before attaching art, verify the intended replacements and authorization. Read the latest project revision, then use `apply_scene_images` with `generationId` and `expectedRevision`. If the context changed, reconcile first. Verify the selected illustration, original screens and copy. Return the saved project link.

## Compare onboarding paths

Choose two or three saved journeys in the same workspace. Agree on audience, return behavior and time horizon. Read each matrix and cite exact excerpts and cell addresses for first value, friction and any reason to return. Keep unknowns empty. Mark friction reviewed only after checking all moments through first value.

Use `quote_onboarding_comparison` with rubric `first-value-and-return-v1`. If the user requested a saved comparison, use `start_onboarding_comparison` with the same inputs, a stable operation ID and zero maximum spend. Poll `get_onboarding_comparison` with the comparison ID. Refresh evidence if revisions change. Report the exact decision, including an inconclusive result, the private Studio links and a proposed experiment. These are design hypotheses. Do not report observed retention or user research without evidence.
