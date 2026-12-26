# Deploying the profile README

## 1. Create the special repo

On GitHub (while logged in as `pmunos3`):

1. **New repository** → name: **`pmunos3`** (exactly matches username)
2. Visibility: **Public** (required — GitHub ignores private profile READMEs)
3. **Do NOT** check "Add a README" (we'll push one)
4. Create

## 2. Push this scaffold

```bash
cd ~/Work/pmunos3-profile-readme
git init -b main
git add README.md .github/workflows/snake.yml
git commit -m "Initial profile README"
git remote add origin git@github.com:pmunos3/pmunos3.git
git push -u origin main
```

## 3. Trigger the snake animation once

The snake workflow runs every 12 hours automatically, but for the first render:

- GitHub repo → **Actions** tab → "Generate contribution snake" → **Run workflow**
- After ~30 s it commits the SVGs to an `output` branch
- The README's `<picture>` block then renders them

Until that first run completes, the snake area will show a broken image — expected.

## 4. Verify

Visit `https://github.com/pmunos3` — the README should appear above the pinned repos.

## Customization pointers

- **Color theme**: README uses `tokyonight` + purple (`#A78BFA`, `#6D28D9`) throughout. Swap `theme=tokyonight` for `dracula`, `radical`, `synthwave`, `catppuccin_mocha`, etc. in the three stats-widget URLs.
- **Typing lines**: edit the `lines=` query param of the `readme-typing-svg` URL at the top; separate lines with `;`, URL-encode spaces as `+` and `%2B` for `+`.
- **Pinned repos**: separate from the README — set those on `github.com/pmunos3` → "Customize your pins".
- **Profile view counter**: `komarev.com/ghpvc` — remove if you don't want it.
