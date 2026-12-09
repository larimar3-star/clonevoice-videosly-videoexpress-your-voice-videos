# Running the Videosly-first workflow

For a production request, follow [PLAYBOOK.md](PLAYBOOK.md) and its app references in [SKILL.md](skills/clonevoice-videosly-videoexpress-your-voice-videos/SKILL.md).

Required order: approve the narration and shot list; create and save the still images in Videosly; transfer those exact stills into VideoExpress and animate them as private silent clips; then assemble the returned VideoExpress clips in Videosly with the user's connected CloneVoice clone as narrator.

Videosly's current MCP documents generated images as part of a narrated-video composition, not as standalone image generation. Do not call `videosly_generate_video` to create a temporary visual draft just to extract stills: it makes narration and can use plan allowance. Verify a visible Videosly still-image generation/export path first. Verify VideoExpress can import and animate those supplied stills. Both handoffs are **(to confirm in app)**; if either fails, stop and report the exact blocked step instead of generating substitute source images in VideoExpress.

Use `look.voice: "clonevoice:<numeric id>"` only with the numeric ID from the completed CloneVoice result block and the existing CloneVoice → Videosly connection. The `uuid` is not a substitute. At final review, verify the intended clone is applied; never accept a default narrator as completion.

Use browser automation at app.videosly.ai, app.videoexpress.ai and app.clonevoice.ai only for the relevant visible steps. If MCP cannot perform one Videosly operation, follow the one-step [Videosly browser fallback](skills/clonevoice-videosly-videoexpress-your-voice-videos/references/videosly-browser-fallback.md), then resume MCP on the same project. Keep credentials, sign-in, keys, terms, consent, authorization, billing and user-management screens with the human. Keep generations private. Do not post, schedule or delete as part of this workflow.
