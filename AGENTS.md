# Instructions for AI contributors

Read [README.md](README.md) for the architecture, data contract, local build
commands, and publishing context. These instructions apply throughout the repo.

## Scope and source files

- This is a small static Jekyll/Primer site indexing external Perl Advent
  articles. Keep changes proportional to that purpose.
- Article additions and corrections belong in `_data/posts.json`. Do not
  hand-maintain duplicate table rows in `index.md` or invent article metadata.
- Homepage prose and table rendering live in `index.md`; custom styles live in
  `assets/css/style.scss`; analytics uses the local theme include override.
- Layouts and Sass partials come from the theme gem. Inspect the theme before
  adding local layout overrides to solve a rendering problem.

## Preserve these behaviours

- Sort article rows by date ascending, using zero-padded `YYYY-MM-DD` strings.
- Require `subject.name` and support a missing `subject.url` as plain text.
  Omit an unavailable URL; an empty string is truthy in Liquid.
- Keep the Markdown table contiguous after Liquid expansion. Preserve the
  loop's whitespace controls and check the rendered HTML after template edits.
- Preserve YAML front matter in `index.md` and `assets/css/style.scss`, the
  theme import before custom CSS, image alt text, and relative asset URL filter.
- Treat the domain, analytics ID, and author/contact links as site configuration;
  preserve them during unrelated work. Disable analytics in a local config
  overlay when previewing, as described in the README.

## Verification and handoff

- Run `python3 -m json.tool _data/posts.json > /dev/null` for data edits and
  `git diff --check` for all changes. There is no repository test runner.
- For rendered changes, use the README's Pages-compatible build and inspect
  the five-column table, both subject-link branches, layout, image, and links.
- A bare Jekyll build can succeed without applying the default layout. Check
  the output, and report dependency failures or skipped checks explicitly.
- Keep generated output, caches, and local gem tooling outside version control.
- Keep README instructions accurate when changing the schema or build behaviour.
  README.md and AGENTS.md are intentionally excluded from the public site.
