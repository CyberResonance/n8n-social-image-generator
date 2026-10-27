# Social Media Image Generator (n8n)

Send one brief and get images sized for each platform you choose, made with Google's Gemini 3.1 Flash Image ("Nano Banana 2").
The images are saved to a Google Drive folder, and the response lists the links.

```mermaid
flowchart LR
    W[POST /webhook/social-image] --> P[Plan images: one per platform]
    M[Manual test] --> P
    P --> G[Gemini image 1K] --> F[Image to file] --> O{Image returned?}
    O -->|yes| D[Upload to Google Drive] --> S[Summary] --> R[Respond]
```

## Platform presets

| `platforms` value | Aspect ratio |
|---|---|
| `instagram_post` | 4:5 |
| `instagram_story`, `youtube_short` | 9:16 |
| `linkedin`, `facebook` | 1:1 |
| `x_post`, `youtube_thumbnail` | 16:9 |

Every prompt has the same rules added: no text unless you ask for it, no logos or trademarks, and no real people.
Platforms the generator doesn't know are skipped. If none of the requested platforms are known, the request fails with the list of valid names.

## Setup

1. Credentials:
   - **Google Gemini (PaLM) API**: [get a key](https://aistudio.google.com/apikey). Image models need a billing-enabled project.
   - **Google Drive OAuth2**.
2. **Workflows → Import from file** → [`Social_Image_Generator.json`](Social_Image_Generator.json), then select both credentials.
3. In *Upload to Google Drive*, replace `YOUR_DRIVE_FOLDER_ID` with your folder ID. The ID is the last part of the folder URL.
4. Click **Test workflow** to generate 3 sample images, then activate the workflow.

## Usage

```bash
curl -X POST https://<your-n8n>/webhook/social-image \
  -H "Content-Type: application/json" \
  -d '{"prompt": "A cozy home office at night, neon city outside the window", "style": "cinematic, teal and orange", "platforms": ["instagram_post", "instagram_story", "youtube_thumbnail"], "name": "home office"}'
```

Response:

```json
{ "ok": true, "count": 3, "files": [ { "platform": "instagram_post", "aspectRatio": "4:5", "fileName": "home-office-instagram_post.png", "link": "https://drive.google.com/..." } ] }
```

If the model blocks or skips an image, that entry gets an `error` with the finish reason instead of a link, and the other images still go through.

## Development

[`generate_workflow.py`](generate_workflow.py) builds the JSON. `python test_workflow.py` runs 6 tests:
- structure checks;
- a check that no secrets are in the JSON;
- platform presets and the invalid-platform error;
- image-to-file conversion;
- blocked-image handling and the summary.

The Code-node logic in these tests runs in Node.js.

## Costs and limits

- Roughly $0.03–0.04 per 1K image (Gemini 3.1 Flash Image; check current pricing). Three platforms cost about $0.10.
- Requests go out one at a time, 1 s apart, to stay under per-minute rate limits.
- Output is 1K. Change `imageSize` in *Gemini Image* to `2K` for sharper images, which cost more.
- Use `gemini-2.5-flash-image` as a fallback model if 3.1 is not available in your region.

## Status

Verified on 2026-10-27 on a self-hosted n8n. The full flow ran from the manual trigger to the response, with the Gemini and Drive outputs pinned so no paid image calls were made. The model name was checked against the live Gemini API (available). 6 local tests pass.

## License

MIT, see [LICENSE](LICENSE). Built by [CyberResonance](https://cyberresonance.io).
