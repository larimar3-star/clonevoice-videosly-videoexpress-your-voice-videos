# Create the visuals in Videosly, animate them in VideoExpress, narrate in Videosly

The finished deliverable is one editable Videosly project. Videosly is the source of the approved scene images and the final video. VideoExpress animates those same images into private, silent clips. The final Videosly composition uses the connected CloneVoice clone for narration.

**Status:** The earlier 2026-12-04 end-to-end run confirmed VideoExpress clips can reach Videosly and be assembled with a CloneVoice voice. That run made the start images in VideoExpress, so it does not verify this Videosly-first image handoff. Videosly standalone image creation/export and VideoExpress importing those stills are **(to confirm in app)**. See [image-first handoff](skills/clonevoice-videosly-videoexpress-your-voice-videos/references/videosly-image-first-flow.md) and [earlier test scope](docs/tested-run.md).

## 1. Collect the idea and check access

Use the user's idea and existing preferences. Ask only for missing essentials such as the idea, language or aspect ratio. Defaults are about 30 seconds, 9:16, captions on and no music. Establish voice ownership or permission before cloning a new recording. The user handles sign-in, credentials, API keys, permission grants, terms, consent, billing, purchases and account-management screens privately.

Check that browser control and the Videosly MCP are available in this conversation. Call `videosly_get_guide {}` and `videosly_get_usage {}`; read current tool schemas and plan limits before any generation. A Videosly connection to VideoExpress and an existing CloneVoice-to-Videosly connection are required for the documented final assembly. If a connection needs authorization, hand control to the user before the sensitive screen.

## 2. Find the existing CloneVoice clone

Reuse the user's completed clone if it exists. Otherwise follow the [CloneVoice browser procedure](skills/clonevoice-videosly-videoexpress-your-voice-videos/references/clonevoice-browser-flow.md). Use the numeric `id` in the clone result block, never its `uuid`. The direct Videosly voice value is `clonevoice:<numeric id>`. The connected clone is not listed by `videosly_find_options`; an empty voice search does not prove the connection is broken.

If the exact clone ID or a viable way to select that clone in this project's Videosly editor cannot be confirmed, do not substitute a built-in narrator. Follow the [voice fallback](skills/clonevoice-videosly-videoexpress-your-voice-videos/references/videosly-browser-fallback.md) and resume on the same project.

## 3. Write and approve the story before generation

Break the idea into one visible action per shot. Target 3–10 seconds per shot and roughly 30 seconds total unless the user asks otherwise. Draft the exact narration and a paired image/motion prompt for every shot. Show the narration in playback order, with target seconds and requested format. Wait for the user's OK before creating images, clips or narration. Reapprove any changed narration.

## 4. Generate and save every source image in Videosly

Use the visible Videosly image-generation controls to create one still for each approved shot, keeping characters, locations and visual continuity consistent. Save the originals in the user's Videosly project or library and export/download them for transfer. Do not start the final narrated video yet.

**(to confirm in app)** The current Videosly MCP has `videosly_generate_video`, which generates picture(s) from captions as part of a narrated video, but no documented standalone image-generation or image-export call. Use a visible standalone image tool in the Videosly app only if it is actually present. Do not create a temporary narrated video just to obtain pictures: it could generate unwanted voice takes or consume plan allowance. If no standalone way to make and export the images is available, stop before VideoExpress generation and report that blocker.

Follow the [Videosly image-first handoff](skills/clonevoice-videosly-videoexpress-your-voice-videos/references/videosly-image-first-flow.md). Confirm each exported still is the intended image, and keep an ordered map from shot number to its Videosly image file.

## 5. Animate those exact images in VideoExpress

Before opening VideoExpress, review the finished Videosly stills and propose exactly which scene images to animate. Show the scene number and a short reason for each pick, plus its proposed camera move/action. Choose images where motion will add story value; a still may remain still when animation would distract or add little. Wait for the user's approval of the picks and motion. Do not animate extra images or change an approved pick without asking.

After approval, at app.videoexpress.ai import each selected still exported from Videosly. Use that imported still itself as the clip's first frame, then add only the approved camera movement and action. Make one private, silent clip per approved pick. Keep aspect ratio consistent. Do not run VideoExpress's image generation or replace a supplied source still with a newly generated start image.

**(to confirm in app)** The recorded VideoExpress dialog supports image-to-video from an image generated within VideoExpress. The import path and selecting an imported Videosly image as the start frame have not yet been verified. Confirm both controls in the visible app. If they are missing, stop and name the exact import/selection limitation; do not silently change the workflow.

Keep public gallery sharing off. Keep **Video Only (No Sound)** on, lip sync and narration off, and image/video prompt enhancement off. Use a short unique project/shot/take tag in each prompt and a matching filename when importing. Choose a target length from 3 to 10 seconds. Preview each result and record the accepted take. See the [VideoExpress reference](skills/clonevoice-videosly-videoexpress-your-voice-videos/references/videoexpress-browser-flow.md).

## 6. Match the returned clips

Wait for each accepted clip to finish in VideoExpress. Call `videosly_find_media {"source":"videoexpress"}` and match each exact take by its tag, label and preview. Use the `ve:<id>` returned by Videosly MCP. Keep the ordered map: shot, approved line, source image, accepted VideoExpress take and `ve:` ID. If any take is missing, wait for sync and look it up again. Never fill a gap with a similar clip or a stock image.

## 7. Assemble and narrate in Videosly with the clone

Call `videosly_find_options` for any requested caption preset, music and visual settings. Prepare one `videosly_generate_video` composition in approved shot order. Each segment contains the approved narration and its matched VideoExpress clip as `images: [{"media":"ve:<id>","volume":0}]`. Set `look.voice` to the exact `clonevoice:<numeric id>`, along with the requested aspect ratio and captions. Use a unique `idempotencyKey`; keep the returned `videoId`.

Do not omit the voice field and do not accept the default narrator silently. Before making the project, verify the connected clone is available and matches the user. If the direct ID route fails, use the documented same-project picker fallback only if it can apply this exact clone. If a route would require an unapproved provisional voice, stop and ask first. A temporary built-in voice is never the finished product.

One cloned-voice job at a time. Follow the [stall guard](skills/clonevoice-videosly-videoexpress-your-voice-videos/references/stall-recovery.md) for polling, retry and recovery. Do not duplicate a timed-out generation: reconcile its `videoId` first.

## 8. Review and deliver

Poll `videosly_get_video` at its `pollAfterSec` until `status` is `ready` or `failed`. Open the same ID with `videosly_open_video`. Confirm the five requested points: correct clip order, correct clone selected, narration text/order, captions and runtime. If playback cannot be heard, say that; do not claim you listened. If the clone is missing or a default voice was used, fix the same project or stop with the specific blocker.

Use supported `videosly_edit_video` operations on the same project. For one unsupported edit, use the browser fallback for only that edit, then read the same project back through MCP. Deliver the actual player or returned URL, project ID, voice applied and any remaining checks. Render/download an MP4 only when requested. Do not publish, schedule or delete as part of this workflow.
