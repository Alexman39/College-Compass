# Code Mastery on College Compass — design

_Date: 2026-11-12 · Branch: `code-mastery` · Status: approved in conversation, awaiting spec review_

## 1. Goal

Add a self-study area, **Code Mastery**, where a visitor picks a technology and
works through its chapters. The content comes from the owner's existing Code
Mastery project (a static site, also published at
<https://alexman39.github.io/java-mastery/>), restyled to College Compass's
"Aero Campus" look and built on the site's own content model.

**Audience:** the owner and classmates, same as the rest of the site.
**Lesson language:** English (programming material). Interface chrome follows
the site's existing Greek/English mix.

### Release scope (this spec)

- **Java goes live**: all 36 chapters, imported **faithfully**: same text,
  code, challenges, hints and check questions; nothing expanded.
- **JavaScript, React, Python, FastAPI, PostgreSQL** appear as **coming soon**,
  each showing its planned chapter outline.
- The 5 Java labs, the Java knowledge-check quiz and the "run a complete
  example" links come across.

### Out of scope (later PRs)

- Rewriting Java to the CN6003 standard (section by section, one PR each).
- Writing the other five tracks (JavaScript first; React depends on it).
- New labs, code execution in the browser, grading, accounts, cross-device sync.

### Why faithful import first

Measured quality of the source (judgement against the CN6003 standard):

| Track | Chapters | Quality | Readiness | Note |
| --- | --- | --- | --- | --- |
| Java | 36 | ~55% | ~45% | Original text, ~126 words/chapter, 5 labs, tested examples |
| JavaScript | 18 | ~25% | ~20% | One paragraph + one snippet per chapter |
| React | 16 | ~25% | ~18% | Same shape; JSX not runnable |
| Python | 36 | ~15% | ~20% | 29% repeated template text; 36 project briefs |
| FastAPI | 12 | ~15% | ~18% | Template text |
| PostgreSQL | 12 | ~12% | ~12% | Template text |

Only Java is publishable as-is. Keeping this PR structural means it can be
reviewed properly; content work then proceeds in focused PRs.

## 2. Source material

The owner's archive is at `materials/code-mastery` (a zip; `materials/` is
git-ignored and never published). Extracted to
`materials/code-mastery-src/code-mastery/`. Relevant files:

- `assets/app.js`: base Java `lessons` array, overview page, `exampleFor()`
  (maps chapter titles to runnable example files), chapter renderer.
- `assets/lessons-extra.js`, `assets/lessons-expanded.js`: the remaining
  Java chapters (`window.EXTRA_LESSONS`, `window.EXPANDED_LESSONS`).
- `assets/labs.js` (loop trace, BFS/DFS, knowledge-check quiz),
  `assets/advanced-labs.js` (references/memory, Dijkstra/A*),
  `assets/recursion-lab.js` (factorial call stack).
- `assets/{javascript,react,python,fastapi,postgresql}-course.js`:
  `window.COURSE_DATA` arrays; used only for coming-soon outlines.

Java chapter shape: `{ title, group, subtitle, sections: [heading, html, code?][],
exercise: [challenge, hint], check }`.

The Java support code (`examples/`, `java-capstone/`, `practice/`) already
lives in the public repo <https://github.com/Alexman39/java-mastery> and is
**linked, not copied**.

## 3. Content model

### 3.1 `tracks` collection: `src/content/tracks/<id>.yaml`

One file per technology (six files). File name = track id.

| Field | Type | Notes |
| --- | --- | --- |
| `title` | string | "Java" |
| `tagline` | string | One line for cards, e.g. "JVM, memory, OOP and algorithms" |
| `description` | string ≤160 | For SEO / search results |
| `status` | `live` \| `coming-soon` | |
| `order` | int | Position on `/learn/` |
| `accent` | hex colour | Reuses the existing `hexColor` type |
| `icon` | string | Uses the existing course icon set (new glyphs only if needed) |
| `repo` | URL, optional | "Practice code" link |
| `groups` | `{ id: slug, title: string }[]` | Section groups, in order |
| `outline` | string[], optional | Coming-soon tracks only: planned chapter titles |
| `quiz` | optional | Knowledge check: `{ q, options[], correct (0-based), why }[]`, as in the source (§7) |

### 3.2 `chapters` collection: `src/content/chapters/<track>/<NN>-<slug>.md`

Front-matter:

