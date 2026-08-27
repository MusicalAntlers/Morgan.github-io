[README.md](https://github.com/user-attachments/files/31527671/README.md)

# Resume Site

A single-file HTML resume, styled as a "case file" — the letterhead, tab navigation, and system-flow diagram all borrow from the loan-underwriting systems (Encompass-style folder tabs) and translate them into the software-engineering skills being built alongside them.

## Deploy with GitHub Pages (no build step needed)

1. Create a new repo on GitHub — e.g. `morgan-p-williams.github.io` (this exact name, using your GitHub username, gives you a live site at the root domain) **or** any other name like `resume`.
2. Add `index.html` (this file) to the repo root and push:
   ```bash
   git init
   git add index.html
   git commit -m "Add resume site"
   git branch -M main
   git remote add origin https://github.com/MusicalAntlers/<your-repo-name>.git
   git push -u origin main
   ```
3. On GitHub: go to the repo's **Settings → Pages**.
4. Under "Build and deployment," set **Source** to "Deploy from a branch," pick **main** and **/ (root)**, then **Save**.
5. GitHub gives you a URL within a minute or two:
   - `https://musicalantlers.github.io/<your-repo-name>/` — or
   - `https://musicalantlers.github.io/` if you used the special `<username>.github.io` repo name.

## Editing later

Everything — text, colors, layout — lives in the one `index.html` file: HTML in the body, CSS in the `<style>` block, and a small scroll-spy script at the bottom. No dependencies to install.
