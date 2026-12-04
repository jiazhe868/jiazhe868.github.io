# jiazhe868.github.io

Source of [jiazhe868.github.io](https://jiazhe868.github.io), the personal website of Zhe Jia.

The site is static. `build.py` renders Markdown pages and YAML data into HTML with Jinja2
templates. GitHub Actions runs the build on every push to `main` and publishes the result to the
`gh-pages` branch, which GitHub Pages serves.

## Layout

```text
.
├── site.yml                 # name, links, navigation, redirects for old URLs
├── content/
│   ├── pages/               # one Markdown file per page (front matter + body)
│   │   ├── index.md         # home page: hero, LLM stages, projects, repository list, about text
│   │   ├── llm.md           # language-model write-up, one section per stage
│   │   ├── sensoformer.md   # Sensoformer project page
│   │   ├── submit.md        # SubMIT project page
│   │   ├── earthquakes.md   # earthquake gallery (cards come from data/studies.yml)
│   │   ├── publications.md  # publication list (entries come from data/publications.yml)
│   │   ├── teaching.md
│   │   └── cv.md
│   └── data/
│       ├── news.yml         # news items, newest first
│       ├── publications.yml # all papers
│       ├── studies.yml      # earthquake gallery entries with plain-language summaries
│       └── trace.yml        # the seismogram drawn on the home page
├── templates/               # Jinja2 templates and macros
├── static/                  # CSS, JavaScript, favicon, social preview image
├── assets/
│   ├── img/                 # figures (WebP) and photos
│   └── pdf/                 # papers and CV
├── tools/
│   ├── prepare_images.py    # converts figures to web-sized WebP
│   └── make_trace.py        # rebuilds the home-page seismogram from real data
└── build.py                 # the site builder
```

## Common updates

**Add a news item.** Add an entry at the top of `content/data/news.yml`:

```yaml
- date: 2026-12-01
  text: Our paper on ... is published in *Journal*. [Paper](https://doi.org/...)
```

**Add a paper.** Add an entry to `content/data/publications.yml`. Put the PDF in `assets/pdf/`
and set `pdf:` to its path. `story:` can point to a gallery entry, for example
`/earthquakes/#turkey2023`.

**Add an earthquake study to the gallery.** Add an entry to `content/data/studies.yml`. Entries
with `feature: true` get a large row with figures. The others appear as compact cards. Convert
figures first:

```bash
python tools/prepare_images.py figure.png assets/img/quakes/name-fig1.webp
```

**Update a language-model stage.** The home page reads its four stage rows from `llm.stages` in
`content/pages/index.md`. Each stage has a label, a title, a text, a list of facts, and links.
The full write-up is in `content/pages/llm.md`.

**Add a repository to the home page.** Add an entry to `code.repos` in `content/pages/index.md`
with `name`, `url`, `area`, and `text`.

**Update the CV.** Replace `assets/pdf/CV_Zhe.pdf`.

**Edit a page.** Pages are Markdown with optional macros from `templates/macros.html`, for example
`{{ m.fig('/assets/img/llm/pretrain-scaling.webp', 'Caption', wide=True) }}`.

Edits made directly on GitHub are fine. The site rebuilds after each push.

## Design

The stylesheet `static/css/site.css` uses six colors and no others:

| Token | Hex | Use |
| --- | --- | --- |
| `--bg` | `#F7F5F0` | page background |
| `--surface` | `#EFECE6` | cards and table heads |
| `--ink` | `#22201E` | text and primary buttons |
| `--muted` | `#6E6A63` | secondary text |
| `--line` | `#D8D3C8` | 1px borders and dividers |
| `--ink-hover` | `#3D3A36` | hover state of the primary button |

Hierarchy comes from type, whitespace, and 1px borders. The site has no shadows, no gradients,
and no accent color. All text is sans-serif. Headings and body text use Inter, and labels and
numbers use JetBrains Mono. Scientific figures keep the colors of their source plots.

## Writing style

- Write short sentences in subject-verb-object order.
- Start sentences and clauses with the subject. Avoid an opening `-ing` word.
- State what a thing does. Avoid "not X, but Y" contrasts inside one sentence.
- Use plain, concrete words and measured numbers.

## Build locally

```bash
pip install -r requirements.txt
python build.py --serve      # http://localhost:8000
```
