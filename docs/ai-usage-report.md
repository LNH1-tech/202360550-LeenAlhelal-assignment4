# AI Usage Report – Assignment 4

**Student:** Leen Alhelal · **ID:** 202360550
**Course:** SWE 363 – Web Engineering and Development
**Repository:** https://github.com/LNH1-tech/202360550-LeenAlhelal-assignment4
**Live site:** https://lnh1-tech.github.io/202360550-LeenAlhelal-assignment4/

---

## Contents

1. [Summary](#1-summary)
2. [Tools used and use cases](#2-tools-used-and-use-cases)
3. [How I worked with AI](#3-how-i-worked-with-ai)
4. [Benefits and challenges](#4-benefits-and-challenges)
5. [Learning outcomes](#5-learning-outcomes)
6. [Responsible use and modifications](#6-responsible-use-and-modifications)
7. [Creative uses of AI](#7-creative-uses-of-ai)
8. [AI use in the presentation](#8-ai-use-in-the-presentation)
9. [Usage log](#9-usage-log)
10. [Evidence](#10-evidence)
11. [Declaration](#11-declaration)

---

## 1. Summary

In Assignment 4, I used **Claude (Opus 5.5)** as a step-by-step tutor and assistant to turn my Assignment 3 portfolio into a finished, deployed product. I used it to audit my site against the rubric, explain problems, suggest fixes, reorganise my CSS and JavaScript, draft content and illustrations for two new projects, and plan and draft the documentation.

I did not accept suggestions automatically. I decided which changes were worth making, rejected several suggestions that did not add value, rewrote content in my own words, tested every change in the browser, and asked for explanations whenever I did not understand something. Every AI-assisted commit is marked with `Assisted-by: Claude (Opus 5.5)`.

---

## 2. Tools used and use cases

| Tool (model) | Used for | Not used for |
|---|---|---|
| **Claude (Opus 5.5)** on claude.ai | Rubric audit, code review, debugging, refactoring CSS and JS, explanations, drafting project text, creating SVG illustrations, planning and drafting documentation | Writing the Route Planner pop-up text (written by me), making final decisions about what to change |
| [TODO: list any other AI tool you used, e.g. IntelliJ AI Assistant, Copilot, ChatGPT, or write "No other AI tools were used."] | | |

### Use cases in detail

| Category | What I asked for | Result |
|---|---|---|
| **Planning** | A step-by-step plan for the assignment, ordered by where the rubric points are | An 8-step plan; I learned that documentation is worth 40% of the grade, so I gave it more time |
| **Code review** | An audit of `index.html`, `styles.css`, `script.js`, and the README against the rubric | A prioritised list of 14 issues (must fix / code quality / content) |
| **Debugging** | Why IntelliJ showed errors in my technical documentation; why two images did not show on GitHub Pages | Learned that a JSON document must be one complete value (wrapped in `{ }`); found that the images were not pushed |
| **Refactoring** | Reorganise `styles.css` (organised by assignment, with 4 `:root` blocks and 3 mobile media queries) and `script.js` (mixed indentation) | One clean structure ordered by page section; same rules, no duplicates |
| **Bug fix** | Fix accessibility settings being reset when `localStorage` is blocked | A single `currentSettings` object kept in memory |
| **Styling** | Error styling for the contact form | `.field-error` and `[aria-invalid="true"]` rules |
| **Content** | Add a Skills section and two new projects (Grad Path, Treasure Chamber Pathfinder) based on my information and my ICS 202 report | HTML for the cards, pop-ups, and Skills section, plus two SVG illustrations |
| **Deployment** | How to deploy to GitHub Pages and what to test afterwards | A deployment and testing checklist |
| **Documentation** | A README and technical documentation that match the rubric, and this report's structure | Drafts that I checked against my code and completed with my own test results |

---

## 3. How I worked with AI

I followed the same process for every change:

1. **Ask:** describe the problem or upload the current file.
2. **Understand:** read the suggestion and ask "why?" when something was not clear (for example, why a JSON snippet needs outer braces, and what the 15-minute refresh was for).
3. **Decide:** accept, change, or reject the suggestion.
4. **Save the original:** store the AI's version in my evidence folder (`artifacts/`) before editing it.
5. **Apply and test:** make the change and test it in the browser (light and dark mode, phone width, keyboard).
6. **Commit:** one commit per change, credited with `Assisted-by: Claude (Opus 5.5)`.

---

## 4. Benefits and challenges

### Benefits
- **A clear plan.** Seeing where the rubric points are helped me spend my time on what mattered most (documentation and the presentation) instead of only adding features.
- **Finding problems I had missed.** The audit found placeholder text still visible in my Route Planner pop-up, form errors with no styling, a missing favicon causing a console error, and documentation describing code that was not in my files.
- **Cleaner code.** My CSS had grown assignment by assignment. Reorganising it by page section made it much easier to read and to explain.
- **Learning while fixing.** Instead of only getting code, I got explanations: why the dark-mode flash happens, why JSON needs one root value, and why reading `localStorage` on every slider movement was fragile.
- **Speed.** Repetitive work such as merging duplicate CSS rules, reformatting, and building a documentation structure took much less time.

### Challenges and limitations
- **Not every suggestion was needed.** The AI suggested a 15-minute weather refresh, changing the project-count wording, and a script to prevent a dark-mode flash. I judged that these did not improve the site for visitors, so I did not use them (see section 6).
- **The AI only knows what I show it.** It only had my old `index.html`, so a full replacement file would have overwritten the Route Planner text I had just written. I had to upload my current file first.
- **AI-drafted content must be checked for accuracy.** The project descriptions were based on what I told the AI, but I still had to check that they described my real role correctly and rewrite them in my own words.
- **Documentation can drift from the code.** My old technical documentation described weather code that was not in my `script.js`. The AI noticed this, but I had to decide whether to change the code or the documentation (I changed the documentation).
- **Tooling issues the AI could not see.** The new images did not appear on GitHub Pages because the files had not been pushed. I found this by checking my repository and `git status`.

---

## 5. Learning outcomes

### Technical skills
- **JSON structure:** a JSON document must be a single value, so a key-value pair like `"current": {...}` must be wrapped in an object.
- **CSS architecture:** keeping all colours in variables, grouping theme overrides (light, dark, two high-contrast modes) in one place, and keeping all media queries together.
- **CSS cascade and specificity:** why `:root[data-contrast="high"][data-theme="dark"]` overrides the dark theme, and why `.project-card[hidden]` needs `!important` when the card uses `display: flex`.
- **State management:** keeping one source of truth (`currentSettings`) in memory and using `localStorage` only to save it.
- **Page load order:** a script at the end of `<body>` runs after the first paint, which can cause a short flash of the wrong theme. A small script in `<head>` would run before the paint.
- **Deployment:** GitHub Pages serves the `main` branch, file names are case-sensitive there (unlike on macOS), and relative paths work both locally and in a sub-folder.
- **Accessibility:** `aria-invalid` and `aria-describedby` for form errors, and why status should never be shown with colour alone.

### Workflow
- Commit and push after each change, and check the version on GitHub, not only my local copy. Content I wrote in Assignment 3 was missing from my files.
- Keep documentation consistent with the code and check it like a test.
- Use `.gitignore` for IDE files (`.idea/`, `*.iml`).

### Using AI well
- Give the AI the current files, not old ones.
- Ask "is this actually needed?" before accepting a suggestion.
- Ask for explanations so I can defend every line of code in my presentation.

---

## 6. Responsible use and modifications

### How I reviewed AI output
- **Tested in the browser:** light and dark mode, high contrast, phone width, keyboard navigation, all four pop-ups, the filter, and the form with valid and invalid input.
- **Checked the code still behaved the same** after the CSS and JS reorganisation, by clicking through every feature in both themes.
- **Checked facts against official sources:** the Open-Meteo documentation for the API fields and the GitHub Pages settings page for deployment.
- **Checked documentation against the code:** every function and variable named in the docs exists in `script.js`.

### Suggestions I rejected

| Suggestion | Why I rejected it |
|---|---|
| Refetch the weather when the data is more than 15 minutes old | Visitors do not keep the pop-up open for 15 minutes; one request per visit is enough. I updated the documentation to describe what the code really does. |
| Change the project count text to "Showing X of Y projects." | The JavaScript replaces the HTML text immediately, so visitors never see a mismatch. |
| Add a script in `<head>` to prevent a dark-mode flash | I tested refreshing in dark mode and could not see a flash. |

### What I changed myself
- **Route Planner pop-up:** I wrote "The problem", "How it works", and "Technologies" myself, based on my ENGL 214 research on accessible routing.
- **Grad Path and Treasure Chamber pop-ups:** [TODO: describe what you rewrote, e.g. "I rewrote both paragraphs to describe my role accurately and added my partner's name."]
- **Skills list:** [TODO: e.g. "I kept / removed … so the list only shows skills I can explain."]
- **README and technical documentation:** I added my own Lighthouse results, browser and device test results, and the feature test checklist, and [TODO: anything else you changed].
- **Repository cleanup:** I removed an unused image and an IDE file and added `*.iml` to `.gitignore`.

### Academic integrity
- I understand and can explain all the code I submitted, including the parts the AI helped with.
- No AI output was submitted without review; content about my own projects is in my own words.
- All AI use is declared in this report, in commit messages, and in the evidence ZIP.

---

## 7. Creative uses of AI

Beyond writing code, I used AI in these ways to solve problems:

- **As a rubric auditor:** I gave it the assignment and my files and asked it to grade my site like an instructor would. This produced a prioritised to-do list.
- **As a consistency checker:** it compared my documentation with my code and found that the docs described a feature I did not have.
- **Turning my report into visuals:** from my ICS 202 Treasure Chamber report, the AI generated an SVG illustration of the grid, monster danger zone, and A* path, built with a small script so the grid is accurate.
- **As a design reviewer:** it pointed out that two neighbouring sections used the same background, so I placed the new Skills section between them to restore the alternating pattern.
- **Connecting projects:** it noticed that my Route Planner and my Treasure Chamber project both use A*, which I now use as a link between projects in my presentation.

---

## 8. AI use in the presentation

| Part | AI used? | How |
|---|---|---|
| Slides | [TODO] | [TODO] |
| Script / speaker notes | [TODO] | [TODO] |
| Voice-over | [TODO: e.g. "No, my own voice"] | |
| Video editing | [TODO] | |

---

## 9. Usage log

| ID | Tool (model) | Date | Purpose | Files affected | What I changed and how I verified it |
|---|---|---|---|---|---|
| C01 | Claude (Opus 5.5) | 2026-11-28 | Full conversation for Assignment 4: planning, audit, fixes, new content, deployment, documentation | All files below | See the artifacts below |
| A01 | Claude (Opus 5.5) | 2026-11-28 | CSS for form error messages and invalid fields | `css/styles.css` | Used as given. Verified by submitting the empty form and an invalid email in light, dark, and high-contrast modes |
| A02 | Claude (Opus 5.5) | 2026-11-28 | Favicon (SVG) and `<link>` tag | `assets/images/favicon.svg`, `index.html` | [TODO: kept or changed colours/letters]. Verified the icon appears on the tab and the console has no 404 error |
| A03 | Claude (Opus 5.5) | 2026-11-28 | Reorganised `styles.css` by page section; merged duplicate rules | `css/styles.css` | Checked every feature in both themes and at phone width to confirm nothing changed visually |
| A04 | Claude (Opus 5.5) | 2026-11-28 | Cleaned `script.js`; `currentSettings` fix for accessibility settings | `js/script.js` | Turned on high contrast and narrow width, moved the text slider (settings kept), reloaded (settings remembered), clicked Reset |
| A05 | Claude (Opus 5.5) | 2026-11-28 | Skills section styles | `css/styles.css` | Checked the cards at desktop, tablet, and phone widths |
| A06 | Claude (Opus 5.5) | 2026-11-28 | Grad Path illustration | `assets/images/project-grad-path.svg` | Used as given. Checked it loads on the live site |
| A07 | Claude (Opus 5.5) | 2026-11-28 | Skills section, Grad Path card and pop-up, updated navigation | `index.html` | [TODO: what you rewrote]. Tested all 6 nav links and the new pop-up |
| A08 | Claude (Opus 5.5) | 2026-11-28 | Treasure Chamber illustration (generated from my ICS 202 project) | `assets/images/project-treasure-chamber.svg` | Used as given. Checked it loads on the live site |
| A09 | Claude (Opus 5.5) | 2026-11-28 | Treasure Chamber card and pop-up, drafted from my ICS 202 report | `index.html` | [TODO: what you rewrote]. Tested the pop-up and the filter (2 ongoing / 2 completed) |
| A10 | Claude (Opus 5.5) | 2026-11-28 | README draft | `README.md` | Filled in my Lighthouse scores and test results; [TODO: other edits] |
| A11 | Claude (Opus 5.5) | 2026-11-28 | Technical documentation draft | `docs/technical-documentation.md` | Checked every function/variable name against `script.js`; filled in the test checklist; [TODO: other edits] |
| A12 | Claude (Opus 5.5) | 2026-11-28 | Structure and draft of this AI usage report | `docs/ai-usage-report.md` | Completed the TODO parts with my own experience; [TODO: other edits] |

---

## 10. Evidence

The AI Evidence ZIP (`202360550-LeenAlhelal-assignment4-ai-evidence.zip`) is submitted on Blackboard, **not** in this repository. It contains:

```
202360550-LeenAlhelal-assignment4-ai-evidence/
├── conversations/
│   └── C01-claude-assignment4.pdf      ← complete, unedited conversation
└── artifacts/
    ├── A01-field-error-css.css
    ├── A02-favicon.svg
    ├── A03-styles-reorganized.css
    ├── A04-script-cleaned.js
    ├── A05-styles-skills.css
    ├── A06-project-grad-path.svg
    ├── A07-index-skills-gradpath.html
    ├── A08-project-treasure-chamber.svg
    ├── A09-index-treasure.html
    ├── A10-readme-draft.md
    ├── A11-technical-doc-draft.md
    └── A12-ai-usage-report-draft.md
```

Each artifact is the AI's version **before** my edits. Comparing it with the file in the repository shows what I changed.

Commits containing AI-assisted work end with:
```
Assisted-by: Claude (Opus 5.5)
```

---

## 11. Declaration

> I declare that this report and the attached evidence document all of my AI use in this assignment, with complete and unedited conversations, and that I understand and can explain all the code I submitted. I understand that undeclared AI use or a false declaration will be treated as plagiarism according to KFUPM regulations.

**Name:** Leen Alhelal
**Student ID:** 202360550
**Date:** [TODO: submission date]