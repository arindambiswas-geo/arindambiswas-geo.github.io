# Arindam Biswas — personal website

Static site for GitHub Pages. No build step needed.

## Publish on GitHub Pages

1. Create a new public repository on GitHub.
   - For the address `https://<username>.github.io`, name it exactly `<username>.github.io`.
   - Any other name gives `https://<username>.github.io/<repo-name>/`.
2. Upload everything in this folder (`index.html`, `.nojekyll`, `README.md` and the `img` folder) to the root of the repository.
   On github.com: **Add file → Upload files**, drag the files and the `img` folder in, then **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After a minute or two the site is live at the address shown on that page.

## Editing later

- Text: edit `index.html`. Publications, talks, timeline, fieldwork, skills and grants are lists near the bottom of the file inside the `<script>` block.
- Images: replace files in `img/` with new ones of the same name.
