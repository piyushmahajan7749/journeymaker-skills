# Screen transfer

Use project read and write access only for the target workspace. Check the server advertises `screenUploads`, `screenReading`, `reviewedJourneyImport` and, for per-step copy, `perScreenText`. Use `sharedProjects` for a shared workspace.

1. Use `list_project_screens` to check existing images. Verify originals with `read_project_screen` when necessary. Resume with known screen IDs.
2. For each approved PNG, JPEG or WebP, compute its byte count and lowercase hexadecimal SHA-256 locally. Call `begin_screen_upload` with `projectId`, a stable `operationId`, `filename`, `contentType`, `byteLength` and `sha256`. Follow the live size limits.
3. PUT the exact binary file to the temporary upload URL using only the returned upload headers. Keep that URL out of chat and logs. Never forward MCP authorization headers. If the client cannot upload, use Studio's Screen Library.
4. Call `complete_screen_upload` with `projectId`, `uploadId` and optional `title` and `note`. Reuse the same upload ID if completion needs a retry. Check saved screens before creating another upload.
5. Each scene can carry an ordered `screens` array of entries containing `screenId`, optional `title`, `caption` and `thought`. Do not also send `screenIds`. Check that every original belongs to this project. A missing image needs resolution before previewing a screen journey.

Return to the [import workflow](SKILL.md) for the preview and separate approval.
