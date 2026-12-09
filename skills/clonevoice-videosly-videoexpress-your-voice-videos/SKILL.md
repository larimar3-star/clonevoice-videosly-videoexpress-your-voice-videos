---
name: clonevoice-videosly-videoexpress-your-voice-videos
description: Make an editable Videosly video in the user's own cloned voice. Videosly creates the approved source images, VideoExpress animates those same images into silent clips, and Videosly assembles and narrates the final video with the connected CloneVoice clone.
---

# Videosly → VideoExpress → Videosly, narrated with the user's clone

Default to about 30 seconds, vertical 9:16, captions on and no music unless the user says otherwise. Return one editable Videosly project. Render an MP4 only when requested.

1. Check browser automation, Videosly MCP tools and usage. Read `videosly_get_guide` and `videosly_get_usage`. Follow [PLAYBOOK.md](../../PLAYBOOK.md). The user handles sign-in, credentials, keys, permission grants, consent, terms, billing and account screens.
2. Reuse the user's completed CloneVoice clone, or follow [CloneVoice procedure](references/clonevoice-browser-flow.md) if a new recording and permission are supplied. Use the exact numeric `id` from CloneVoice My Voices, not its `uuid`. The connected voice value is `clonevoice:<numeric id>`.
3. Draft the exact narration and one scene/action per shot. Show the shot order, target duration and aspect ratio; wait for the user's OK before generating any asset or recording the voice.
4. Create one source image per approved shot **in Videosly**. Save and export/download those images. The MCP does not document standalone image generation/export, so use visible Videosly controls only. These controls are **(to confirm in app)**. Do not create a temporary narrated video to extract images.
5. Import those exact Videosly images into VideoExpress and animate each as a private, silent clip. Do not generate new source images in VideoExpress. The import and exact-first-frame controls are **(to confirm in app)**. If unavailable, stop and report the blocker. See [image-first handoff](references/videosly-image-first-flow.md) and [VideoExpress flow](references/videoexpress-browser-flow.md).
6. After clips finish, match each exact accepted take with `videosly_find_media {"source":"videoexpress"}` and its returned `ve:<id>`. Preserve the scene map. The prior full run confirmed final composition with VideoExpress clips and a clone, but used VideoExpress-created source images; the revised source-image handoff remains unverified.
7. Assemble the approved narration and matching clip IDs in one Videosly composition. Set `look.voice: "clonevoice:<numeric id>"`; never omit it, guess it or accept a default voice silently. Follow [Videosly MCP flow](references/videosly-mcp-flow.md) and the [stall guard](references/stall-recovery.md). Use the one-step [browser fallback](references/videosly-browser-fallback.md) only when MCP lacks an operation, then resume on the same project ID.
8. Poll and review the same project. Verify scene order, applied clone, captions and actual runtime. Disclose if playback could not be heard. Fix only through supported edits or the browser fallback and confirm the final clone remains applied. Deliver the player/project ID and any unchecked items. Render only on request. Do not post, schedule or delete.

**Stop conditions:** No visible Videosly still generation/export, no VideoExpress still import/first-frame selection, missing finished clip, or unresolved CloneVoice ID/connection means stop before the affected generation. Never silently reverse the requested app order or replace the user's clone.
