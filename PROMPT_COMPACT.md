# Paste-in prompt

Use the text below with your idea. An MP3 is needed only if you need a new voice clone; if CloneVoice already contains your completed clone, reuse it.

```text
Make one editable video with this flow: Videosly creates the source images; VideoExpress animates those exact images into private, silent clips; then Videosly assembles them and narrates with my existing connected CloneVoice clone. Do not let VideoExpress invent replacement images. Default to about 30 seconds, 9:16, captions on and no music unless I say otherwise.

1. Check browser automation, Videosly MCP tools and usage. Read videosly_get_guide and videosly_get_usage. I handle login, passwords, codes, keys, authorization, permissions, consent, terms, billing and account screens privately.
2. Reuse my completed CloneVoice clone. Use the numeric id from its CloneVoice My Voices result as look.voice "clonevoice:<id>"; the uuid is wrong. Verify the correct clone is available before the final project. If it is missing or cannot be confirmed, stop rather than use a default voice.
3. Draft the exact Spanish or requested-language narration, shot order, approximate seconds and paired visual prompts. Wait for my OK before generating assets or recording narration.
4. Create one still per approved shot in Videosly and save/export the originals. The current Videosly MCP does not document standalone image generation/export, and the app controls are (to confirm in app). Do not make a temporary narrated video just to extract pictures. If no visible still-generation/export path exists, stop and tell me.
5. Import each exact Videosly image into VideoExpress as the starting frame, add cinematic motion, and make a private silent clip. The upload/import and first-frame controls are (to confirm in app). Keep gallery sharing off; disable image replacement, narration and lip sync. If the exact source image cannot be selected, stop; do not create replacement images in VideoExpress.
6. Wait for each clip to finish. Use videosly_find_media {"source":"videoexpress"} to match every accepted take by its tag and preview; record its returned ve:<id>.
7. Build one final Videosly composition in the approved order, with each approved narration line and its matched video clip. Set look.voice to "clonevoice:<numeric id>", captions and any requested music. Use a unique idempotencyKey. Never omit the clone or accept a built-in narrator silently.
8. Poll videosly_get_video at pollAfterSec and open the same project with videosly_open_video. Check scene order, applied clone, captions, actual duration and playback if available. Fix the same project, verify it again, and return the player/project ID with any unchecked item. Render an MP4 only if I ask. Do not publish or schedule.

The earlier full run confirmed Videosly can assemble VideoExpress clips with the connected clone, but used VideoExpress-generated source images. Keep the Videosly image-export and VideoExpress imported-frame steps marked unverified until confirmed in the live apps. Follow the repository Playbook and image-first handoff reference.
```
