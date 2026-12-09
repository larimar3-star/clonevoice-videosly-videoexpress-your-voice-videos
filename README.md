# Videosly → VideoExpress → Videosly, with your cloned voice

Start with an idea. Draft the scenes and narration, create the scene images in Videosly, animate those same images in VideoExpress, then bring the finished silent clips back into Videosly. Videosly assembles the final video and uses your connected CloneVoice clone for narration.

**Workflow revision 0.4.0 — Videosly-first image handoff.** The prior end-to-end test used VideoExpress to create both the image and clip. It confirmed the final Videosly assembly with VideoExpress media and `clonevoice:<numeric id>`, but it did **not** verify exporting Videosly-generated images into VideoExpress. That handoff is marked **(to confirm in app)** throughout this revision. See [what the earlier test covered](docs/tested-run.md).

## Quick start

1. Use a chat with browser automation, the Videosly MCP, and access to all three apps. Read the current Videosly guide and usage limits.
2. Give the agent an idea and requested language, length and format. The agent writes a shot-by-shot narration and asks you to approve it before generating anything.
3. In Videosly, create one source image for each approved shot. Keep those originals in Videosly and export/download them. **(to confirm in app)** The Videosly MCP currently exposes image generation as part of video creation; it does not document a standalone image-generation tool. The signed-in image-generation and export controls must be confirmed in the app.
4. Import each original image into VideoExpress and animate it into a private silent clip. Do not ask VideoExpress to invent a replacement image. **(to confirm in app)** Confirm that the imported image can be selected as the starting frame.
5. Match each finished VideoExpress clip to its shot, then return the clips to Videosly through the connected VideoExpress library. Assemble them with the approved narration and the exact connected CloneVoice clone.
6. Review the editable Videosly project. Request an MP4 when you want a downloadable file.

If Videosly cannot create/export the stills, or VideoExpress cannot animate the imported stills, stop at that handoff and report the missing control. Do not silently substitute VideoExpress-generated images or a built-in narrator.

## How the apps connect

| Stage | App and route | Required result |
|---|---|---|
| Plan | Videosly MCP and browser | Approved narration, shot list and matching image prompts. |
| Source images | Videosly app **(to confirm in app)** | One approved still image per shot, saved/exported from Videosly. The current MCP has no documented standalone image-generation call. |
| Animate | VideoExpress browser **(to confirm in app)** | Each Videosly still is imported and used as the first frame for one private, silent clip. Do not generate a new start image in VideoExpress. |
| Narrate and assemble | Videosly MCP | Match `ve:<id>` clips to shots and call `videosly_generate_video` with the approved narration and `look.voice: "clonevoice:<numeric id>"`. |

The CloneVoice clone must already exist and be connected to Videosly. Use the numeric `id` from the clone's result block in CloneVoice My Voices, not its `uuid`. If the ID cannot be confirmed or the clone is not applied to the final project, stop before delivery. Keep login, credentials, consent, authorization and billing screens with the user.

## Files

| File | Use |
|---|---|
| [Playbook](PLAYBOOK.md) | Full Videosly-first process and checkpoints |
| [System prompt](SYSTEM_PROMPT.md) · [Compact prompt](PROMPT_COMPACT.md) | Instructions for an assistant or one chat |
| [ChatGPT setup](CHATGPT_SETUP.md) · [Claude instructions](CLAUDE.md) · [Agent instructions](AGENTS.md) | Set up or run the workflow |
| [Agent skill](skills/clonevoice-videosly-videoexpress-your-voice-videos/SKILL.md) | Installable workflow with app references |
| [Videosly image-first handoff](skills/clonevoice-videosly-videoexpress-your-voice-videos/references/videosly-image-first-flow.md) | Source image generation/export and transfer checkpoints |
| [Videosly browser fallback](skills/clonevoice-videosly-videoexpress-your-voice-videos/references/videosly-browser-fallback.md) | One-step fallback for unsupported Videosly operations |
| [VideoExpress browser flow](skills/clonevoice-videosly-videoexpress-your-voice-videos/references/videoexpress-browser-flow.md) | Animate imported Videosly stills into silent clips |
| [Videosly MCP flow](skills/clonevoice-videosly-videoexpress-your-voice-videos/references/videosly-mcp-flow.md) | Clone selection, clip matching, assembly and review |
| [Changelog](CHANGELOG.md) · [Earlier test run](docs/tested-run.md) | Revision history and the scope of existing verification |
