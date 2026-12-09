# Videosly browser fallback

Use browser automation at [app.videosly.ai](https://app.videosly.ai/) for one missing, visible operation at a time. Check live MCP tools first. A disconnected MCP client, a generation still processing or a busy render queue belongs in the MCP status flow, not in browser fallback. Signed-in UI paths not already verified are **(to confirm in app)**.

| Missing operation | Visible browser action at app.videosly.ai | Exit condition |
|---|---|---|
| Create source stills | **(to confirm in app)** Locate a standalone image-generation control. Make one image per approved shot and save it in Videosly. Do not use `videosly_generate_video` as a temporary narrated project to extract pictures. If there is no standalone image creation path, stop and report the missing control. | Confirm each still is present and ordered in Videosly. |
| Export source stills | **(to confirm in app)** Use the visible save/download/export control for the Videosly stills. Do not create public share links unless the user asks. | Confirm the local image files correspond one-to-one with approved shots before VideoExpress import. |
| Connect VideoExpress | When MCP identifies a missing connection, find the visible nonsecret VideoExpress entry. Public help calls the area **Integrations**. If a key, authorization or consent screen appears, hand control to the user before it. | After the user completes it privately, repeat `videosly_find_media {"source":"videoexpress"}`. Empty results can also mean no finished clips or a sync delay. |
| Voice clone not available | Recheck the exact CloneVoice numeric ID and current connection state. If an authorization screen is required, hand control to the user. Do not infer a missing connection from an empty `videosly_find_options` result: tests showed clones are not listed there. | Recheck the exact clone in the final project's voice control and through MCP where supported. Never use a guessed ID. |
| Apply the clone to this project | In the job's own Videosly project, use the visible **Script → CloneVoice** picker only if offered. Match the exact clone and confirm its scope before saving/regenerating narration. Do not change a different project. | Read back the same `videoId` with `videosly_get_video` and `videosly_open_video`. Check that the requested clone is applied to every intended narration segment. If the UI needs a temporary voice first, stop and get explicit approval before generating it. |
| One unsupported project edit | Open only the identified project and apply one visible edit. Save, then return to MCP. | Read back the same project ID and verify the changed field. |

## User handoff

If login, a password, verification code, key, permission, authorization, consent, terms, billing, purchase or account-management view appears, give the user control before the sensitive step. Do not inspect or capture the sensitive screen. Resume after the user returns to a nonsensitive page.

## Do not substitute a different visual pipeline

The intended order is Videosly source stills → VideoExpress animation of those same stills → Videosly final edit and CloneVoice narration. If Videosly cannot create/export source stills, or VideoExpress cannot import/select them as the first frame, report exactly which control is missing. Do not create replacement stills in VideoExpress, generate a temporary narrated Videosly project, omit the clone or deliver a built-in voice as though it were the user's clone.
