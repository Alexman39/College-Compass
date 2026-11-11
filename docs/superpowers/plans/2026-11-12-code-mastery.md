# Code Mastery Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a `/learn/` "Code Mastery" area to College Compass with the 36 Java chapters imported faithfully, five coming-soon tracks, five Java labs and the Java quiz.

**Architecture:** Two new Astro content collections (`tracks` YAML, `chapters` Markdown) validated by a pure `checkLearn()` function wired into the existing `validateContent()`. Three page routes render them; chapter progress reuses the browser-only tick store. A one-off Node script converts the owner's Code Mastery archive into Markdown. Labs follow the existing pattern: tested logic in `src/lib/`, a `mount()` in `src/scripts/demos/`, registered in `src/scripts/demos.ts`.

**Tech Stack:** Astro 7 (static), TypeScript, zod (`astro/zod`), vitest, plain CSS with tokens, Pagefind.

**Spec:** `docs/superpowers/specs/2026-11-12-code-mastery-design.md` (read it first).

## Global Constraints

- Work only in the worktree `/Users/alexandermaniateas/Documents/Projects/College-Compass-code-mastery` on branch `code-mastery`. Never touch the main checkout or its branch.
- Run `npm install` once in the worktree before Task 1 (it has no `node_modules`).
- Source archive (git-ignored, read-only): `/Users/alexandermaniateas/Documents/Projects/College-Compass/materials/code-mastery-src/code-mastery`. Referred to below as `$SRC`. Nothing from `materials/` is committed except what the import script writes into `src/content/`.
- Lesson text is English and **faithful**: no rewording, no added content. Interface chrome is Greek, using the exact strings given in tasks.
- Links inside the site always go through `url()` / helpers in `src/lib/url.ts` (respects Astro `base`, trailing slashes).
- No new npm dependencies. Plain CSS with existing tokens (`var(--s-*)`, `var(--panel-solid)`, `var(--accent)`, `var(--divider)`, `var(--text-muted)`, `var(--st-done)`); must work in light and dark themes.
- Everything renders without JavaScript; JS only enhances (ticks, labs, quiz scoring).
- Commit after each task with a message ending in `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.
- Commit order deviates slightly from the spec's four commits: the import (spec stage 3) lands before the pages (stage 2) so pages are built against real content. Each task is its own commit.
- `npm test` and `npm run check` must pass at the end of every task; `npm run build` must pass at the end of Tasks 3–9.

## Review Focus

1. **Chapter with no `example`, or track with no `repo`.** The chapter page must not render an empty "Run a complete Java example" box; build must fail if `example` is set but `repo` is missing (Task 1 test).
2. **Blocked or corrupt localStorage.** Progress UI must stay hidden or show zero, never throw (Task 5 test on `progressFor` with an empty set; tick-store already swallows errors).
3. **Chapter HTML the converter doesn't understand** (diagram `div`s, `<br>`, nested tags). It must be reported, never silently dropped (Task 2 `unknown` list must be empty in the committed output, verified in Task 3).
4. **Coming-soon track URL visited directly.** `/learn/react/` must render the outline with no chapter links and no progress bar (Task 4 browser step).
5. **Existing assignment quizzes after the explanation change.** Feedback for quizzes without explanations must be byte-identical to today's (Task 7 test).

---

### Task 1: Learn content model and cross-file checks

**Files:**
- Create: `src/lib/learn.ts`, `src/lib/learn.test.ts`
- Modify: `src/content.config.ts` (add `tracks`, `chapters`; export in `collections`)
- Modify: `src/lib/content.ts` (load the two collections in `runChecks`, push `checkLearn` problems; add getters and types)
- Modify: `src/lib/url.ts` (URL helpers)

**Interfaces:**
- Produces (`src/lib/learn.ts`, pure, no Astro imports):
  - `chapterSlug(id: string): string`: `'java/01-how-java-runs'` → `'how-java-runs'`
  - `chapterNumber(id: string): number`: `'java/01-how-java-runs'` → `1`
  - `chapterTickId(track: string, slug: string): string`: → `'learn/java/how-java-runs'`
  - `groupRuns<T extends { group: string }>(items: T[]): { group: string; items: T[] }[]`: consecutive runs, order kept
  - `interface LearnTrackInput { id: string; filePath?: string; status: 'live' | 'coming-soon'; repo?: string; groups: { id: string }[]; outline?: string[] }`
  - `interface LearnChapterInput { id: string; filePath?: string; track: string; order: number; group: string; example?: string }`
  - `checkLearn(tracks: LearnTrackInput[], chapters: LearnChapterInput[]): string[]`: problem messages, each starting with the file path
- Produces (`src/lib/content.ts`): `type Track = CollectionEntry<'tracks'>`, `type Chapter = CollectionEntry<'chapters'>`, `getTracks(): Promise<Track[]>` (sorted by `order`), `getChapters(trackId?: string): Promise<Chapter[]>` (sorted by `order`)
- Produces (`src/lib/url.ts`): `learnUrl()` → `url('learn/')`, `trackUrl(track: string)` → `url(\`learn/${track}/\`)`, `chapterUrl(track: string, slug: string)` → `url(\`learn/${track}/${slug}/\`)`

- [ ] **Step 1: Write failing tests in `src/lib/learn.test.ts`**

```ts
const java = { id: 'java', status: 'live' as const, repo: 'https://github.com/Alexman39/java-mastery', groups: [{ id: 'foundations' }, { id: 'memory' }] };
const react = { id: 'react', status: 'coming-soon' as const, groups: [], outline: ['JSX'] };
const ch = (o: Partial<LearnChapterInput> = {}) => ({ id: 'java/01-how-java-runs', track: 'java', order: 1, group: 'foundations', ...o });

it('derives slug, number and tick id', () => {
  expect(chapterSlug('java/01-how-java-runs')).toBe('how-java-runs');
  expect(chapterNumber('java/12-classes-objects-and-constructors')).toBe(12);
  expect(chapterTickId('java', 'how-java-runs')).toBe('learn/java/how-java-runs');
});
it('groups consecutive runs without reordering', () => {
  const runs = groupRuns([{ group: 'a' }, { group: 'a' }, { group: 'b' }, { group: 'a' }]);
  expect(runs.map((r) => [r.group, r.items.length])).toEqual([['a', 2], ['b', 1], ['a', 1]]);
});
it('accepts valid content', () => expect(checkLearn([java, react], [ch()])).toEqual([]));
it.each([
  ['unknown track', [java, react], [ch({ track: 'kotlin' })], /track "kotlin" does not exist/],
  ['unknown group', [java, react], [ch({ group: 'oop' })], /group "oop" is not one of java's groups/],
  ['duplicate order', [java, react], [ch(), ch({ id: 'java/01-other' })], /chapter 1 is used twice/],
  ['file number ≠ order', [java, react], [ch({ order: 2 })], /file number 01 does not match order 2/],
  ['live without chapters', [java, react], [], /live track has no chapters/],
  ['live with outline', [{ ...java, outline: ['x'] }, react], [ch()], /live track must not have an outline/],
  ['coming-soon with chapters', [java, react], [ch(), ch({ id: 'react/01-jsx', track: 'react', order: 1, group: 'x' })], /coming-soon track must not have chapters/],
  ['coming-soon without outline', [java, { ...react, outline: [] }], [ch()], /coming-soon track needs an outline/],
  ['example without repo', [{ ...java, repo: undefined }, react], [ch({ example: 'Loops' })], /example "Loops" needs the track's repo/],
])('reports %s', (_n, tracks, chapters, msg) => {
  expect(checkLearn(tracks as LearnTrackInput[], chapters as LearnChapterInput[]).join('\n')).toMatch(msg);
});
```

- [ ] **Step 2: Run `npx vitest run src/lib/learn.test.ts`.** Expected: FAIL, module not found.

- [ ] **Step 3: Implement `src/lib/learn.ts`** so every test passes. Messages must start with `filePath ?? \`src/content/<collection>/<id>\`` like the existing checks.

- [ ] **Step 4: Run the test again.** Expected: PASS.

- [ ] **Step 5: Add the collections to `src/content.config.ts`**, reusing `blank`, `hexColor`, `slug`, `COURSE_ICONS`:
  - `tracks`: `glob({ pattern: '*.yaml', base: './src/content/tracks' })`; fields per spec §3.1: `title` string min 1, `tagline` string, `description` `z.string().max(160)`, `status` enum, `order` int ≥1, `accent` hexColor, `icon` `z.enum(COURSE_ICONS)`, `repo` `blank(z.url())`, `groups` array of `{ id: slug, title: string }` default `[]`, `outline` `z.array(z.string()).optional()`, `quiz` optional array of `{ q: string, options: z.array(z.string()).min(2).max(6), correct: z.number().int().min(0), why: z.string() }` refined so `correct < options.length`.
  - `chapters`: `glob({ pattern: '**/*.md', base: './src/content/chapters' })`; fields per spec §3.2: `track: reference('tracks')`, `order` int ≥1, `group` slug, `title`, `subtitle`, `challenge`, `hint`, `check` (all non-empty strings), `example: blank(z.string())`, `description: blank(z.string().max(160))`.

- [ ] **Step 6: Wire into `src/lib/content.ts`.** Load `tracks` and `chapters` in `runChecks`' `Promise.all`; map to the input shapes (`track: c.data.track.id`, `order`, `group`, `example`, `id`, `filePath`) and `problems.push(...checkLearn(...))`. Add `Track`, `Chapter`, `getTracks`, `getChapters` (both await `validateContent()` first, like the other getters). Add the URL helpers to `src/lib/url.ts`.

- [ ] **Step 7: Verify.** `npm test` → all pass. `npm run check` → 0 errors. (No content yet: a live-track check can't fire with zero tracks.)

- [ ] **Step 8: Commit** `Add Code Mastery content model and checks`.

---

### Task 2: Import script (Java chapters, tracks)

**Files:**
- Create: `scripts/import-code-mastery.mjs`, `scripts/code-mastery/html-to-md.mjs`, `scripts/code-mastery/html-to-md.test.ts`

**Interfaces:**
- Produces: `htmlToMarkdown(html: string): { md: string; unknown: string[] }` (ES module export from `scripts/code-mastery/html-to-md.mjs`; `unknown` lists every tag it could not convert, e.g. `'div.pipeline'`)
- Produces: CLI `node scripts/import-code-mastery.mjs <SRC> [--out src/content]` that writes chapter and track files and prints a report (counts plus every `unknown` with its chapter).
- Add `'scripts/**/*.test.ts'` to `include` in `vitest.config.ts`.

- [ ] **Step 1: Write failing tests for `htmlToMarkdown`.**

```ts
expect(htmlToMarkdown('A <strong>bold</strong> and <code>x &lt; 5</code>.').md).toBe('A **bold** and `x < 5`.');
expect(htmlToMarkdown('<em>it</em>').md).toBe('_it_');
expect(htmlToMarkdown('<p>One</p><p>Two</p>').md).toBe('One\n\nTwo');
expect(htmlToMarkdown('<ul><li>a</li><li>b</li></ul>').md).toBe('- a\n- b');
expect(htmlToMarkdown('Use “quotes” — fine').md).toBe('Use “quotes” — fine');
const r = htmlToMarkdown('<div class="pipeline"><div class="node">Main.java</div></div>');
expect(r.unknown).toEqual(['div.pipeline', 'div.node']);
```

- [ ] **Step 2: Run** `npx vitest run scripts/code-mastery`. Expected: FAIL.

- [ ] **Step 3: Implement `htmlToMarkdown`** with regex/tokenising over the small tag set used by the source (`strong`, `b`, `em`, `i`, `code`, `p`, `ul`/`ol`/`li`, `br`, `a`); decode `&lt; &gt; &amp; &quot; &#39;`. Unknown tags: record `tag.firstClass` (or `tag`), keep their inner text.

- [ ] **Step 4: Run tests.** Expected: PASS.

- [ ] **Step 5: Implement `scripts/import-code-mastery.mjs`.**
  - Load Java chapters exactly as the audit did: create a `vm` context with a Proxy stub `document` (every property/call returns the proxy), `localStorage` stub, `window = context`; run `lessons-extra.js`, `labs.js`, `advanced-labs.js`, `recursion-lab.js`, `lessons-expanded.js`; then run `app.js` with `const lessons=` → `var lessons=` and `const all=` → `var all=`, catching the trailing `scrollTo` error. Expect `lessons.length === 36` or exit 1.
  - Quiz: the `questions` array inside `labs.js` (`{ q, options, correct, why }`). Extract by running `labs.js` with `const questions=` → `window.__questions=`.
  - `exampleFor` map: the `runnableExamples` array and `aliases` object in `app.js` (expose the same way); the chapter's `example` is the file name for `aliases[title] || title`.
  - Coming-soon outlines: `window.COURSE_DATA[].title` from each `{javascript,react,python,fastapi,postgresql}-course.js`.
  - File name: `NN-<slug>.md` where slug = title lowercased, `&`→`and`, `*`→`star`, non-alphanumerics → `-`, trimmed (e.g. `31-dijkstra-and-a-star.md`, `36-final-capstone-search-engine-and-route-planner.md`).
  - Group mapping (spec §3.4) from source label text after `· `: `FOUNDATIONS`→`foundations`, `MEMORY`→`memory`, `OBJECT-ORIENTED JAVA`→`oop`, `PRACTICAL JAVA`→`practical`, `DATA STRUCTURES`→`data-structures`, `ALGORITHMS`→`algorithms`, `ADVANCED JAVA`→`advanced`, `FINAL CAPSTONE`→`capstone`. Unknown label → exit 1.
  - Chapter file: YAML front-matter (`track: java`, `order`, `group`, `title`, `subtitle`, `challenge` = `exercise[0]`, `hint` = `exercise[1]`, `check`, `example` when mapped), all strings converted with `htmlToMarkdown` and emitted as double-quoted YAML (escape `\` and `"`). Body: for each section `## <heading>`, blank line, converted text, then if code exists a fence with language `bash` when the heading is `Compile and run` **or** the code's first token is `javac`/`java`/`cd`/`mvn`/`gradle`/`git`, else `java`.
  - `src/content/tracks/java.yaml`: title `Java`, tagline `JVM, memory, OOP and algorithms`, description `36 chapters from how the JVM runs your code to graph search, with labs and a capstone.`, status `live`, order 1, accent `#e0662f`, icon `code`, repo `https://github.com/Alexman39/java-mastery`, groups in this order with titles `Foundations`, `Memory`, `Object-oriented Java`, `Practical Java`, `Data structures`, `Algorithms`, `Advanced Java`, `Final capstone`, and `quiz`.
  - Coming-soon YAMLs (status `coming-soon`, `outline` from source titles, `groups: []`):

    | id | title | tagline | order | accent | icon |
    |---|---|---|---|---|---|
    | javascript | JavaScript | Web fundamentals, the DOM, async code and testing | 2 | `#c8930a` | brackets |
    | react | React | Components, state, hooks and app architecture | 3 | `#1f8fb3` | globe |
    | python | Python | From scripts to packages, testing and data | 4 | `#3a6fb0` | code |
    | fastapi | FastAPI | Python backend APIs | 5 | `#0f8a7e` | network |
    | postgresql | PostgreSQL | Relational databases and SQL | 6 | `#4a5fa8` | database |

    Each gets a `description` ≤160 chars of the form `Coming soon: <n> chapters on <tagline lowercased>.`
  - Print the report; exit 0.

- [ ] **Step 6: Commit** `Add Code Mastery import script` (script only; output comes in Task 3).

---

### Task 3: Run the import and verify it

**Files:**
- Create: `src/content/tracks/*.yaml` (6), `src/content/chapters/java/*.md` (36), `src/content/chapters/java/images/` if needed, `scripts/code-mastery/verify-import.mjs`

**Interfaces:**
- Consumes: Task 2 CLI; Task 1 schema and checks.

- [ ] **Step 1: Run** `node scripts/import-code-mastery.mjs "$SRC"`. Expected: `36 chapters, 6 tracks`, followed by the `unknown` list.

- [ ] **Step 2: Hand-convert every `unknown`.** Expected: only the chapter 1 pipeline diagram. Replace it with an ordered list: `1. **Main.java**: source code` → `2. **javac**: compiler` → `3. **Main.class**: bytecode` → `4. **JVM**: interpreter / JIT`, keeping the paragraph that followed it verbatim. Record each hand edit for the PR description.

- [ ] **Step 3: Write `scripts/code-mastery/verify-import.mjs <SRC>`.** It reloads the source (reuse the loader from Task 2 by exporting it from `import-code-mastery.mjs`) and, for each of the 36 chapters, compares against the Markdown file: same `##` headings in order; same code blocks byte-equal after trimming trailing whitespace per line; challenge, hint and check equal after stripping tags/Markdown markers and collapsing whitespace; prose word count within ±2%. It prints one line per chapter (`✓ 01 how-java-runs` or `✗ 01 … <reason>`) and exits 1 on any ✗.

- [ ] **Step 4: Run it.** Expected: 36 ✓ (chapter 1 may differ only by the diagram; whitelist that one section by heading `The execution pipeline` for the word-count check only).

- [ ] **Step 5: Verify.** `npm run check` (0 errors) and `npm run build` (content checks pass; no pages use the content yet).

- [ ] **Step 6: Commit** `Import 36 Java chapters and five coming-soon tracks`. Paste the verify output into the commit body.

---

### Task 4: `/learn/` and track pages

**Files:**
- Create: `src/pages/learn/index.astro`, `src/pages/learn/[track]/index.astro`, `src/components/learn/TrackCard.astro`, `src/components/learn/ChapterList.astro`

**Interfaces:**
- Consumes: `getTracks`, `getChapters`, `chapterSlug`, `chapterNumber`, `chapterTickId`, `groupRuns`, `learnUrl`, `trackUrl`, `chapterUrl`, `CourseIcon`.
- Produces markup for Task 5's progress script:
  - `[data-progress][data-track="java"][data-total="36"]` containing `[data-progress-count]` (text) and optional `[data-progress-bar]` (element whose `style.width` is set). Rendered with `hidden`; the script reveals it.
  - Each chapter row: `[data-chapter-tick="learn/java/how-java-runs"]` containing `[data-done-mark]` (hidden ✓).

- [ ] **Step 1: Build `TrackCard.astro`** (props `track: Track; chapters: number`), modelled on `CourseTile.astro`: accent header with `CourseIcon` and title (`lang="en"`), tagline, counts line `36 κεφάλαια` / for coming-soon `Σύντομα · 18 κεφάλαια` with a badge `Σύντομα`, `data-status` attribute dims coming-soon (opacity on body only, text contrast must stay ≥4.5:1). Whole card links via the title to `trackUrl(id)`. Live cards include the progress element (`0 / 36 ολοκληρωμένα`).

- [ ] **Step 2: Build `/learn/index.astro`.** `Base` title `Code Mastery`, description `Μάθε Java και άλλες τεχνολογίες, κεφάλαιο προς κεφάλαιο, με εργαστήρια και ασκήσεις.`, `searchable`. Breadcrumbs `Αρχική › Code Mastery`. Intro panel: heading `Code Mastery`, paragraph `Διάλεξε μια τεχνολογία και προχώρα κεφάλαιο προς κεφάλαιο: διάβασε, ακολούθησε τον κώδικα, λύσε την άσκηση, απάντησε στην ερώτηση και σημείωσέ το ως ολοκληρωμένο.` and `Η πρόοδός σου αποθηκεύεται μόνο σε αυτόν τον browser.` Then a grid of `TrackCard`s in `order`.

- [ ] **Step 3: Build `ChapterList.astro`** (props `track: Track; chapters: Chapter[]`): `groupRuns` over chapters mapped to `{ group, chapter }`; each run gets an `h3` with the group's title from `track.data.groups`; rows are links: `NN` number, title (`lang="en"`), subtitle, and the tick element.

- [ ] **Step 4: Build `/learn/[track]/index.astro`.** `getStaticPaths` over all tracks. Breadcrumbs `Αρχική › Code Mastery › <title>`. Header panel with accent top border, title, description, `<span hidden data-pagefind-meta="kind">Code Mastery</span>`, `<span hidden data-pagefind-filter="track">{title}</span>`, `searchable`.
  - Live: progress bar element; `ChapterList`; panel `Κώδικας εξάσκησης` with text `Τα εκτελέσιμα παραδείγματα, η εργασία capstone και η σουίτα εξάσκησης βρίσκονται στο GitHub.` and a link `Άνοιγμα στο GitHub` to `repo` (only when `repo` set); if `quiz`, a panel `Έλεγχος γνώσεων` (filled in Task 7; leave a placeholder comment, not visible text).
  - Coming soon: a note `Αυτή η διαδρομή γράφεται. Τα κεφάλαια που έρχονται:` followed by an ordered list of `outline` (`lang="en"`, no links, no progress).

- [ ] **Step 5: Verify in the browser.** `npm run dev`; open `/learn/`, `/learn/java/`, `/learn/react/` at 375px and desktop, light and dark. Check: 6 cards in order; Java lists 36 chapters, with "Practical Java" and "Data structures" headings each appearing twice; React shows 16 outline items and no links. `npm run build` passes, including `check-build.mjs`.

- [ ] **Step 6: Commit** `Add Code Mastery home and track pages`.

---

### Task 5: Chapter page and progress

**Files:**
- Create: `src/pages/learn/[track]/[chapter].astro`, `src/scripts/learn-progress.ts`, `src/lib/learn-progress.ts`, `src/lib/learn-progress.test.ts`

**Interfaces:**
- Consumes: Task 4 markup contract; `readTicks`, `setTick`, `onTicksChange` from `src/scripts/tick-store.ts`.
- Produces: `progressFor(ticks: ReadonlySet<string>, ids: readonly string[]): { done: number; total: number; percent: number }` (percent rounded, 0 when total is 0).
- Chapter-page markup: `button[data-complete="learn/java/<slug>"]` (rendered `hidden`), label text toggles between `Σημείωσε ως ολοκληρωμένο` and `✓ Ολοκληρώθηκε`, with `aria-pressed`.
- Track and home pages emit `data-ids` (comma-separated tick ids) on each `[data-progress]` element.

- [ ] **Step 1: Write failing tests.**

```ts
expect(progressFor(new Set(), ['a', 'b'])).toEqual({ done: 0, total: 2, percent: 0 });
expect(progressFor(new Set(['a', 'x']), ['a', 'b', 'c'])).toEqual({ done: 1, total: 3, percent: 33 });
expect(progressFor(new Set(['a']), [])).toEqual({ done: 0, total: 0, percent: 0 });
```

- [ ] **Step 2: Run** them and watch them fail. **Step 3:** implement `progressFor`. **Step 4:** run them and watch them pass.

- [ ] **Step 5: Implement `src/scripts/learn-progress.ts`.** On load and on `onTicksChange`: for every `[data-progress]`, compute `progressFor` from `data-ids`, set `[data-progress-count]` to `${done} / ${total} ολοκληρωμένα`, set bar width `${percent}%`, unhide. For every `[data-chapter-tick]`, toggle its `[data-done-mark]`. For `[data-complete]`, unhide, sync label and `aria-pressed`, and toggle `setTick` on click. Add `data-ids` to the Task 4 progress elements and import the script on `/learn/`, the track page and the chapter page.

- [ ] **Step 6: Build the chapter page.** `getStaticPaths` over live tracks' chapters with `prev`/`next` from the sorted list. Mirror the week page (`src/pages/courses/[slug]/week/[week].astro`): same `.page`, `.lesson` panel with `border-top: 4px solid var(--accent)`, `WidthToggle`, `Lightbox`, the `import 'katex/dist/katex.min.css'` line, and the `import '~/scripts/demos'` script. Content, in order:
  - Breadcrumbs `Αρχική › Code Mastery › Java › Κεφάλαιο NN`. Pagefind meta/filter as Task 4. `Base` title `<title> · Java · Code Mastery`, description = `description ?? subtitle`, `searchable`.
  - Kicker `Κεφάλαιο NN · <group title>` (`data-pagefind-ignore`), `h1` title, lead subtitle; `lang="en"` on the article.
  - `<Content />` in `.prose`.
  - When `example`: section `Run a complete Java example` (English, as in source) with the source's sentence `This example has its own main method and can be compiled independently. Predict its output before running it.`, links `View <File>.java source` → `${repo}/blob/main/examples/src/<File>.java` and `Expected output` → `${repo}/blob/main/examples/expected/<File>.txt`, and a `bash` code block `cd examples/src\njavac <File>.java\njava <File>`.
  - Panel `Η σειρά σου` with the challenge rendered by `inlineMarkdown` (below, via `set:html`), then `<details><summary>Δείξε υπόδειξη</summary>…hint…</details>`. The check question uses `inlineMarkdown` too.
  - `inlineMarkdown(s: string): string` lives in `src/lib/learn.ts`: escape `& < > "`, then convert `` `code` `` → `<code>`, `**b**` → `<strong>`, `_i_` (word-bounded) → `<em>`, and blank lines → paragraph breaks. These are the only constructs the importer emits in front-matter. Tests in `learn.test.ts`: `` inlineMarkdown('Use `a < b` and **this**') `` → `` 'Use <code>a &lt; b</code> and <strong>this</strong>' ``; `inlineMarkdown('snake_case_name')` → unchanged; `inlineMarkdown('<script>')` → `'&lt;script&gt;'`. Write these before the helper, run them and watch them fail, then implement.
  - Panel `Έλεγξε την κατανόησή σου` with the check, then the source's line `Explain your answer aloud or in writing before continuing.` in italics.
  - The complete button.
  - Pager like the week page: `← Προηγούμενο` / `Επόμενο →` with `Κεφάλαιο NN: <title>`.

- [ ] **Step 7: Verify in the browser.** Open chapter 1 and chapter 36 (no `next`), light and dark, 375px. Mark chapter 1 complete, then check that `/learn/java/` shows ✓ and `1 / 36` and `/learn/` shows `1 / 36`. Unmark it and the count goes back to 0. Hint opens with JS disabled. Code blocks are highlighted. `npm run build` passes.

- [ ] **Step 8: Commit** `Add Code Mastery chapter page and progress tracking`.

---

### Task 6: Entry points

**Files:**
- Modify: `src/components/TopBar.astro` (links array), `src/components/StartMenu.astro` (page list), `src/components/desktop/Desktop.astro`
- Create: `src/components/desktop/LearnTile.astro`

- [ ] **Step 1:** Add `{ href: learnUrl(), label: 'Code Mastery' }` after `Αρχείο` in both link arrays, with `lang="en"` on the rendered link text if the components support per-link `lang` (add an optional `lang` field if not). `isCurrent` must also mark it current on `/learn/**`: change the TopBar's current test for this link to `Astro.url.pathname.startsWith(learnUrl())`.
- [ ] **Step 2:** `LearnTile.astro` (no props): a glass panel after `CourseShelf` in `Desktop.astro`, heading `Code Mastery`, text `Μάθε Java κεφάλαιο προς κεφάλαιο, με εργαστήρια και ασκήσεις. Ακολουθούν JavaScript, React, Python, FastAPI και PostgreSQL.`, a `JellyButton` link `Ξεκίνα` to `learnUrl()`.
- [ ] **Step 3: Verify.** Top bar fits at 375px without overflow (if it wraps, follow the existing collapse behaviour, don't invent a new one); `/styleguide` still renders the desktop; `npm run build` passes (no duplicate ids).
- [ ] **Step 4: Commit** `Link Code Mastery from the top bar, Start menu and desktop`.

---

### Task 7: Quiz explanations and the Java knowledge check

**Files:**
- Modify: `src/lib/quiz.ts` (`QuizQuestion.explanation?: string`), `src/components/Quiz.astro`, `src/scripts/quiz.ts`, `src/lib/quiz.test.ts`
- Modify: `src/pages/learn/[track]/index.astro`
- Add to `src/lib/learn.ts`: `toParsedQuiz(quiz: { q: string; options: string[]; correct: number; why: string }[]): { quiz: ParsedQuiz; answers: string[] }`, with tests in `learn.test.ts`

- [ ] **Step 1: Write failing tests.** `toParsedQuiz` on the source's first question (`'What does javac produce?'`, options `['Native CPU instructions','Java bytecode in .class files','A running JVM']`, correct 1, why `'javac compiles source to bytecode; the JVM executes it.'`) returns question number 1, letters `α β γ`, answers `['β']`, explanation equal to the why text. Add a `parseQuiz` test asserting existing Markdown quizzes produce questions with `explanation` undefined.
- [ ] **Step 2: Run, watch fail. Step 3: implement. Step 4: run, watch pass.**
- [ ] **Step 5:** `Quiz.astro` renders `<p class="explanation" data-explanation hidden lang="en">` after `[data-feedback]` only when `q.explanation` is set. `quiz.ts` unhides it on submit and hides it on retry. Feedback text is unchanged.
- [ ] **Step 6:** The track page renders `<Quiz quiz answers id="java-quiz" />` in the `Έλεγχος γνώσεων` panel when `track.data.quiz` is set.
- [ ] **Step 7: Verify.** On `/learn/java/`, answering and submitting shows marks plus explanations, and retry clears them. An existing assignment quiz page (find one with `grep -l "^answers:" -r src/content/assignments`) behaves exactly as before. `npm test`, `npm run build`.
- [ ] **Step 8: Commit** `Add the Java knowledge check with per-question explanations`.

---

### Task 8: Java labs: logic modules

**Files:**
- Create: `src/lib/java-labs/loop.ts`, `memory.ts`, `recursion.ts`, `traversal.ts`, `paths.ts` and one `*.test.ts` beside each.

Note: spec §7 allows reusing `src/lib/search-explorer.ts`; it models the water-jug and state trees with different semantics, so all five are new modules.

**Interfaces (all pure; text strings copied verbatim from `$SRC/assets`):**
- `loop.ts`: `loopFrames(): { i: number; output: number[]; text: string }[]`, 6 frames for `for (int i = 0; i < 5; i++)`. Frame k<5 text: `After ${k} iteration(s): i = ${k}; condition ${k} < 5 is true`; frame 5 text: `After 5 iterations: i = 5; condition 5 < 5 is false. Loop ends.`; output `[0..k-1]`.
- `memory.ts`: `MEMORY_STATES: { stack: string; heap: string; detail: string }[]`, the 5 states from `advanced-labs.js` `memory()`, verbatim.
- `recursion.ts`: `factorialFrames(n: number): { stack: number[]; detail: string }[]`; throws `RangeError('Choose an integer from 0 to 8.')` unless `Number.isInteger(n) && 0 <= n <= 8`; `factorial(n: number): number`. Frames exactly as `recursion-lab.js` `prepare()`.
- `traversal.ts`: `NODES`, `ADJ`, `EDGES` from `labs.js`; `traverse(kind: 'bfs' | 'dfs'): { current: string | null; frontier: string[]; closed: string[]; discovered: string[] }[]`, same algorithm as `simulate()` (visited on discovery; DFS pushes reversed neighbours).
- `paths.ts`: `GRAPH`, `POSITIONS`, `H = { A: 7, B: 5, C: 6, D: 2, E: 0 }` from `advanced-labs.js`; `shortestPaths(mode: 'dijkstra' | 'astar'): { active: string | null; detail: string; dist: Record<string, number>; prev: Record<string, string>; closed: string[] }[]` same as `shortest()`; `bestRoute(frame): { route: string[]; cost: number } | null` (walk `prev` back from `E`).

- [ ] **Step 1: Write failing tests** with these exact expectations (derived by hand from the source algorithms):
  - loop: 6 frames; `frames[5].output` = `[0,1,2,3,4]`; `frames[0].text` = `After 0 iteration(s): i = 0; condition 0 < 5 is true`.
  - memory: 5 states; `MEMORY_STATES[3].heap` = `#1 { name: "Grace" }`.
  - recursion: `factorialFrames(4)` has 11 frames (`2n + 3`); frame 5 stack `[4,3,2,1,0]`, detail `Call factorial(0); push a new frame`; last frame stack `[]`; `factorial(4)` = 24; `factorialFrames(9)` and `factorialFrames(2.5)` throw `RangeError`; `factorialFrames(0)` has 3 frames.
  - traversal: both kinds give 7 frames; final `closed` for BFS is `['A','B','C','D','E','F']` and for DFS `['A','B','D','E','F','C']`; DFS frame 1 frontier is `['C','B']`.
  - paths: both modes give 6 frames; `closed` order `['A','C','B','D','E']`; final `dist` `{A:0,B:3,C:2,D:8,E:10}`; `bestRoute(last)` = `{ route: ['A','C','B','D','E'], cost: 10 }`; `bestRoute(frames[1])` = `null`; frame 0 detail `Initialize distances; start A = 0`.
- [ ] **Step 2: Run, watch fail. Step 3: implement. Step 4: run, watch pass.**
- [ ] **Step 5: Commit** `Add tested logic for the five Java labs`.

---

### Task 9: Java labs: demos and placement

**Files:**
- Create: `src/scripts/demos/java-labs.ts` (one `mount` dispatching on `root.dataset.demo`), `src/scripts/demos/java-labs.css`
- Modify: `src/scripts/demos.ts` (register `java-loop`, `java-memory`, `java-recursion`, `java-graph`, `java-paths` → `import('./demos/java-labs')`)
- Modify chapters 06, 10, 11, 30, 31 in `src/content/chapters/java/`

**Interfaces:** consumes Task 8 modules.

- [ ] **Step 1: Implement the mounts**, following the `h()` helper style in `src/scripts/demos/tictactoe.ts`. Lab chrome is English, as in the source: buttons `Reset`, `← Previous`, `Next →` (`Next step →` for the loop lab), selects `Breadth-first search`/`Depth-first search` and `Dijkstra`/`A* (heuristic)`, recursion input label `n (0–8)`, status lines `Step k/N: <detail>` with `aria-live="polite"`. Graph and paths render inline SVG using the source coordinates and viewBoxes (`0 0 420 205`, `0 0 470 220`). Colours come from CSS custom properties defined in `java-labs.css` for light and dark (current/active = warm, closed = done-green, frontier = link-blue, idle = panel), never hard-coded fills. Each lab keeps the source's explanatory note (e.g. the DFS-order note and the Dijkstra/A* weights note) verbatim. Buttons are disabled at the ends, as in the source.
- [ ] **Step 2: Place the labs.** In each chapter, append at the end of the body a `## Interactive lab: <name>` heading (source names: `trace a loop`, `references and memory`, `recursion and the call stack`, `graph traversal`, `shortest paths`), the source intro sentence, and `<div data-demo="java-…" data-pagefind-ignore>` containing a one-sentence English fallback describing what the lab shows.
- [ ] **Step 3: Verify in the browser.** Step every lab to both ends in light and dark at 375px; confirm the graph/paths SVGs fit without horizontal scroll; switch BFS↔DFS and Dijkstra↔A*; enter `9` in recursion and confirm the error message shows. With JS disabled, the fallback text shows. `npm run build` passes.
- [ ] **Step 4: Commit** `Add the five Java labs to their chapters`.

---

### Task 10: Final verification, roadmap, PR

**Files:**
- Modify: `docs/ROADMAP.md` (add a row: `**Code Mastery** | /learn/ with Java (36 chapters, 5 labs) and five coming-soon tracks | ✅ Done`, plus a "Next" line: rewrite Java section by section, then JavaScript)

- [ ] **Step 1:** `npm test`, `npm run build` → both pass; record the test count.
- [ ] **Step 2:** `npm run preview`; search the site for `bytecode` and confirm the Java chapter 1 result shows with kind `Code Mastery`.
- [ ] **Step 3:** Re-run `node scripts/code-mastery/verify-import.mjs "$SRC"` → 36 ✓. (Lab sections were appended, so the verifier must ignore headings starting with `Interactive lab:`; adjust it in this step if needed.)
- [ ] **Step 4:** Update the roadmap and commit `Note Code Mastery in the roadmap`.
- [ ] **Step 5:** Push the branch and open a PR to `main` titled `Code Mastery: Java track, labs and coming-soon tracks`. The body covers: a summary, the quality table from the spec, the verify output, the list of hand edits from Task 3, the screenshots checked, and known follow-ups (rewrites; ch. 17 vs 18–19 overlap; interleaved groups). End with `🤖 Generated with [Claude Code](https://claude.com/claude-code)`. Ask the owner before pushing.
