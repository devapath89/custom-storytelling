# custom-storytelling (Fantasia export)

This bundle contains masks, characters, memories (Markdown with front-matter), and relationship definitions,
ready to commit to your GitHub repo.

## Structure
- `masks/` — narrative masks (JSON)
- `characters/` — character profiles (JSON)
- `memories/` — memories (Markdown + YAML front-matter)
- `relationships/` — relationship engine seeds (YAML)
- `manifest.json` — checksums and counts
- `CHANGELOG.md` — export summary

## Quick Push
```bash
unzip custom-storytelling_export.zip -d custom-storytelling
cd custom-storytelling
git init
git remote add origin https://github.com/devapath89/custom-storytelling.git
git checkout -b main
git add .
git commit -m "Fantasia auto-export — ready for main branch"
git push -u origin main
```