| Field | Type | Notes |
| --- | --- | --- |
| `track` | reference(`tracks`) | |
| `order` | int ≥1 | Chapter number; also the `NN` in the file name |
| `group` | slug | Must be one of the track's `groups[].id` |
| `title` | string | |
| `subtitle` | string | |
| `challenge` | string (Markdown) | "Your turn" text |
| `hint` | string (Markdown) | Revealed by "Show hint" |
| `check` | string (Markdown) | "Check your understanding" question |
| `example` | string, optional | Runnable example file name, e.g. `Loops`; renders the "Run a complete Java example" box linking to `repo` |
| `description` | string ≤160, optional | Defaults to the subtitle |

Body: the chapter's sections in order, each `## <heading>` followed by prose
and fenced code (`java`, or `bash` for shell commands). Labs are placed with
the existing `<div data-demo="…" data-pagefind-ignore>fallback</div>` mechanism.

URL slug = file name without the `NN-` prefix (`01-how-java-runs.md` →
`/learn/java/how-java-runs/`).

### 3.3 Cross-file checks (in `src/lib/content.ts`, build fails on error)

- chapter `track` exists; chapter `group` is in that track's `groups`;
- no two chapters in a track share `order` or slug; file `NN` equals `order`;
- `live` track has ≥1 chapter and no `outline`; `coming-soon` track has no
  chapters and a non-empty `outline`;
- `example` set ⇒ track has `repo`.

### 3.4 Java section groups

The source numbers its groups inconsistently ("04 · DATA STRUCTURES" and
"05 · DATA STRUCTURES"; no 06). Group labels are metadata, not lesson text, so
the import normalises them to one ordered list:

1. Foundations (ch. 1–8)
2. Memory (9–11)
3. Object-oriented Java (12–17)
4. Practical Java (18–19, 22–24)
5. Data structures (20–21, 25–27)
6. Algorithms (28–33)
7. Advanced Java (34–35)
8. Final capstone (36)

Chapter order stays exactly as in the source. Because groups 4 and 5
interleave, the track page lists chapters **in chapter order** and prints a
group heading whenever the group changes (so "Practical Java" and "Data
structures" each appear twice). Regrouping or reordering is a rewrite decision.

Known source overlap, left for the rewrite: ch. 17 "Exceptions and Files" vs
ch. 18–19.

## 4. Import

`scripts/import-code-mastery.mjs`, a **one-off** script, committed for the
record:

1. Takes the extracted archive path as an argument.
2. Runs the source data files in a Node `vm` sandbox with a stub DOM (proven
   during the audit) to obtain the 36 Java chapters, the quiz questions and
   the `exampleFor` title→file map; and the five `COURSE_DATA` title lists.
3. Converts HTML to Markdown: `<strong>`→`**`, `<em>`→`_`, `<code>`→backticks,
   `<p>` → paragraphs, lists → Markdown lists. Anything it cannot convert
   (e.g. the ch. 1 pipeline diagram `div`s) is reported, and is converted by
   hand into Markdown (an ordered list or a small SVG under
   `src/content/chapters/java/images/`).
4. Writes the 36 chapter files and the six track files.

A verification script (run once, output pasted in the PR) compares source and
output per chapter: same section count and headings, same code blocks
(byte-equal after whitespace normalisation), same challenge/hint/check text
(after tag stripping), same word count ±2%. After import, **the Markdown files
are the source of truth**; the script is not run again.

## 5. Pages

All pages use `Base.astro`, existing tokens and components; Greek chrome,
English lesson text.

### 5.1 `/learn/`: Code Mastery home (`src/pages/learn/index.astro`)

- Intro: what this is; how a chapter works (read → trace → build → check →
  mark complete); progress is stored only in this browser.
- Six glass cards, ordered by `order`, styled like homepage course tiles:
  title, tagline, chapter count, accent, icon. Live cards show progress
  ("4 / 36"); coming-soon cards are dimmed with a "Coming soon" badge and
  their planned chapter count. All cards link to the track page.

### 5.2 `/learn/<track>/`: track page (`src/pages/learn/[track]/index.astro`)

Modelled on the course page.

- **Live:** title, description, progress bar; chapter list in order with
  group headings (§3.4), each row showing number, title, subtitle and a ✓ when
  complete; "Practice code" panel linking to `repo` (examples, capstone,
  practice suite); knowledge-check quiz (Java).
- **Coming soon:** same header; outline titles as plain (non-link) items; a
  note that the track is being written.

### 5.3 `/learn/<track>/<chapter>/`: chapter (`src/pages/learn/[track]/[chapter].astro`)

Modelled on the week page's calm layout (solid panel, comfortable measure,
width toggle, accent line).

