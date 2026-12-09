# Your Voice, Your Video

- **Built with** Videosly.ai, VideoExpress.ai and CloneVoice.ai
- **Workflow slug** `your-voice-video-three-apps`
- **Workflow revision** 0.4.0 — Videosly-first visual pipeline
- **Tags** Voice cloning, faceless video, captions, browser automation, MCP

Start with an idea. Videosly creates the source images, VideoExpress animates those same images into silent clips, then Videosly assembles the final video and narrates with your connected CloneVoice clone.

## What you need

- An existing completed CloneVoice voice clone, connected to Videosly. If you need a new clone, provide your own recording or written permission from its speaker.
- Access to the Videosly app and MCP, VideoExpress and CloneVoice.
- One chat with browser control and the Videosly MCP enabled. If a connection needs a key, enter it privately in the app.

## Run the workflow

1. Describe your idea, language, format and length. The agent writes a shot list and exact narration. Approve the script before any generation.
2. Create and save one source still per shot in Videosly. Export those exact stills. **(to confirm in app)** The MCP schema currently documents picture generation only inside video creation, not standalone image generation/export.
3. Import each Videosly still into VideoExpress, select it as the first frame and animate it as a private silent clip. **(to confirm in app)** Do not generate substitute source images in VideoExpress.
4. Return the finished clips to Videosly through the connected VideoExpress library. Assemble them with the approved script and your exact CloneVoice clone.
5. Review the editable Videosly project. Ask for an MP4 when you want a file.

**Verification status.** The prior 2026-12-04 end-to-end run confirmed final assembly of VideoExpress clips in Videosly with the CloneVoice narrator. It generated source images in VideoExpress, so it did not test the new Videosly-first still creation/export/import steps. Those are marked **(to confirm in app)**. If either transfer control is unavailable, the agent must stop and report the precise blocker instead of switching image-generation apps.

## Copy this prompt

```text
Make one editable video with this flow: Videosly creates the source images; VideoExpress animates those exact images into private, silent clips; then Videosly assembles them and narrates with my existing connected CloneVoice clone. Do not let VideoExpress invent replacement images. Default to about 30 seconds, 9:16, captions on and no music unless I say otherwise.

1. Check browser automation, Videosly MCP tools and usage. Read videosly_get_guide and videosly_get_usage. I handle login, passwords, codes, keys, authorization, permissions, consent, terms, billing and account screens privately.
2. Reuse my completed CloneVoice clone. Use its numeric id from CloneVoice My Voices as look.voice "clonevoice:<id>"; the uuid is wrong. Verify the exact clone before the final project. If it is missing, stop rather than use a default narrator.
3. Draft the exact narration and shot list, then wait for my OK before generating anything.
4. Create one still per shot in Videosly and save/export them. Standalone image creation/export is (to confirm in app). Do not create a temporary narrated project just to extract images. If no visible image/export control exists, stop and tell me.
5. Import each exact Videosly still into VideoExpress as the opening frame, animate it and make a private silent clip. Import and first-frame selection are (to confirm in app). If those controls are unavailable, stop; do not generate replacement images in VideoExpress.
6. Match every accepted clip by its tag and preview using videosly_find_media {"source":"videoexpress"}. Assemble the returned ve:<id> clips in the approved order with their narration and my exact CloneVoice clone.
7. Poll and review the same Videosly project. Check clip order, applied clone, captions and actual duration. Tell me if playback could not be checked. Render an MP4 only if I ask; do not post or schedule.
```

## Example

“I already have my voice clone. Explain why water collects on the outside of a cold glass. Make it 30 seconds, in landscape.” Videosly prepares four source stills: the first droplets, water vapor in the air, condensation on the glass and droplets returning after a wipe. VideoExpress animates those exact stills. Videosly narrates and assembles the returned clips.
