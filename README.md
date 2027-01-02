# llmmanorg.github.io

Source for <https://llmmanorg.github.io> — the website and blog for
[llmman](https://github.com/llmmanorg/llmman).

Built with [Zola](https://www.getzola.org). No Node, no lockfile: one
static binary.

## Local preview

Install Zola (`brew install zola`, `cargo install zola`, or a
[release binary](https://github.com/getzola/zola/releases)), then:

```sh
zola serve
```

That serves the site on <http://127.0.0.1:1111> and live-reloads on
change. `zola build` writes the site to `public/`.

## Writing a post

Create `content/blog/my-post.md`:

```md
+++
title = "My post"
description = "One or two sentences. Used for the post list, the feed and social previews."
date = 2026-09-01

[taxonomies]
tags = ["release"]
+++

Intro paragraph, shown as the summary on list pages.

<!-- more -->

The rest of the post.
```

Notes:

- `date` must be a bare `YYYY-MM-DD` (no quotes). Posts sort newest
  first.
- A post with a future date is not built unless you pass
  `zola build --drafts`, so it is a usable way to stage something.
- `<!-- more -->` marks the summary cut-off.
- Filename becomes the URL: `content/blog/my-post.md` →
  `/blog/my-post/`. Renaming it breaks existing links.
- Tags generate `/tags/<tag>/` index pages automatically.

## Launch posts

A post can open with commands, a video and a row of facts, and show a
table of contents on wide screens. Every part is optional and set in the
front matter. `content/blog/muse-glimmer-1-5-opencode/index.md` uses all
of it.

```toml
[extra]
toc = true

[extra.hero]
commands = ["llmman pull my-model", "llmman launch opencode"]  # one Copy button each
note = "One line of Markdown under the commands."

[[extra.hero.facts]]
label = "Download"
value = "21.4 GB"
note = "Docker Hub, no login"

[extra.hero.video]
src = "https://…/demo.mp4"
poster = "https://…/demo.png"      # also the social preview image
label = "What the video shows, for screen readers"
caption = "The line under the video."
captions = "captions.vtt"          # WebVTT file next to index.md, optional, off until the reader turns it on
width = 1920
height = 1080
```

`stage = true` under `[extra.hero]` gives the post the wide layout: title and
commands side by side, the video as wide as the page, and the section titles in
a column of their own. It replaces the table of contents.
`content/blog/ngc-models/index.md` uses it.

## Post components

`templates/components.html` holds building blocks for any post. They work
without JavaScript.

| Component | Use |
|-----------|-----|
| `{% <steps> %}` … `{% </steps> %}` | numbered steps, body is a Markdown ordered list |
| `{% <fold title="…"> %}` … `{% </fold> %}` | a box that folds out, body is Markdown |
| `{% <compare> %}` … `{% </compare> %}` | columns side by side, body is `side` blocks |
| `{% <side title="…" own={true}> %}` … `{% </side> %}` | one column of `compare`, body is Markdown |
| `{% <compare even={true}> %}` | the same, with columns of equal width and height |
| `{% <term cmd="…"> %}` … `{% </term> %}` | a command with a Copy button, body is what it printed |
| `{% <models> %}` … `{% </models> %}` | a grid of model cards, body is `model` blocks |
| `{% <model name="…" by="…" size="…" ref="…"> %}` … `{% </model> %}` | one card in `models`, body is one sentence, `ref` gets a Copy button |
| `{{ <flow steps={[["name", "line"]]} inside="…" own={2} /> }}` | boxes joined by arrows, `inside` frames all but the first |
| `{{ <anatomy parts={[["text", "label"]]} /> }}` | a name taken apart, each part labelled |
| `{{ <demo src="demo.html" cover="https://…/x.jpg" alt="…" width={1920} height={1080} caption="…" /> }}` | a page that runs in a sandboxed frame after a click; only the picture without `src` |
| `{% <prompt> %}` … `{% </prompt> %}` | a prompt with a Copy button, body is plain text |
| `{{ <opencode_picker query="…" rows={["…"]} caption="…" /> }}` | OpenCode's model list, first row selected |
| `{{ <shot src="https://…/x.jpg" alt="…" width={1920} height={1080} caption="…" /> }}` | a large picture with a caption |
| `{{ <bench graphs={…} /> }}` | bar charts side by side, plus a table with all numbers |

Component calls inside Markdown need a blank line before and after.
Text stays at reading width. Pictures, the model list and a row of charts
use the full width of the page.

### Benchmark charts

Load a JSON file, then pass a list of graphs to `bench`:

```md
{% set bench = load_data(path="content/blog/my-post/benchmarks.json") %}

{{ <bench graphs={bench.graphs} /> }}
```

A graph is one comparison of two setups:

- `title`, and `note`, the line under the bars
- `levels`, one for each number of sessions, with `sessions`, `result`
  (`"faster"`, `"same"`, `"slower"` or `null`), `diff_pct` and two `rows`
- a row has `name`, `own` (true gets the accent color) and the numbers
  `output_tok_s`, `output_min`, `output_max`, `reply_200_s`, `ttft_p50_s`,
  `ttft_p95_s`, `decode_tok_s` and `wall_s`
- `same_flags`, optional: a second list of levels, shown as one small line
  and in the table. `same_flags_label` changes how the line begins
- `llmman`, optional: the llmman build, shown in the table.
  `same_flags_llmman` is for a `same_flags` list from another build

Row names can be long: they then get a wider column, or a line of their own
on a phone.

All graphs passed together share one scale. To split them over a page and
keep it, pass all of them as `scale={bench.graphs}`. Use `null` for a number that is
not measured: its bar is left out, and a graph without numbers prints "Not
measured yet". For made-up numbers in a draft, put `"example": true` in the
graph: it then carries an "Example data" badge.

## Editing the landing page

The home page (`templates/index.html`) is a single-screen hero: logo,
tagline, subtitle, hero command, install tabs and two buttons. All copy
lives in `[extra]` in `config.toml`:

- `tagline`, `subtitle`, `hero_cmd`
- `repo_url`, `repo_name`, `models_url`
- `[[extra.install]]`: `label` and `cmd` per install tab

The home page must fit with no scrollbars. `body.home` clips overflow
only when the viewport is tall enough (`min-height: 35rem`, `50rem` on
narrow phones); shorter windows scroll.

The hero logo is `static/llmman-mark.png`: the manatee from the
[org logo](https://github.com/llmmanorg), background removed so it sits
on the dark page. The wordmark underneath it was dropped, since it is
dark teal (unreadable on this background) and redundant next to the
site header.

The site is dark only, whatever the reader's system setting. All colors
are variables at the top of `static/style.css`.

The header (`templates/base.html`) is the same on every page: logo and
wordmark, then Docs, Models, Blog and a GitHub icon link.

## Layout

```
config.toml              site config + all landing-page copy
content/_index.md        home page (renders via templates/index.html)
content/docs/            docs index (links to docs/ in llmmanorg/llmman)
content/blog/            blog posts, one markdown file each
templates/base.html      shared shell: head, header, footer, inline JS
templates/index.html     home page: single-screen hero
templates/pill.html      rounded command box with Copy button (included)
templates/docs.html      docs index
templates/blog.html      blog index
templates/post.html      single post, with the optional launch opening
templates/components.html  building blocks for posts
templates/taxonomy_*.html  tag pages
static/style.css         all styling
static/llmman-mark.png   hero logo (manatee, transparent)
static/favicon.png       also the small mark in the header
static/apple-touch-icon.png
static/install.sh        served at /install.sh (curl | sh)
static/install.ps1       served at /install.ps1 (irm | iex)
```

## Deployment

`.github/workflows/deploy.yml` builds with Zola and publishes to GitHub
Pages on every push to `main`. Pages is configured with "GitHub Actions"
as the source, so there is no `gh-pages` branch to manage.
