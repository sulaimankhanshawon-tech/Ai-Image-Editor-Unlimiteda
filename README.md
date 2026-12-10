# AI Image Editor

A single-page web app that edits images with Google Gemini. Upload a photo, describe the change, optionally refine your prompt with AI, generate the result, download it, and even generate a short story from it.

Everything runs in the browser. There is no backend.

## Use it

1. Open the live site.
2. Paste your Gemini API key (free from [Google AI Studio](https://aistudio.google.com/apikey)) and click **Save**.
3. Upload an image, describe your idea, and click **Generate Image**.

The key is stored only in your browser's localStorage and sent directly to Google. It is never committed to this repo.

## Deploy on GitHub Pages

1. Create a new repository and upload `index.html`, `.nojekyll`, `.gitignore` and `README.md` to the root of the `main` branch.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. After a minute the site is live at `https://<username>.github.io/<repo-name>/`.

## Notes

- Models used: `gemini-2.5-flash` (text) and `gemini-2.5-flash-image` (image editing).
- Never hardcode an API key in `index.html`. Anything in a public repo is public.
- Tailwind is loaded from its CDN, which is fine for a small personal tool.
