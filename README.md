Personal website: experience, projects, case studies and a blog, in English and Spanish.

**Live:** https://anibalalpizar.github.io · **Spanish:** https://anibalalpizar.github.io/es/

Built with [Astro](https://astro.build) and MDX.

## Run it locally

```sh
npm install
npm run dev      # http://localhost:4321
npm run build    # type-checks, builds to dist/ and makes the CV PDFs (needs Chrome)
npm run check:links  # checks that no internal link in dist/ is broken
```

## What stops a build

Mistakes that would publish a broken page fail `npm run build` instead, with a message that says where:

- **Types** (`astro check`), including the interface text: the Spanish strings in `src/i18n/ui.ts` must have exactly the keys of the English ones.
- **Front matter** (`src/content.config.ts`): dates as `YYYY-MM-DD`, a case study's `path` like `/2024/some-slug`, `facts` keys from a fixed list, at least one tag, and descriptions up to 160 characters (longer ones get cut off in search results).
- **References**: a `<Figure>` whose image isn't in `src/assets`, or a case study whose `exp` isn't an `experience` id in `site.ts`.
- **Links** (`npm run check:links`, run before every deploy): every internal link, file (CV, RSS, images), ⌘K target and absolute link to this site must exist in `dist/`. That includes each page's link to its other language, so a post or case study written in one language only is caught here. Links to other sites aren't checked; they can go down for reasons outside this repo.

What no check catches: wording, a translation that says something different, and how something looks. Look at it in `npm run preview`.

## Where things live

| What | File |
| --- | --- |
| Experience, projects, stack, links | `src/data/site.ts` |
| Email, GitHub, LinkedIn, location | `src/data/cv.json` |
| Interface text in both languages (nav, buttons, labels) | `src/i18n/ui.ts` |
| Case studies | `src/content/cases/<en\|es>/<slug>.mdx` |
| Case study images | `src/assets/cases/<year>/<slug>/` |
| Blog posts | `src/content/posts/<en\|es>/<slug>.mdx` |
| Blog post images | `src/assets/posts/<slug>/` |
| Activity numbers (GitHub, npm) | `src/utils/activity.ts` |
| CV: what only the CV shows (name, phone, profile, education, job bullets) | `src/data/resume.ts` |
| CV layout | `src/components/pages/CvPage.astro` |
| Article template (hero, data strip, contents, share, Previous / Next) | `src/components/internal/Article.astro` |
| MDX components (`Section`, `Figure`, code blocks, links…) | `src/components/mdx/` |
| ⌘K menu | `src/components/CommandMenu.astro` |
| ⌘K text search index | `src/utils/search.ts` → `/search/<lang>.json` |
| Terminal | `src/components/Terminal.astro`, data in `src/utils/terminal.ts` → `/terminal/<lang>.json` |
| RSS feeds | `src/utils/rss.ts` → `/rss.xml`, `/es/rss.xml` |
| Search engine data (JSON-LD) | `src/utils/structuredData.ts` |
| Theme, language switch, smooth scroll | `src/scripts/` |
| Link preview images | `src/utils/ogImage.ts` |
| Build and deploy | `.github/workflows/deploy.yml` |

Values that change with the language are written as `{ en: "…", es: "…" }`; plain strings are shared by both.

## Two languages

English pages live at `/…` and Spanish ones at `/es/…`, with the same path after that. How a visitor ends up in one or the other:

- **First visit.** A browser set to Spanish is sent from an English page to the same page in Spanish, before anything is drawn (inline script in `src/layouts/Layout.astro`).
- **A choice sticks.** Switching language with the EN / ES buttons, the ⌘K menu or the terminal saves it (`localStorage`), and from then on there are no automatic redirects. The new page opens at the same scroll position (`src/scripts/lang.ts`).
- **Missing pages.** GitHub Pages answers every missing address with the English 404, `/es/` ones included; that page hands the address to the Spanish 404 (`?path=`) when it belongs there.

Interface text is in `src/i18n/ui.ts`. The Spanish object is typed against the English one, so a missing or extra key fails the build. Every page also tells search engines about its other version (`hreflang`), and the sitemap pairs them.

## Adding a job or a project

Both are entries in `src/data/site.ts`; every place that shows them reads from there.

**A job** goes at the top of `experience` (newest first). `endDate: null` marks the current job: it's the one under the hero ("Currently"), in `whoami` and in the structured data. Add `casePath` when there is a case study for it: the row then links to it, and the order of `experience` is also the order of the case studies (Previous / Next, "Case study 01 / 04"). Jobs and stack are on the CV in the next build; the CV's bullets for a job are in `src/data/resume.ts`, under the same `id`.

**A project** goes in `projects`. The fields that aren't obvious:

| Field | What it does |
| --- | --- |
| `kind` | The label on the card ("Package", "Web app"…), from `kinds`. |
| `category` | Its filter on `/projects`: `npm`, `web`, `api` or `tools`. |
| `featured` | `1`–`4`: one of the four cards on the home page, in that position, and in the ⌘K menu. Without it, the project is only on `/projects`. |
| `homeStack` | A shorter stack line for the home card, when the full `stack` is too long. |
| `npm` | The package name: its downloads are fetched at build time and shown on the card and in the Activity section. |

`/projects`, its search, the ⌘K text search and the terminal (`projects`, `open <id>`) pick up a new project on their own.

## The projects page

`/projects` lists every project in `site.ts`, not only the four on the home page (`src/components/pages/ProjectsPage.astro`).

- **Filters.** Tabs by `category` (npm, web, API, tools). Their counts follow the search, so they show where the results are.
- **Search.** Looks in the name, description, stack, kind and category, as you type. Accents and dots between letters don't matter: "contrasenas" finds "contraseñas", "nextjs" finds "Next.js". `/` jumps to the box, Esc clears it.
- **Shareable.** The search and the tab are kept in the address (`/projects/?q=astro&cat=web`), so a filtered view can be sent as a link. Each project row has its own anchor, `#p-<id>`, which the ⌘K text results use to open the page at that project.

## The 404 page

GitHub Pages serves `404.html` for any address that doesn't exist (`src/components/pages/NotFoundPage.astro`). Besides the way home and to `/projects`, it:

- **Shows the address that failed**, so the visitor can spot a typo.
- **Starts a search with it.** "Search the site" opens the ⌘K menu with the words of the address' last part already typed: `/blog/env-protector/` searches "env protector", which finds the post wherever it really is.
- **Answers in the visitor's language.** GitHub only knows the English 404; it hands the address to `/es/404/?path=…` for `/es/` addresses and for visitors who read Spanish.
- Is kept out of search results (`noindex`) and out of the sitemap.

## The Activity section

The home page's section 03, built from live numbers in `src/utils/activity.ts`, fetched once per build:

| What | Where it comes from |
| --- | --- |
| Contribution calendar, total and streaks | The HTML fragment GitHub's profile page loads (`github.com/users/<user>/contributions`). GitHub has no public API for it, so the code checks the shape of every day and throws rather than guessing if it changes. Streaks count days in Costa Rica time. |
| Latest push | GitHub's public events API; left out if there was none in the last 90 days. `GITHUB_TOKEN`, when set, lifts the API's rate limit. |
| npm downloads (all-time, per package, weekly chart) | The npm downloads API, a year per request for every package at once, from the first package's publish date. The same numbers are on the project cards. |

Failed requests (busy servers, timeouts) are retried twice. A source that still fails is left out and the section shows the rest, with a warning in the build log. Set `ACTIVITY_REQUIRED=true` to make a failure stop the build instead; the nightly rebuild does, so the site keeps the previous numbers rather than losing a part.

The numbers are as old as the last build: a day at most, thanks to the nightly rebuild (see Deploy).

## Writing a case study

Each case is two MDX files with the same name, one in `en/` and one in `es/`. The page URL comes from `path` in the frontmatter, and the Experience row it belongs to from `exp` (an id in `site.ts`). The frontmatter is validated in `src/content.config.ts`, so a typo stops the build instead of publishing a broken page.

```mdx
---
exp: tech-solutions
path: /2024/internship-at-tech-solutions
date: "2024-08-19"
titleHref: https://www.techkeppercr.com/
title:
  before: "Development of a Custom Web Application for a Restaurant for "
  link: "techkeppercr"
  after: ""
lead: "One paragraph that introduces the project."
facts:
  - key: client
    value: "techkeppercr"
---

<Section title="Frontend Development">

Plain Markdown paragraphs go here.

</Section>

<Figure src="cases/2024/internship-at-tech-solutions/nextjs.jpg" caption="How the pieces of Next.js fit together" />
```

These components are available in every MDX file without importing them:

| Component | Use |
| --- | --- |
| `<Section title="…">` | A numbered section (01, 02…). Numbers are added automatically. |
| `<Figure src="…" caption="…" />` | An image on the grid plate, numbered "Fig. 01". `src` is a path inside `src/assets`. Optional: `tone="light"` / `"dark"` for monochrome diagrams that should invert with the theme, `mode="bleed"` for full-width photos, `source="https://…"` for credits. |
| `<Detail letter="A" title="…" figure={{ … }}>` | The boxed "Detail A" callout, with an optional figure. |
| `<Terms>` + `<Term name="…">…</Term>` | A "term: description" list. |
| `<Video youtubeId="…" caption="…" />` | A YouTube video that only loads when clicked. |
| `<Quote cite="…">…</Quote>` | A quote with an author. A plain Markdown quote (`> …`) looks the same, without the author. |

Images are resized and converted to WebP at build time, and their width and height are read from the file.

## Writing a blog post

A post is also two MDX files with the same name, one in `en/` and one in `es/`. The file name is the URL: `src/content/posts/en/my-post.mdx` becomes `/blog/my-post/`, and the Spanish one `/es/blog/my-post/`.

```mdx
---
title: "Redesigning my personal site"
description: "One or two sentences, up to 160 characters. Shown under the title, in search results and in the RSS feed."
date: "2026-10-24"
tags: ["Astro", "MDX"]
---

<Section title="Why redesign it">

Plain Markdown paragraphs go here.

</Section>
```

The reading time is calculated from the text. Posts are listed newest first, and the list, the ⌘K menu, the RSS feeds and the link preview image update on their own. The ⌘K menu also searches inside the text of every post, case study and project: `src/utils/search.ts` turns them into plain text at build time (`/search/en.json`, `/search/es.json`), and the menu fetches it the first time it opens.

Inside a `<Section>`, besides paragraphs and the components above, posts can use plain Markdown:

| Markdown | Result |
| --- | --- |
| `` `code` `` | Inline code. |
| ```` ```ts title="env.ts" ```` | A code block with the file name and a Copy button. Without `title`, the bar shows the language. |
| `### Title` | A subheading inside the section. |
| `- item` / `1. item` | A list with "+" marks / a numbered list ("01."). |
| `> text` | A quote. |

### What every post and case study gets

Nothing to write for these; `src/components/internal/Article.astro` and the MDX components add them:

- **Contents.** With three or more `<Section>`s, a numbered list of them goes under the data strip. The ⌘K menu lists them too, under "On this page".
- **Section links.** Each section heading links to itself (`#the-problem-with-process-env`); a `#` shows on hover. The anchor is made from the title (`src/utils/sections.ts`), so renaming a section changes its link.
- **Reading progress.** A 2px line across the top that fills as the page scrolls. Pure CSS (a scroll-driven animation); browsers without it simply don't show it.
- **Share.** A button at the end: the phone's share sheet where there is one, otherwise it copies the link.
- **Images.** On larger screens a figure opens over the page (Esc or a click closes it), with a link to the original file. Phones open the original in a new tab, where it can be pinched.
- **Links.** Links to other sites in the text open in a new tab (`src/components/mdx/Link.astro`).
- **Dates.** "1 week ago" next to the date is refreshed in the browser, so it doesn't go stale between builds.
- **Printing.** Black on white, without the header, menus or buttons; links to other sites are printed with their address.

## Type and code

**One typeface.** Everything, from headings to the CV and the link preview images, is set in Geist Mono. The site serves the font itself (`@fontsource-variable/geist-mono`) instead of loading it from Google Fonts, so text doesn't wait for a connection to another server. Only the Latin file is preloaded; other character sets are fetched if a page needs them. The link preview images use the static `@fontsource/geist-mono` files, since Satori can't read WOFF2.

**Monochrome code.** Code blocks are highlighted by Shiki with its `css-variables` theme. `src/components/mdx/CodeBlock.astro` sets only the text and comment colours; the token variables are left unset, so every token falls back to the text colour and comments are muted. Code follows the light and dark themes with no colours of its own. The file name in the bar comes from `title="…"` after the language, read by a small transformer in `astro.config.mjs`. To give tokens colours, set the other `--astro-code-token-*` variables in `CodeBlock.astro`.

## Theme and page transitions

**Theme.** Dark is the default for everyone; the site doesn't follow the system setting. Light is only used after someone picks it (the header button, the ⌘K menu or `theme light` in the terminal), and the choice is saved. An inline script in `<head>` applies it before the page is drawn, so a light-theme visitor never sees a dark flash. The new theme spreads in a circle from the header button (`src/scripts/theme.ts`), and the phone's address bar colour follows it.

**Page transitions.** Moving between pages uses the browser's cross-document view transitions; there is no client-side router. Elements that exist on both pages are animated from one to the other: an Experience row grows into its case study's title, a post's row into the post, Previous / Next into the article they open, and "Projects" on the home page into the `/projects` heading. The names that pair them are in `src/utils/transitions.ts`, and a script in `Layout.astro` hands them out only to elements on screen that go with the page on the other side; otherwise a row far down the page would fly across the screen.

Both turn into an instant switch for people whose system asks for less motion, and for browsers without view transitions. Switching language skips the transition, since the page reopens at the same scroll position.

## Search engines and link previews

Everything here is generated from the content; nothing to fill in per page.

- **Link previews.** Each post and case study gets its own 1200×630 image (`/og/<lang>/….png`), drawn at build time with Satori from the title (`src/utils/ogImage.ts`). Pages set the Open Graph and Twitter tags that point to it.
- **Structured data.** A JSON-LD block tells search engines who the site is about (Person, with GitHub and LinkedIn), and what each page is: a profile on the home page, a `BlogPosting` or `Article` with its date, and a breadcrumb trail (Aníbal Alpízar › Blog › post) that results can show instead of the URL (`src/utils/structuredData.ts`).
- **Sitemap.** `/sitemap-index.xml`, without the 404, `/about` and CV pages. Posts and case studies carry their publication date as `lastmod`, read from the front matter in `astro.config.mjs` (collections aren't available while the config loads).
- **Not for indexing.** `robots.txt` keeps out `/search/` and `/terminal/`, the JSON files the ⌘K menu and the terminal fetch.
- **Home screen.** `site.webmanifest` gives the name and the icons (`icon-192.png`, `icon-512.png`) for Android; iOS uses `apple-touch-icon.png`.

## RSS

There is one feed per language: `/rss.xml` and `/es/rss.xml` (`src/utils/rss.ts`, built with `@astrojs/rss`). Pages announce them in `<head>`, so feed readers find them from the site's address, and the footer, the ⌘K menu and the terminal (`open rss`) link to them.

Each item carries the post's full text, not only its description, so it can be read inside the feed reader. The posts are rendered to HTML with Astro's container API, the same components as on the page, and then cleaned for feed readers: no scripts, buttons, frame marks, classes or styles, figures numbered, and every link and image made absolute. The channel also has the site's logo and its own address (`atom:link`), which validators expect.

Browsers show a feed as raw XML; it's meant for feed readers (Inoreader, Feedly, NetNewsWire…), not for reading in a tab. Styling it with XSLT was tried and dropped: browsers are removing XSLT support.

## Keyboard shortcuts

| Keys | Where | What it does |
| --- | --- | --- |
| ⌘K / Ctrl+K | Everywhere | Opens or closes the menu: pages, sections, links, theme, language, and a search inside the text of every post, case study and project. ↑ ↓ move, Enter opens, Esc clears the search and then closes. |
| `` ` `` or `~` | Everywhere | Opens the terminal (also from the ⌘K menu). Type `help` for its commands. |
| ← / → | Posts and case studies | Previous / next article, like the links at the bottom. Ignored while typing, inside a code block, or with a menu or image open. |
| `/` | `/projects` | Jumps to the search box. Esc clears it. |
| ← → Home End | Activity chart (home) | Moves through the weeks once the chart has focus. |
| Tab | Any page | The first Tab shows "Skip to content", which jumps past the header. |

## The ⌘K menu

`src/components/CommandMenu.astro`. Its list is made at build time from the site's data: home sections, case studies, featured projects, posts, links (GitHub, LinkedIn, email, CV, RSS) and preferences (theme, language, terminal). On a post or case study its sections come first, under "On this page".

Typing filters that list by label, and from two letters on it also searches inside the text of every post, case study and project ("Found in the text"):

- Every word must appear; a page with the whole phrase ranks first, then the one where the first word appears most. Up to six results.
- Accents don't matter ("articulo" finds "artículo"), and a dot between letters is optional ("nextjs" finds "Next.js").
- A result shows the words around the match and opens the page scrolled to that text, highlighted (a link to a piece of text, `#:~:text=`).
- The text comes from `/search/<lang>.json` (about 12 KB compressed). It's fetched when the pointer reaches the ⌘K button, or the first time the menu opens, so pages don't carry it for visitors who never search. Without it, the menu still filters its own list.

To add an entry, add an object to `items` at the top of the file: `group` and `label` are what it shows, `action` what it does (`go` to a page, `jump` to a section, `open` a new tab, `mail`, `theme`, `language`, `terminal`) and `keywords` extra words it answers to.

## The terminal

A small shell over the site's own data. `help` lists the main commands; a few more work without being listed.

| Command | What it does |
| --- | --- |
| `whoami`, `ls`, `experience`, `stack`, `contact` | Print that part of the site. `cat <name>` does the same. |
| `projects [word]`, `blog [word]` | List projects or posts, filtered by a word. |
| `open <name>` | Opens a project, case study, post or link (`github`, `cv.pdf`, `rss.xml`…). |
| `cd <section>` | Goes to a home section, `blog`, `projects` or `~`. |
| `cv`, `theme [light\|dark]`, `lang [en\|es]`, `clear`, `exit` | Download the CV, switch theme or language, clear, close. |
| `pwd`, `date`, `echo`, `history`, `sudo` | Not in `help`, for people who try them. |

Tab completes commands and the word after `open`, `cd`, `cat`, `theme` and `lang`; ↑ ↓ walk the history (kept for the session); Ctrl+L clears. A mistyped command gets a suggestion ("Did you mean help?") when it is one or two letters away from a real one.

To add a command, add a function to `commands` in `src/components/Terminal.astro`. To list it in `help`, add its description to `terminal.commands` in both languages of `src/i18n/ui.ts`. Completion and typo suggestions pick it up on their own.

## The CV

The CV isn't edited by hand. `npm run build` lays it out from the site's data (jobs, dates, stack and links from `site.ts`, the rest from `resume.ts`) and prints it with Chrome to `/Aníbal_CV.pdf` and `/es/Aníbal_CV.pdf` (`scripts/build-cv.mjs`). A new job or skill on the site is on the CV in the next build. Chrome is found in the usual places; set `CHROME_PATH` if it's somewhere else. `npm run dev` doesn't make the PDFs.

## Deploy

Every push to `master` builds the site and publishes it to GitHub Pages (`.github/workflows/deploy.yml`). Before publishing, `npm run check:links` checks every internal link in the build; a broken one stops the deploy and the site online stays as it was. The sitemap, the RSS feeds (`/rss.xml` and `/es/rss.xml`), the link preview images and the `/about` redirect are generated during the build.

The home page's Activity section (GitHub contributions and latest push, npm downloads) and the download counts on the project cards are fetched during the build too, so the site also rebuilds once a day, scheduled for 02:23 Costa Rica time (GitHub often starts scheduled runs a few hours late). If GitHub or npm can't be reached:

- On a push or a local build, that part is left out and the rest of the site is published.
- On the nightly rebuild, the run stops and the site online keeps the previous day's numbers.

GitHub turns off scheduled workflows in repositories with no activity for 60 days. The workflow's `keepalive` job enables itself again after each nightly run, which restarts that count, so the rebuild keeps running without filler commits. It can also be started by hand from the Actions tab ("Run workflow").

## Things to know before changing the code

Lessons from bugs that already happened once:

- **Check the production build, not only `npm run dev`.** The dev server doesn't minify CSS or make the CV PDFs. For anything visual, run `npm run build && npm run preview` before pushing.
- **CSS animations: write the longhands.** The minifier folds `animation` and `animation-timeline` into one shorthand that browsers reject, and the reading progress bar stopped moving on the live site. `Article.astro` writes `animation-name`, `animation-timing-function`… one by one for that reason.
- **No Markdown plugins in `astro.config.mjs`.** Astro 7 renders Markdown with Sätteri; `markdown.rehypePlugins` and `remarkPlugins` need the old `@astrojs/markdown-remark` package. To change how a Markdown element renders, map it to a component in `src/components/mdx/index.ts`, as `pre` (code blocks) and `a` (links) are.
- **Accent ranges as escapes.** Code that strips accents uses `/[\u0300-\u036f]/`. Typed as the characters themselves the range is invisible and some editors mangle it; keep the `\u` escapes.
- **Trailing slashes.** `trailingSlash: 'always'`: internal links end in `/` (`/blog/`, not `/blog`). The dev server rejects the other form, so a missing slash shows up before it ships.
- **`compressHTML` stays on.** Astro 7's default removes whitespace between inline elements and glues words together ("Aníbal" + a link); the setting keeps the older, safe compression.
- **Links to a piece of text** (`#:~:text=`, used by the ⌘K text results) only match whole words, and a `-` in them must be written `%2D`.

## Commits

One change per commit, so the history reads as a list of what changed and any one change can be reverted alone. The subject is an emoji and a short sentence in English, in the imperative, that says what the change does for the site rather than which files it touches:

```
🐛 Make the reading progress bar move on the live site
```

When the reason isn't obvious from the subject, as with most bug fixes, a body after a blank line explains what was wrong and why the fix works.

The emojis in use:

| Emoji | For |
| --- | --- |
| ✨ | A new feature |
| 🐛 | A bug fix |
| 🎨 | Style, layout or code tidying with no change in behaviour |
| 📝 | Documentation |
| 🌐 | Translations |
| 📄 | The CV |
| 👷 | The build and deploy workflow |
| ⬆️ | Dependency updates |
| ♿ | Accessibility |

Smaller topics have their own, like 🔍 for search, 📡 for the RSS feed or ⌨️ for keyboard shortcuts; reuse the one already in the history for that topic.

## License

[MIT](LICENSE)
