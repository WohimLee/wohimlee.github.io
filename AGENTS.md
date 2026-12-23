# Website content

- **`Wohim-Resume/05_website_content/` is the sole source of approved website content.** In the `08_wohimlee.github.io/` submodule use `../05_website_content/`. In a standalone checkout use `../Wohim-Resume/05_website_content/`. Read its `AGENTS.md`, `README.md`, `site.yml` and `02_projects/timeline.yml` before creating, redesigning, switching or synchronizing pages.
- Use only the selected manuscripts and assets for both languages, including navigation, metadata, accessibility text, contact details, captions, credits, numbers, links, diagrams and images. Preserve the specified order and stable project IDs. Use separate manuscripts for homepage features, timeline cards and detail pages.
- Change layout to fit the approved copy. Do not rewrite, shorten, translate, invent or replace content while implementing the design. If content needs editing, update the source first when requested. Rendered HTML, SVG defaults, `i18n.js`, old variants, example cards and resumes cannot supply missing copy. If the source is unavailable, incomplete or inconsistent, report the affected fields and leave that content unchanged.
- Publish only approved material. Keep drafts, editorial notes and private files out of the site. A project detail page needs an architecture diagram and verified metrics with their measurement context. Media coverage is optional. Keep incomplete details unlinked.
- Before publishing, compare both languages, no-script defaults, section and project order, metadata, dates, metrics, links, anchors, asset files and credits with the source. Check the homepage, project timeline, affected detail pages and resume redirect. Never copy the manuscript directory wholesale into the public repository.
- For the current academic templates, run `uv run scripts/check_website_content.py` from the parent `Wohim-Resume` repository with the target version in `08_wohimlee.github.io/`. Resolve differences before publishing. When working in a standalone checkout, compare the actual target files directly as well.

# Publishing updates

- After completing and validating a repository update, review the diff and commit only files that belong to the task.
- For a routine update on `main`, run `git fetch origin` and check that the remote branch has no commits missing locally and that every outgoing commit belongs to the update. Push with `git push origin main`. If the user asks to keep changes local, follow that request.
- If the remote has diverged or GitHub requires a pull request, use the repository's normal branch and pull request flow. Never force-push `main`.
- A push to `main` triggers GitHub Pages. Confirm the remote commit and check the Pages deployment for that commit before reporting it as deployed.
