---
name: teach-me
description: Build a study-guide web page (a hand-written HTML artifact) that teaches one course topic from the lecture slides and transcripts, in lecture order, with the important slides embedded next to the explanation, verified worked examples, self-check questions placed right after each idea, and key takeaways. Use when the user says "/teach-me <topic>", or asks to be taught, walked through, or caught up on a lecture topic ("I missed the KMP lecture", "explain dynamic programming like I wasn't in class", "make me a study page for edit distance"), in a course folder set up by course-ingest (an INDEX.md plus a text mirror of the slides). Not for exam reference or cheat sheets; that's the reference-sheet skill.
---

# Teach me a topic

Turn one topic from a course's slides and lecture transcripts into a page that teaches it to someone who missed class: the lecture's order, a plain explanation of each idea, the slides that carry it shown beside that explanation, like lecture notes next to the slide, a few self-check questions right after each idea so the reader practises it while it's fresh, then takeaways.

The argument is the topic, e.g. `/teach-me algorithms on strings`. If none is given, ask which topic.

## Before you start

This skill expects a course folder prepared by `course-ingest`:
- an `INDEX.md` mapping decks, transcripts, and exam hints;
- a text mirror of the lecture folder, named after it (`lectures/` → `lectures-text/`, `slides/` → `slides-text/`; `INDEX.md` and `CLAUDE.md` say which), with `===== Page N =====` markers;
- a `CLAUDE.md` with reading rules.

Read `CLAUDE.md` and `INDEX.md` first. The project's rules win over this skill where they conflict, for example on exam scope, garbled symbols in extracted text, or what kinds of study material are allowed. If there is no `INDEX.md` or text mirror, say so and offer to run `course-ingest` first; guessing at slide ranges without them produces a page that skips or misorders material.

One exception, on purpose: course-ingest's `CLAUDE.md` says to read the PDFs directly when only a few decks are needed. For this skill, use the contact sheets in step 3 instead. They still show you every page of the deck, but as a handful of images rather than one per page, which matters when a single topic spans 40–50 slides and the conversation has an image cap.

Tools: poppler-utils (already needed by course-ingest) and ImageMagick for the slide images. If ImageMagick is missing, `slides.sh` says so; give the user the install command (`sudo apt install imagemagick` · `brew install imagemagick`). If they'd rather not install it, view the topic's pages directly with Read in batches of at most 20, and embed full-size PNGs from `pdftoppm -r 110 -f N -l N`.

**Where things go.** Keep the page's source in the project, so a later session can fix or extend it:

```
study-guides/<topic-slug>/
  index.html       the page
  slides/sNN.png   the embedded slides
  check.py         the verification script from step 4
  ARTIFACT.md      the published link, slug and live version, plus the date and the deck/lecture range covered
```

Scratch work (the rendered pages and contact sheets) goes in the session's scratchpad. If `study-guides/<topic-slug>/` already exists, this is a revision: read `ARTIFACT.md` and the existing page, and update that page rather than starting a new one (see "Revising" in step 7).

## 1. Locate the topic

