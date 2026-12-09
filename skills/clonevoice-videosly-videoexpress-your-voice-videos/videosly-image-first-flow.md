# Videosly-first source-image handoff

This is the required visual order for the revised workflow:

1. Create and save the approved scene stills in Videosly.
2. Transfer those exact files to VideoExpress and animate each into a private, silent clip.
3. Bring the completed clips back through Videosly's connected VideoExpress library.
4. Assemble the clips in Videosly and narrate with the user's exact connected CloneVoice clone.

## What the current interfaces establish

- The Videosly MCP guide describes picture generation as part of `videosly_generate_video`. No standalone MCP tool for creating or exporting a still image is documented in the available schema.
- The Videosly MCP can search the user's uploaded media library and can use VideoExpress clips found with `videosly_find_media {"source":"videoexpress"}`.
- The VideoExpress prompt dialog can create an image and animate it into a clip. The recorded flow starts with an image created in VideoExpress.
- A prior full run confirmed final Videosly assembly with VideoExpress clip IDs and the `clonevoice:<numeric id>` voice. It used VideoExpress-generated start images.

Therefore these two operations remain **(to confirm in app)**:

1. A standalone Videosly image-generation and export/download path.
2. A VideoExpress upload/import path that selects each Videosly still as the image-to-video starting frame.

Do not claim either operation works until the signed-in controls are visible and the result is confirmed. Do not replace Videosly's stills with VideoExpress-generated images. Do not call `videosly_generate_video` as a disposable draft to extract pictures: it makes spoken narration, may generate CloneVoice takes and can consume the user's allowance.

## Live workflow when both controls are present

1. After narration approval, make one still per scene using Videosly's image tool. Use the approved character and location references, shot angle, action, aspect ratio and a fresh project/scene tag. Avoid baking captions or dialogue into the art.
2. Save each still in Videosly and use its visible export/download control. Keep one file per scene and map filenames to the approved scene order. Do not expose a public share link unless the user requests it.
3. Review all exported stills first. Propose which scene images should be animated, naming each scene and the reason it benefits from motion; pair each pick with a concise camera move/action. Let the user approve the picks and motion before proceeding. A still can remain unanimated when motion adds little. Do not animate unapproved extras or silently swap picks.
4. In VideoExpress, import each approved file through its visible upload or media-library control. Select the imported still as the first frame. Add only the approved movement, camera path, and atmosphere needed to animate the same scene. Keep gallery sharing off and output silent. If the selected first frame cannot be verified, do not click Create Video.
5. Preview each clip and compare its first frame with the saved Videosly still. Record a unique project/scene/take tag and accept only matched clips.
6. Let each accepted clip finish. Use `videosly_find_media` to match the exact VideoExpress clip by tag and preview. Put its `ve:<id>` into the corresponding segment of the final Videosly composition.
7. Set `look.voice` to `clonevoice:<numeric id>` taken from the completed CloneVoice result block. Use only the numeric `id`, not the `uuid`. Generate the final Videosly project once, in approved order. Verify the applied clone and every clip in the same project before delivery.

## Stop conditions

- Videosly offers no visible still-image creation or export: stop after the storyboard, report which control is missing, and do not make VideoExpress source images.
- VideoExpress cannot import a Videosly still or cannot select it as the opening frame: stop before animation and report the control. Do not substitute a VideoExpress-generated image.
- The final VideoExpress connection does not expose a finished clip or the correct CloneVoice clone: keep existing work, report the exact gap and do not silently substitute media or a built-in narrator.
- Either app requires private credentials, authorization, terms, consent or billing: hand control to the user for that screen and resume after they return to a nonsensitive page.
