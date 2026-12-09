# Workflow instructions

Use [PLAYBOOK.md](PLAYBOOK.md) for a production run and [SKILL.md](skills/clonevoice-videosly-videoexpress-your-voice-videos/SKILL.md) for app-specific controls.

Required flow: approve the narration and shots; create the source images in Videosly and save/export them; import those same images into VideoExpress and animate them as private silent clips; return the finished clips to Videosly and assemble them with the connected CloneVoice clone as narrator.

Videosly standalone still generation/export and VideoExpress imported still/first-frame selection are **(to confirm in app)**. Verify visible controls before any generation. The current MCP has no documented standalone image-generator/export action. Do not use `videosly_generate_video` as a narrated placeholder to extract images, and do not replace the supplied source images with VideoExpress-generated images. If either handoff is unavailable, stop and report the exact blocker.

For final narration use `look.voice: "clonevoice:<numeric id>"`, using the numeric ID from the completed CloneVoice result block, not the UUID. Verify the clone is applied in the same final project; do not accept a default narrator. Keep sign-in, credentials, keys, consent, permissions, terms, billing and account screens with the user. Leave publishing, scheduling and deletion outside the job.
