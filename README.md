# Pixie the Elf writes Perl

A small Jekyll site collecting Dave Cross's Perl Advent calendar stories about
Pixie the Elf. The published site is <https://pixie.perlhacks.com>.
The articles live on other sites; this repository maintains their catalogue.

## Repository map

| File | Purpose |
| --- | --- |
| [`_data/posts.json`](_data/posts.json) | Article records; the source of truth for the table. |
| [`index.md`](index.md) | Homepage copy, metadata, hero image, Liquid table template, and author/contact links. |
| [`christmas.md`](christmas.md) | Reader's guide to the Christmas folklore behind the stories; published at `/christmas/`. |
| [`_config.yml`](_config.yml) | Site metadata, canonical URL, theme, analytics ID, plugins, and build exclusions. |
| [`assets/css/style.scss`](assets/css/style.scss) | Imports Primer's styles, then adds the home link and hero image rules. |
| [`_includes/head-custom-google-analytics.html`](_includes/head-custom-google-analytics.html) | Overrides Primer's analytics include with GA4 code. |
| [`pixie-the-elf.png`](pixie-the-elf.png) | Homepage hero and social sharing image (1536 × 1024). |
| [`CNAME`](CNAME) | Custom domain for GitHub Pages. |
| [`AGENTS.md`](AGENTS.md) | Working instructions for AI contributors. |

There is no application server, database, Perl program, or client-side article
loader. There are no repository-defined tests, build scripts, GitHub Actions
workflows, Gemfile, or dependency lockfile.

## How the page is built

Jekyll loads `_data/posts.json` as `site.data.posts`. The Liquid template in
`index.md` sorts records by `date` ascending, then emits a five-column Markdown
table. Markdown conversion produces the HTML table. Year and display date
(`4 Dec`, for example) both come from the same date field.

Every article title links to its external URL. A subject becomes a link only
when `subject.url` is present; otherwise it is plain text. There is no scheduled
publication filter for these data records: adding a future date makes that row
visible on the next build.

The `jekyll-theme-primer` gem supplies layouts, Sass partials, and head includes;
they are not checked into this repository. GitHub Pages enables
`jekyll-default-layout`, which supplies the layout omitted from `index.md`'s
front matter. The page and site titles currently match, which also prevents
Primer from inserting a second site-title heading above the content.

The Sass file's empty YAML front matter is required for Jekyll processing.
Keep the theme import before custom styles. The hero image URL uses Jekyll's
`relative_url` filter; the front matter `image` value supplies social metadata
through `jekyll-seo-tag`. Site and homepage descriptions are defined separately.

Primer's head include calls the local analytics override. It emits the Google
tag only when `google_analytics` is truthy. The include has no environment check,
so browser previews also load analytics unless the setting is overridden.

## Add or update an article

1. Edit `_data/posts.json`, adding an object to its top-level array. Keep the
   file in chronological order for readability, although rendering sorts it.
2. Use the article's publication date, original title, calendar name, and
   canonical article URL. The articles themselves stay at their original hosts.
3. Set `subject.name`. Include `subject.url` only when a useful destination is
   known; omit the key for a plain-text subject.
4. Validate the JSON and preview the rendered table using the checks below.

This existing record demonstrates all fields:

```json
{
  "date": "2023-12-20",
  "site": "Dancer Advent Calendar",
  "title": "Dancing with HTMX",
  "url": "https://advent.perldancer.org/2023/20",
  "subject": {
    "name": "HTMX",
    "url": "https://htmx.org/"
  }
}
```

| Field | Contract |
| --- | --- |
| `date` | Required string in zero-padded `YYYY-MM-DD` format. This also makes the sort chronological. |
| `site` | Required calendar/publication name. |
| `title` | Required article title. |
| `url` | Required absolute article URL; prefer HTTPS. |
| `subject.name` | Required display label for the topic. |
| `subject.url` | Optional absolute topic URL; omit rather than supplying an empty string. |

These are editorial conventions, not an enforced JSON schema. Values go through
Liquid into Markdown, so review punctuation carefully: a literal `|` in a cell
can split the table, and brackets in a title can affect its link. Preserve the
template's line breaks and Liquid whitespace controls; blank lines between rows
can break a Markdown table.

## Local build and preview

