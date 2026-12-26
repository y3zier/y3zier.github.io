# y3zier's blog

A personal blog for standalone posts and series. Jekyll builds Markdown into static pages. The stylesheet uses system fonts, follows the reader’s colour scheme and has a print layout. No client-side scripts, external fonts or analytics.

## Write a standalone post

Edit the Markdown in `_essays/`. File names are permanent URLs, so keep them stable when changing a title. Use a short lower-case slug such as `something-i-learned.md`. A new essay starts with this front matter.

```markdown
---
title: "Something I learned"
written: "2026-12-24"
summary: "One sentence about the part that surprised me."
---

Start the essay here.

## A section

The rest is Markdown.
```

Use the publication date for `written`. The homepage and RSS feed show new posts first. Posts published on the same day in a series appear in reading order on the homepage. Standalone posts only need the three fields above.

## Start a series

Create a short Markdown file in `_series/`, for example `_series/side-projects.md`. Its filename sets the URL and the identifier you’ll put in each article.

```markdown
---
title: "Side projects"
summary: "What I learned from the small tools I built for myself."
---
```

If you want a longer introduction, write it below the closing dashes. The summary appears in the series directory and at the top of the series page.

Create each article in `_essays/` as usual. Add these two fields to its front matter, between the lines of dashes.

```yaml
series: side-projects
part: 1
```

Use the exact filename without `.md` for `series`. Use a unique number within each series for `part`. You can start at 0 or 1. Once you add the first article, Jekyll lists the series at `/series/`. Its reading order and previous and next links follow the part numbers, independent of publication dates.

To continue the existing [Building secagents](_series/secagents.md) series, use `series: secagents` and `part: 5`. To turn an older post into part of a series, just add the two fields. Its URL stays the same.

## Links and footnotes

To link to another essay, use `[Real findings]({{ '/real-findings/' | relative_url }})`. For footnotes, use `[^1]` in the paragraph and `[^1]: [Source title](https://example.org)` on its own line at the end.

## Local preview

With Ruby 3.3 and Bundler installed, run the following in the project directory.

```sh
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve --host 127.0.0.1
```

Open [the local site](http://127.0.0.1:4000/). Restart the server after changing `_config.yml`. To produce a static directory for another host, run `bundle exec jekyll build` and deploy the contents of `_site/`.

## Hosting

[GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) builds from the root of `main`. Keep the working drafts outside this public repository. Commit the Markdown and push to publish new writing.

The blog name, author, GitHub handle and canonical URL live in `_config.yml`. Each series has its own title and description in `_series/`. For a [custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site), configure it in Pages and set `url` to the new origin so the feed and canonical links follow it.