- Breadcrumbs: Code Mastery › Java › Chapter NN.
- Eyebrow "Chapter NN · <group>", title, subtitle.
- Body (sections, highlighted code, labs).
- "Run a complete Java example" box when `example` is set: links to the
  `.java` file and expected-output file in the repo, plus compile/run commands.
- **Your turn** box: challenge + "Show hint" (`<details>`, works without JS).
- **Check your understanding** box.
- **Mark chapter complete** toggle.
- Previous / next chapter links.

### 5.4 Entry points

- Top bar link **Code Mastery** after Αρχείο (`TopBar.astro`).
- Same link in the Start menu page list (`StartMenu.astro`).
- A Code Mastery tile on the homepage desktop (`Desktop.astro` /
  `CourseShelf.astro`) linking to `/learn/`.

### 5.5 Search

Chapter and track pages are `searchable`, with a Pagefind filter
`kind = Code Mastery` and `track = Java`. Labs carry `data-pagefind-ignore`.

## 6. Progress

Reuse `src/scripts/tick-store.ts` (localStorage key `cc-ticks-v1`, `cc:ticks`
event, cross-tab sync). Chapter ids are namespaced
`learn/<track>/<slug>`, so they cannot collide with assignment ids
(`<course>/…`). A small client script:

- toggles the chapter's tick from the "Mark chapter complete" button;
- fills ✓ marks and the progress bar on the track page;
- fills "n / N" on `/learn/` cards.

Pages render correctly with no JavaScript or blocked storage (no ticks shown,
button hidden).

## 7. Labs

Each source lab is re-implemented in the CN6003 pattern: pure, tested logic in
`src/lib/`, a mount function in `src/scripts/demos/`, registered in
`src/scripts/demos.ts`, glass styling in light/dark, text fallback inside the
`data-demo` div.

| Demo id | Source | Logic module | Chapter |
| --- | --- | --- | --- |
| `java-loop` | `labs.js` loop trace | `src/lib/java-labs/loop.ts` | 06 Loops and Execution Tracing |
| `java-memory` | `advanced-labs.js` references | `src/lib/java-labs/memory.ts` | 10 Stack, Heap, and References |
| `java-recursion` | `recursion-lab.js` | `src/lib/java-labs/recursion.ts` | 11 Recursion and the Call Stack |
| `java-graph` | `labs.js` BFS/DFS | `src/lib/java-labs/traversal.ts` | 30 BFS and DFS |
| `java-paths` | `advanced-labs.js` Dijkstra/A* | `src/lib/java-labs/paths.ts` | 31 Dijkstra and A* |

Behaviour, graphs, weights, heuristics and step policies match the source
exactly (e.g. visited-on-discovery DFS with fixed neighbour order; nodes
settled on expansion). Existing `src/lib/search-explorer.ts` is reused where
its semantics match the source; otherwise a new module is written.

The knowledge-check quiz uses the existing `Quiz` component, `src/lib/quiz.ts`
scoring and `src/scripts/quiz.ts`. The track page converts each question into
a `QuizQuestion` (options lettered with the site's `OPTION_LETTERS`, the
answer index into a letter). The source has a per-question explanation
(`why`) that the component does not support yet, so `QuizQuestion` gains an
optional `explanation`, shown under each question after submitting. Existing
assignment quizzes are unaffected (the field is absent there).

## 8. Testing and verification

- **Unit tests (vitest):** quiz explanation rendering does not change existing quizzes; each lab module's step sequence against the
  source's frames; chapter-id namespacing; cross-file checks (valid and
  invalid fixtures).
- **Import verification** (§4) for all 36 chapters.
- **`npm run build`:** `astro check`, content validation,
  `scripts/check-build.mjs` (duplicate ids, contrast), Pagefind.
- **Browser:** `/learn/`, `/learn/java/`, a lab chapter, and a coming-soon
  track in light and dark and at 375px width; mark complete → ✓ on track page
  and count on `/learn/`; a Java chapter appears in site search.

## 9. Delivery

Branch `code-mastery` from `main`, in a separate worktree
(`../College-Compass-code-mastery`) so in-progress course work is untouched.
One PR, four commits:

1. Content model (`tracks`, `chapters`) and cross-file checks
2. Pages, progress script, and entry points
3. Import script, 36 Java chapters, five coming-soon tracks
4. Labs, quiz and example links

`docs/ROADMAP.md` gets a Code Mastery row. The PR description includes the
import verification output and the list of hand-converted fragments.
