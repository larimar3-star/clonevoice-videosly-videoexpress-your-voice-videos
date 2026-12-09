# Animate source stills made in Videosly

Use browser automation at [VideoExpress](https://app.videoexpress.ai/). The recorded **Create Video From Prompt** controls were checked on 2026-12-04, but the workflow at that time created both the still and clip inside VideoExpress. The revised workflow requires VideoExpress to animate an image made in Videosly. The still import/upload and first-frame selection path is **(to confirm in app)**.

## Required order

1. Start only after the narration and shot list are approved and the still images have been created and saved/exported from Videosly. Keep the Videosly originals. Maintain a map from each scene to its source image file, shot duration and accepted take.
2. Open VideoExpress and find its visible import/upload control for a local image or media library. Import the exact Videosly still for the current shot. **(to confirm in app)** Make sure the imported still appears and can be selected as the clip's first frame. If the controls do not support this, stop; do not use **Create Image** or another VideoExpress image-generation path as a replacement.
3. Select **Vertical 9:16** or **Landscape 16:9** to match the final project. The recorded dialog offers these two ratios. Confirm the source still is framed correctly in the chosen ratio.
4. Keep **Share this in the public gallery** off. It was on by default in the recorded dialog. If privacy cannot be established, stop before submission. Keep the project private.
5. Enter the motion prompt for the approved shot. Lead with a unique project/scene/take tag. Describe only camera movement, the action and where the shot ends; the source image supplies the opening frame. Disable **Automatically enhance my video prompt**, **Use Creative mode**, **Use Consistent Character**, **Lipsync HD Video** and **Narration Video**. Enable **Advanced Mode** and **Video Only (No Sound)**.
6. Enable **Manual Video Length, sec** and set a whole-second target between 3 and 10 seconds. Recheck the target, aspect ratio, imported starting image and private-gallery setting. Click **Create Video** once.
7. Open **Media Library → My Media → My AI Videos**, find the tagged clip and preview the finished take. Compare its first frame with the Videosly source still. Check motion, sound and actual playback length. Record the accepted take. If the submission is unclear, find the tagged take before retrying. Give a replacement a new take number.

## Confirmed and unconfirmed controls

Confirmed in the earlier run: prompt-created start images, ratio controls, gallery privacy checkbox, advanced mode, silent video, manual duration, generation notice and tagged result in the media library. Those controls describe the old VideoExpress-image path and must not be used to replace a Videosly still.

**(to confirm in app):** image upload/import, choosing an imported still as the first frame, and the final rendered clip preserving that source frame. Verify these in the visible signed-in UI before starting production. After a clip finishes, Videosly's connected media search returns `ve:<id>`; use that ID during final Videosly assembly.
