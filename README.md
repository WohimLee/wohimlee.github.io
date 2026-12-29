# wohimlee.github.io

A bilingual personal site with three homepage designs and a contact section for resume requests.

## Select the homepage

Use `academic-feature` as the baseline for homepage design and development. Set `homepage_variant` in [`_config.yml`](_config.yml) to select the live version. GitHub Pages builds that version at `https://wohimlee.github.io/` on each push to `main`.

| Value | Homepage |
| --- | --- |
| `black` | Original black homepage with a signal-field hero |
| `academic-masthead` | Centered Baskerville masthead and three project columns |
| `academic-feature` | Didot headline with all featured projects open by default. Each project collapses independently. |

To switch or roll back, edit the value, preview, and commit it to `main`. An absent or unrecognized value selects `black`. Jekyll keeps the homepage templates in `_includes/` and publishes the selected version as `/` and `/index.html`.

## Preview locally

Install Jekyll with `gem install github-pages` if it is missing. Then run:

```bash
jekyll serve --destination /tmp/wohimlee-pages
```

Open `http://localhost:4000`. Restart Jekyll after changing `_config.yml`.

## Content source

Use `Wohim-Resume/05_website_content/` for all site copy and media. See [the content rules](AGENTS.md) for source paths, approval and verification. Update the manuscripts first. This site keeps its own published copies, so editing a manuscript alone does not deploy a change. Check older variants against the approved manuscripts before switching.

## Implementation files

- `index.html` — selects the homepage template
- `_includes/homepages/black.html` — original homepage
- `_includes/homepages/academic.html` and `academic.css` in the same folder — shared markup and styles for both academic designs
- `experience.html` and `projects.css` — project timeline grouped by employment dates. All cards use the same heading style, independent of the page language.
- `_includes/project-timeline.html` — one card template for every entry in `_data/project_groups.yml`. Regenerate the data, covers and translations with `uv run scripts/sync_project_cards.py` in the parent repository.
- `_includes/paper-header.html` and `_includes/paper-footer.html` — navigation shared by the academic homepages and timeline
- `_includes/homepages/nexa.svg` — inline diagram for the NEXA project
- `paper.css` — typography, navigation, work history, and education shared by the academic homepages
- `projects.html` — forwards old links to `experience.html`, preserving query parameters and fragment IDs when JavaScript is available.
- `resume.html` — redirects older resume links to the homepage contact section
- `styles.css` — original black homepage and 404 page
- `i18n.js` — published Chinese and English translations
- `app.js` — language state, motion preference, project links, and signal canvas
- `favicon.svg` — the local `W/` browser mark
- `404.html` — not-found page

Mirror the approved translations in the `zh` and `en` dictionaries in `i18n.js`, and update the corresponding HTML and SVG defaults for visitors without JavaScript. The black homepage defaults to English. The academic homepages default to Chinese. All versions use the browser's saved language preference when available.

## Publish updates

Preview and verify your changes locally, then commit the files for the update. From `main`, use `git fetch origin` and `git log --oneline --left-right origin/main...HEAD` to confirm the remote has no commits missing locally and review the commits you are about to publish.

```bash
git push origin main
```

GitHub Pages deploys automatically after a push to `main`. Check the deployment for your commit in [GitHub Actions](https://github.com/WohimLee/wohimlee.github.io/actions), then verify the [live site](https://wohimlee.github.io/).
