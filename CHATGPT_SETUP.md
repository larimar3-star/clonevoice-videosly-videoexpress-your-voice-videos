# Run the Videosly-first workflow in ChatGPT

1. Open a conversation with browser automation and access to the Videosly MCP in the same chat. You also need signed-in access to Videosly, VideoExpress and CloneVoice. [Videosly setup help](https://videosly.ai/knowledge-base/getting-started/)
2. Paste the [compact prompt](PROMPT_COMPACT.md) and describe your idea. If you already have a completed CloneVoice clone, no new MP3 is required. If you want to make a new clone, provide your MP3 and confirm that it is your voice or that you have permission.
3. The agent checks the connector and voice, then shows you the script and shot plan. Approve the exact narration before any generation.
4. The requested order is **Videosly source images → VideoExpress animation of those same images → Videosly final assembly with your CloneVoice narration**. Videosly standalone image generation/export and VideoExpress still import/first-frame selection are currently **(to confirm in app)**. If either control is unavailable, the agent must pause and tell you which step is blocked rather than switch to VideoExpress-generated images.
5. Keep login, codes, keys, permissions, authorization, consent, terms and billing inside the relevant app. If a private user step is needed, finish it there and return on a nonsensitive page.
6. Review the final editable Videosly project. Confirm it uses the intended clone and clips. Ask for an MP4 only when you want a downloadable file.
