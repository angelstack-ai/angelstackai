# algelstack-ai

A lightweight, responsive, one-page portfolio for a Python developer focused on applied AI engineering.

## Stack
- HTML5
- CSS3
- Vanilla JavaScript
- GitHub Pages

No build step, package manager, backend or framework is required.

## Run locally
Open `index.html` in your browser. For a local server, you can use Python:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages
1. Create a GitHub repository named `algelstack-ai` (or use another repository name).
2. Upload the contents of this folder to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.

For a project site, the URL will look like `https://YOUR-USERNAME.github.io/algelstack-ai/`.

## Personalise before publishing
Search in `index.html` and replace:
- `your.email@example.com` with your public contact email.
- `yourusername` in the GitHub and LinkedIn URLs with your actual usernames.
- The example project descriptions with real projects, repositories and outcomes. The current entries are clearly labelled as representative concepts, not claims of completed work.

## Customisation
The electric-blue palette is defined near the top of `css/style.css` using CSS variables. The site uses Google Fonts when online and falls back to system fonts if unavailable.
