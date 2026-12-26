# Asset slots

Drop your files at these exact paths and names so the README picks them up with no edits.

| Slot | File | Where it appears | Recommended size |
|---|---|---|---|
| Logo | `assets/logo.png` | Centered at the top of the hero + small echo in the footer | Square, 400×400 px minimum, transparent PNG |
| IRL portrait | `assets/avatar.jpg` | Floated right of the "About Me" bio | Square, 400×400+, JPG or PNG (circle-crop first if you want a circular look — GitHub strips CSS) |
| Banner — Tech Stack | `assets/banner-stack.png` | Full-width thin banner above "Tech Stack" | 1280×240 px (≈16:3) |
| Banner — Stats | `assets/banner-stats.png` | Above "GitHub Stats" | 1280×240 px |
| Banner — Brand / Snake | `assets/banner-brand.png` | Above "Contribution Snake" | 1280×240 px |

## Notes

- **File names are case-sensitive on GitHub.** Match the table exactly.
- **PNG for anything with transparency, JPG for photos.** Keep each file under ~500 KB — profile pages feel sluggish with heavy images.
- **Circular avatar trick**: GitHub strips inline `style=`, so a `border-radius: 50%` won't apply. Either accept the square crop, or pre-mask the image to a transparent-background circular PNG in Canva / GIMP / `convert` before saving as `avatar.jpg` (rename to `.png` in that case and update the README path).
- **Light/dark awareness**: if you want a banner that swaps for GitHub's dark mode, make a `-dark.png` variant and wrap the `<img>` in a `<picture>` block — ask and I'll wire it.
