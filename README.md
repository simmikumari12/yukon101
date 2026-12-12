# Yukon 101 — Learn the language of Mars

A static, responsive learning prototype for the constructed language Yukon/Yukonian. Everything is bundled in `index.html`; it needs no external libraries, API keys, account, database or network connection. Word audio uses automatic system speech synthesis and is approximate, not independently verified. Some system voices may require a network connection; the rest of the learning tools are offline. The student's own voice recordings are not included in the distribution.

## Run locally

Unzip the project and open `index.html` in a normal browser (Chrome, Safari, Firefox, etc.). If file-based browser restrictions interfere, serve the folder locally:

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000. Local learning progress uses localStorage where supported; different browsers/origins have separate progress. Reset is available under About Yukon.

## Features

- Search and filter 221 vocabulary entries; save favorites.
- Grammar Lessons contains eight grammar lessons; source notes are centralized in About Yukon.
- Practice Quiz contains eight sentence-builder exercises first, followed by ten multiple-choice questions with feedback and a stored best score.
- Phonology sound guide on the Overview page; word pronunciation remains in the dictionary.
- Source notes identifying inconsistent or unresolved spellings and rules.

## Customize and deploy

Edit the inline HTML, CSS, and JS in `index.html`. Data arrays are `words`, `lessons`, `exercises`, `questions`, and `sounds`. For a public static site, upload `index.html` to a static host (e.g. GitHub Pages or Vercel; no build step). Review source permissions and do not publish personal recordings without consent.

## Source material

- Interdisciplinary Seminar Presentation (1).pdf, 30 slides, especially slides 5, 8–29.
- 0 Legally Blonde Transcript (3).pdf, especially vocabulary on pages 5–11 and translations on pages 16–21.

The latest deck takes precedence over earlier inconsistent examples for the main vocabulary; unresolved forms are noted rather than silently standardized. The project has not completely defined phonology and some grammar. This is a rule-based teaching prototype, not a general-purpose translator or verified native pronunciation system.

## Individual assignment

The syllabus says the individual component should be done on your own, and a website is not specifically listed. This AI-assisted scaffold should be reviewed with the instructor and adapted independently; do not present it as entirely independently authored. Suggested personal additions: create your own lesson and quiz examples, record your own pronunciation guide, document decisions about ambiguous forms, and explain what you learned converting linguistic structures into interactive exercises.

## Testing

The page was loaded in Chromium with its HTML injected because this environment blocks direct file and localhost navigation. Dictionary search/save, lesson completion, one sentence-builder challenge, all ten quiz transitions, were tested without JS errors. Mobile homepage width was checked at 390 px. Reload persistence was not verified in this restricted environment.



## v1.5 — Automatic voice only
The dictionary chooses the highest-ranked available English system voice automatically, preferring enhanced or natural voices and favoring local playback when quality is comparable. The speaker starts pronunciation; the details panel has one Listen/Stop button. Voice selectors, speed choices and robotic offline recordings have been removed. If no system speech can play, an explanatory message appears. Actual voice quality and availability depend on the browser and device.


## v1.6 — Grammar and Practice
Grammar lessons and sentence builder are now two internal sections of one main navigation item. The final lesson opens the builder. Existing #builder deep links open the practice section directly. All other learning features and automatic pronunciation remain unchanged.

## v1.7
Renamed the combined section Grammar and Practice; behavior unchanged.

## v1.8 — Practice Quiz
Grammar Lessons is standalone. Practice Quiz opens with Practice (sentence builder), followed by the Practice Quiz subtab. Completing the final lesson links to Practice; completing the builder offers a Start practice quiz button. Existing #builder links work; #quiz-test opens the quiz directly.