- Find the deck(s) and slide range in `INDEX.md`, and which transcripts cover them. If the index gives transcript line numbers, use them. If it only says which lecture covers which slides, grep that transcript for the topic's slide titles and key terms to find where the discussion starts and ends. Grep the text mirror to confirm the slide range and catch anything the index misses.
- Collect the exam hints `INDEX.md` lists for this topic (past exam questions, "won't ask this", what's in scope). They go on the page.
- Tell the user in one line where the topic lives ("deck 11, slides 2–49, lectures 8–11"), especially if their guess was off.
- One topic per page. If it spans more than about two decks or ~60 slides, propose splitting into several pages and ask before going on. A page that tries to cover a whole unit stops teaching and turns into a summary.

## 2. Read everything for the topic, as text

- Read the deck's text-mirror pages for the whole range. This gives you the wording and page number of every slide.
- If there are transcripts, read their ranges in full, not just skim them. The slides give definitions; the transcripts give what the slides can't: the lecturer's intuition and analogies, which parts they called hard or important, questions asked in class and their answers, and exam hints. Transcripts are speech-to-text, so names and terms come out garbled; take terminology from the slides.
- If the course has no transcripts, teach from the slides alone. Leave out the in-class callouts rather than inventing lecturer remarks, and say in the final report that the page is slides-only.
- Note off-slide asides. If the project scope is "what's on the slides", leave them out or mark them as out of scope.

## 3. Look at the slides cheaply

Conversations cap the number of images, and past the cap earlier images silently disappear. Don't view slides one by one. Make contact sheets instead:

```bash
<skill-dir>/scripts/slides.sh sheets <deck.pdf> <scratchpad>/<deck-name>
```

This renders every page and tiles them 9 per image, each labelled with its page number, and prints which pages each sheet holds. View only the sheets that cover your range. Write down any formula, number, or table you take from an image as soon as you see it.

From the sheets, pick the slides to embed:
- **Embed** diagrams, figures, charts, formulas, worked examples, tables, pseudocode, and the slides behind in-class questions.
- **Skip** title slides, near-duplicates (successive build-up slides: keep the most complete one), and plain-text slides whose content your prose already covers.

If a detail is too small to read on a sheet, view that one page at full size.

## 4. Verify the examples by recomputing them

Slides have typos, extraction mangles numbers, and a wrong worked example on a study page does real damage. Before any number goes on the page:

- For algorithmic topics, write a short script, `study-guides/<topic-slug>/check.py`, that implements the algorithm, and run it on the slides' own examples. Compare its output with the slide.
- Use the same script to produce anything you add yourself: a fully filled table the slide only shows in part, a step-by-step trace, self-check answers.
- For non-algorithmic topics, recompute every numeric example or derivation you can (arithmetic, formulas, small proofs).
- Keep a list of slide typos and discrepancies you find. They get flagged on the page where the slide appears.

If you can't verify something, say so on the page rather than presenting it as fact.

## 5. Prepare the images

```bash
<skill-dir>/scripts/slides.sh compress <scratchpad>/<deck-name> study-guides/<topic-slug>/slides 4 7 8 12 ...
```

This writes `slides/sNN.png` as 48-colour PNGs (about 35 KB each and still sharp), which keeps a 30-plus-slide page small. Page numbers are zero-padded to the deck's page-count width, so a deck of 100+ pages gives `s007.png`; use the names the script prints. For a topic spanning two decks, run `sheets` for each deck into its own scratch folder and `compress` into separate subfolders (`slides/deck9/`, `slides/deck10/`) so the numbers don't collide. Publish the images as supporting files next to the page rather than inlining them as data URIs.

## 6. Write the page

The output is always a **hand-written HTML page published as a claude.ai artifact** (the `claude-artifacts` tools), not a Docs document, a Slides deck, or any other artifact type, even though "study guide" sounds like a document. The user chose this format. It is the only one that gives full control over the parts that make the page teach: slide images side by side with the prose that explains them, colour-coded tables and traces, and self-check answers hidden behind `<details>` toggles.

Before you write, call `guide` with `intent: "other"`, then read its `pages` and `design` topics, and follow the plain-page rules they give (page skeleton, `<title>` and `<meta name="claude:search">`, allowed sources, theming, phone width). `guide` lists artifact types and may suggest starting from one (Docs, Slides, Data…); don't: this skill's format choice overrides that suggestion. Write the page to `study-guides/<topic-slug>/index.html`, starting with `<!DOCTYPE html>`: the host refuses a page without one.

**Structure**
- Header: topic name, deck and lecture numbers, a one-sentence summary, and a small table of contents linking each part.
- One section per idea, in the order the lecture covered them. Each section explains the idea plainly (as if to someone who missed class), with each slide placed **to the right of the text that discusses it**, so the reader always knows which slide a paragraph is about. End that text with a short note on what to notice, starting with the slide's label ("<b>Slide 18.</b> Horizontal step = insert, diagonal = substitute"); a note that just repeats the slide title adds nothing. If two consecutive slides share one explanation (a worked example's start and end, a proof's picture and its full statement), stack them in the same right-hand column.
- Callout boxes for: in-class moments (analogies, what the lecturer stressed), exam hints, and the tables or traces you computed yourself.
- **Self-check questions go inside the lecture, not at the end.** Close each section with a short "Try it" block, so the reader learns an idea and immediately uses it while it's fresh. Write questions that make sense for this lecture and this idea: whatever would show the reader whether they actually understood it. Hide each answer behind a `<details>` toggle so the reader tries first, and number questions continuously across the page so they can be referred to.
  - If the lecture asked a question in class at this point, it belongs here, with the answer given in class hidden like the others.
  - Make every multiple-choice question clickable, with the options as stacked buttons, never as "A. … B. …" inline in the question text. Use the markup, styles and script in `assets/multiple-choice.html` unchanged. Set `data-answer` to the correct letters ("AB" when two are right), write each option's full text from the slide, and keep the question's `<details>` explanation, which opens after the first click.
  - Questions can build on earlier sections, but never on something not yet taught.
- End with **key takeaways** (a short list per part). If some problems only make sense once several sections are done, add a short **"Putting it together"** set for them; don't repeat the per-section questions there.

**Labelling**
- Mark anything you made that isn't on the slides ("computed for this guide").
- Mark answers to homework or past-exam questions as your own, not official solutions, unless an official solution exists in the project.
- Flag slide typos in that slide's note, and give larger errors their own callout below the pair.

**Design**
- **Laptop first.** These pages are read mostly in a laptop browser while studying; phones are the minor case. Design and check for a window about 1280–1440px wide, and where `guide`'s rules weigh phones heavily, keep only what stops the page breaking on one (no sideways scroll, nothing cut off at 400px).
- **Lecture layout.** Wrap each explanation and its slide(s) in a pair: `<div class="pair"><div class="txt">…prose and notes…</div><div class="slides"><figure>…</figure></div></div>`. The figure's caption is just its label, `<figcaption><b>Slide 18</b></figcaption>`, which the slide viewer shows. Everything else (intro, definitions boxes, callouts, tables, Try-it blocks, takeaways) sits in a centred reading column. With the page on `main`:
  ```css
  main { max-width: 1280px; margin: 0 auto; padding: 0 max(16px, 4vw) 80px; }
  main > *:not(.pair) { max-width: 760px; margin-left: auto; margin-right: auto; }
  .pair { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1.35fr); gap: 36px; align-items: start; margin: 26px 0; }
  .pair .slides { position: sticky; top: 16px; }   /* the slide stays in view while longer text beside it scrolls */
  figure { margin: 0 0 18px; }
  @media (max-width: 980px) { .pair { grid-template-columns: minmax(0, 1fr); gap: 14px; max-width: 760px; margin-left: auto; margin-right: auto; } .pair .slides { position: static; } }
  ```
  Put the `main > *:not(.pair)` rule after the page's other rules so it wins over `margin` shorthands on boxes and lists. Build each pair from text that really is about that slide: if a paragraph discusses a slide shown later, move it down next to that slide rather than letting the pair swallow it.
- Borrow the deck's own conventions where they carry meaning, for example if the slides colour-code cases (insert blue, delete green, substitute red), reuse those colours in your prose and tables so page and slides read as one.
- Slide images are white; give them a border so they sit cleanly in dark mode.
- Make every embedded slide click-to-enlarge, so small text (matrices, tables, node labels) stays readable at any size. Copy the viewer in `assets/slide-viewer.html` into the page: its `<style>` rules go at the end of the page's style block, and its `<div>` and `<script>` go just before the KaTeX script. It works on every `figure img` and shows the caption's `<b>` label (e.g. "Slide 18") in its top bar, so keep that caption convention. Don't change it per page.
- Write formulas in LaTeX and render them, rather than typing them as plain text with Unicode symbols: `<span class="tex">\frac{a}{a+c}</span>` inline, `<div class="tex-d">…</div>` for display. Render with KaTeX from cdnjs using `output: "mathml"`. The browser draws MathML natively, so this needs no KaTeX stylesheet or font files, which the artifact host blocks. Put this at the end of the page:

  ```html
  <script src="https://cdnjs.cloudflare.com/ajax/libs/KaTeX/0.16.9/katex.min.js"></script>
  <script>
  (function () {
    if (!window.katex) return;  // the LaTeX source stays visible as a fallback
    document.querySelectorAll(".tex, .tex-d").forEach(function (el) {
      var src = el.textContent;
      try { katex.render(src, el, { output: "mathml", displayMode: el.classList.contains("tex-d"), throwOnError: false }); } catch (e) {}
    });
  })();
  </script>
  ```

  Write `\gt` and `\lt` instead of `>` and `<` inside the LaTeX. A display formula with a side condition ("classify as 1 if …") is often too wide for a narrow window, so put the condition on its own line with `\begin{gathered} … \\ … \end{gathered}`.

## 7. Check, then publish

Errors slip in when you retype things from slides into captions and prose. Before publishing:
- Reread every caption, formula and example on the page against the slide and your script's output.
- Check that each Try-it block sits right after the section it tests and that no question relies on material from a later section.
- Keep the `<!DOCTYPE html>` at the top when previewing too: KaTeX refuses to render in quirks mode, so without it every formula shows as raw LaTeX.
- Take one preview of the page at laptop width (about 1440px) if the session offers a way, fix what it shows, and then publish.

Publish with `publish_files`: `title` is the topic, the same words as the page's `<title>` ("Algorithms on Strings"); `icon` is one generic word (e.g. `book`); `files` lists the page as `{as: "index.html", path: <absolute path>}` and each slide image as `{as: "slides/sNN.png", path: <absolute path>}`. The page is private to the user until they share it. The result carries `slug`, `version` and `url`: write all three into `ARTIFACT.md`, with the date and the range covered.

Record the page in `INDEX.md` too, since that's what every later session reads first. Keep a "Study guides" section with one row per page: topic, folder, the deck/slide/lecture range it covers, and the link. Create the section, and a one-line `study-guides/` entry in the index's layout list, the first time. On a revision, update the existing row instead of adding one.

**Revising.** Republish to the same artifact so the link stays the same; leaving out `slug` creates a new artifact with a new link.
- Get the slug from `ARTIFACT.md`. In a new session, call `get_artifact` for the live version and `list_files` for the paths already published (the tool asks for that before changing an existing artifact).
- Call `publish_files` with `slug`, `base_version` (the live version) and the changed files. It patches by default: files you don't list stay served. If slide images were renamed or dropped, pass `mode: "replace"` with every file, or list the old paths in `remove`.
- For a small text fix to the page alone, `edit_version` (with `slug`, `base_version` and exact `old_text`/`new_text` pairs) is lighter. Mirror the same change in the local `index.html`.
- A conflict means someone published since: read the artifact again and retry from its current state. If `get_artifact` reports the page as shared (`read` is `users`, `org` or `public`), pass that word as `shared_live`.
- Write the new version into `ARTIFACT.md`.

Then tell the user, briefly:
- where the topic lives and what the page covers, part by part
- which content you computed or verified yourself, and any slide typos you flagged
- anything you couldn't verify or chose to leave out (out-of-scope asides, skipped slides, no transcripts)