Install Ruby and Bundler first. Follow GitHub's
[local Jekyll setup guide](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/testing-your-github-pages-site-locally-with-jekyll)
for platform prerequisites. The following Bash commands create a temporary
Gemfile and output directory, keeping local tooling outside the checkout.
Run them from the repository root in the same shell:

```bash
pixie_source="$PWD"
pixie_preview="$(mktemp -d /tmp/pixie-preview.XXXXXX)"
cat > "$pixie_preview/Gemfile" <<'EOF'
source "https://rubygems.org"
gem "github-pages", group: :jekyll_plugins
gem "webrick"
# Libraries split out of Ruby's standard installation in newer Ruby versions.
gem "csv"
gem "base64"
gem "logger"
EOF
cat > "$pixie_preview/preview.yml" <<'EOF'
google_analytics: false
repository: davorg/pixie
EOF
(
  cd "$pixie_preview" || exit
  bundle install
)
```

Build once:

```bash
(
  cd "$pixie_preview" || exit
  bundle exec jekyll build --source "$pixie_source" \
    --destination "$pixie_preview/site" \
    --config "$pixie_source/_config.yml,$pixie_preview/preview.yml"
)
```

Or preview at <http://127.0.0.1:4000> (Ctrl-C stops the server):

```bash
(
  cd "$pixie_preview" || exit
  bundle exec jekyll serve --source "$pixie_source" \
    --destination "$pixie_preview/site" \
    --config "$pixie_source/_config.yml,$pixie_preview/preview.yml" \
    --host 127.0.0.1
)
```

Run Jekyll from the temporary directory containing the Gemfile: older Jekyll
versions check the working directory before loading Bundler's plugin group.
Using only `BUNDLE_GEMFILE` from the checkout can produce unstyled HTML without
the default-layout plugin. The preview overlay also supplies the repository name
because the working directory is outside the Git checkout. GitHub metadata may
need network access; a missing-authentication warning for public metadata does
not require adding credentials to this repository. Restart the preview after
changing `_config.yml`.

The temporary lockfile records your local dependencies; production dependencies
are managed by GitHub Pages and can differ. If a native gem reports a missing
Ruby shared library, reinstall/build that gem for the active Ruby in an isolated
gem environment. A build without the Pages plugins does not verify
the complete page layout. See also the
[Primer documentation](https://github.com/pages-themes/primer) for theme overrides.

## Checks before submitting a change

From the repository root, check JSON syntax and whitespace:

```bash
python3 -m json.tool _data/posts.json > /dev/null
git diff --check
```

For data changes, also check the field contract above: valid dates, complete
labels, working URLs, and no accidental duplicate articles. JSON syntax checks
alone do not check those properties.

For template, data, style, or configuration changes, build and inspect the
preview. Check that:

- There is one table row per record, with five cells, in oldest-first order.
- Article links work; subjects with URLs are links and subjects without URLs
  are plain text. The existing `AI-assisted coding` subject covers the latter.
- The page has its Primer layout and stylesheet, one main title, the hero image
  with descriptive alt text, and the Home and author/contact links.
- The table and image remain usable at narrow widths if presentation changed.
- Metadata and analytics behave as intended if their configuration changed.

Do not commit generated `_site/`, `.jekyll-cache/`, `.jekyll-metadata`,
`.sass-cache/`, or local dependency files. There is no `.gitignore` to hide them.
Maintainer Markdown files are excluded from the published site in `_config.yml`.

## Publishing and operational context

On 2026-12-07, the repository's GitHub Pages API reported a branch-based build
(`build_type: legacy`) from `main`, path `/`, with custom domain
`pixie.perlhacks.com`. Changes pushed to that publishing source trigger a Pages
build. Check the repository's **Settings → Pages** and build/deployment status
when diagnosing publishing; these service settings are not stored in the repo.

Keep `CNAME` and `_config.yml`'s `url` aligned when deliberately changing the
domain. DNS and GitHub's domain/TLS settings are managed outside this repository.
The API reported HTTPS enforcement disabled on that date, although the configured
canonical URL uses HTTPS. Recheck service settings before relying on this snapshot.

For a missing update, check the Pages build result and publishing source first,
then inspect the rendered table for malformed data or whitespace. For missing
styles or analytics, check the theme layout and its include chain. External
article availability is controlled by the calendar hosts.

No licence file is present. Do not infer reuse rights for the prose or artwork
from the repository being public.
