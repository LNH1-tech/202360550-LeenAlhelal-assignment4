# Leen Alhelal – Personal Portfolio

A responsive, accessible personal portfolio for **Leen Alhelal**, a Software Engineering student at KFUPM who is interested in web development and accessible technology.

The site is built with plain **HTML, CSS, and JavaScript** (no frameworks, no build step). It is the final version of a portfolio developed across four assignments in SWE 363 (Web Engineering and Development).

**🔗 Live site:** https://lnh1-tech.github.io/202360550-LeenAlhelal-assignment4/

![Screenshot of the portfolio home page](docs/screenshot.png)

---

## Table of contents

1. [About the project](#about-the-project)
2. [Features](#features)
3. [Technologies used](#technologies-used)
4. [Project structure](#project-structure)
5. [Getting started (run locally)](#getting-started-run-locally)
6. [User guide](#user-guide)
7. [Browser and device support](#browser-and-device-support)
8. [Performance](#performance)
9. [Documentation](#documentation)
10. [AI tools used (summary)](#ai-tools-used-summary)
11. [Known limitations and future work](#known-limitations-and-future-work)
12. [Credits](#credits)
13. [Author](#author)

---

## About the project

### Objectives
- Present who I am, my skills, and my projects in one professional website that I can keep using after the course.
- Bring together everything I learned in SWE 363: semantic HTML, responsive CSS (Flexbox and Grid), JavaScript and the DOM, working with an external API, accessibility, and deployment.
- Make the portfolio itself an example of accessible design, since accessibility is the main focus of my projects.

### Motivation
My main project is an Accessibility-Aware Route Planner for blind and visually impaired pedestrians. I wanted my portfolio to show the same values: visitors can adjust the text size, spacing, contrast, and width to suit them, everything works with a keyboard and a screen reader, and the live weather demo explains what the weather means for blind pedestrians.

---

## Features

### Personalisation and accessibility
- **Dark / light mode** toggle. The choice is remembered, and the site follows the device setting on the first visit.
- **"Make this page yours" panel:** adjust text size (100–150%), line spacing, high-contrast mode, and content width. Settings are saved on the device.
- **Keyboard and screen-reader support:** skip link, visible focus outline, labelled sections, and status messages that are announced aloud.
- **Reduced motion:** smooth scrolling and colour transitions are turned off for visitors who ask their device to reduce motion.

### Projects
- **Four projects:** Accessibility-Aware Route Planner, Gym Management System, Grad Path, and Treasure Chamber Pathfinder.
- **Status filter:** show all, ongoing, or completed projects. The number of visible projects is announced.
- **Project detail pop-ups:** each "Learn more" button opens a pop-up with more information. It closes with Esc, the ✕ button, or a click outside.

### Live data (external API)
- **Live walking conditions in Boston:** the Route Planner pop-up gets the current weather from the [Open-Meteo API](https://open-meteo.com/) and explains what it means for blind pedestrians (good / use caution / difficult).
- If the weather cannot be loaded, a friendly message is shown instead of an error.

### Contact form
- Validates name, email, and message, with a clear message under each field that explains how to fix it.
- Errors are announced to screen readers, and focus moves to the first field that needs fixing.

### Responsive design
- Layouts for desktop, tablet (≤ 768 px), and mobile (≤ 600 px): the navigation wraps, the project grid becomes one column, and buttons become full width.

---

## Technologies used

| Area | Technology |
|---|---|
| Structure | HTML5 (semantic elements, native `<dialog>`, `<details>`) |
| Styling | CSS3: custom properties (variables), Flexbox, Grid, media queries, `clamp()` |
| Behaviour | Vanilla JavaScript (ES6+): DOM, events, `fetch` with `async/await`, `localStorage` |
| External API | [Open-Meteo](https://open-meteo.com/) weather API (free, no API key) |
| Hosting | GitHub Pages |
| Tools | IntelliJ IDEA, Git and GitHub, Chrome DevTools (Lighthouse), Claude (AI assistant) |

---

## Project structure

```
202360550-LeenAlhelal-assignment4/
├── README.md                        ← this file: overview, setup, user guide
├── index.html                       ← all page content
├── css/
│   └── styles.css                   ← all styles, organised by page section (14 sections)
├── js/
│   └── script.js                    ← all behaviour, organised by feature (7 sections)
├── assets/
│   └── images/                      ← favicon and project illustrations (SVG)
├── docs/
│   ├── ai-usage-report.md           ← full AI usage report, log, and declaration
│   ├── technical-documentation.md   ← how everything works
│   ├── lighthouse.png               ← performance results
│   └── screenshot.png               ← home page screenshot
├── presentation/
│   ├── slides.pdf
│   └── demo-video.mp4
└── .gitignore
```

---

## Getting started (run locally)

### Requirements
- Any modern web browser (Chrome, Safari, Firefox, or Edge).
- [Git](https://git-scm.com/) to clone the repository (or download the ZIP from GitHub instead).
- **No** installation, packages, or build step are needed.

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/LNH1-tech/202360550-LeenAlhelal-assignment4.git
   cd 202360550-LeenAlhelal-assignment4
   ```
   *No Git?* On the GitHub page, click **Code → Download ZIP**, then unzip the folder.

2. **Open the site** using any one of these options:
    - **Simplest:** double-click `index.html` to open it in your default browser.
    - **IntelliJ IDEA / WebStorm:** open the project folder, open `index.html`, and click one of the browser icons in the top-right corner of the editor.
    - **VS Code:** install the *Live Server* extension, right-click `index.html`, and choose **Open with Live Server**.

3. **Internet connection:** needed only for the live weather in the Route Planner pop-up. Everything else works offline.

### Troubleshooting

| Problem | Solution |
|---|---|
| The weather shows "Sorry, live weather isn't available right now" | Check your internet connection, then close and reopen the Route Planner pop-up to try again. |
| Saved theme or settings are not remembered | Your browser may block storage (for example, in some private-browsing modes). The site still works, but settings reset on reload. |
| Changes to the code don't appear | Hard-refresh the page: **Cmd + Shift + R** (Mac) or **Ctrl + Shift + R** (Windows). |

### Deploying your own copy (GitHub Pages)
1. Push the repository to GitHub (it must be public).
2. Go to **Settings → Pages**.
3. Under *Source*, choose **Deploy from a branch**, then select **main** and **/ (root)**, and click **Save**.
4. After about a minute, the site is live at `https://<your-username>.github.io/<repository-name>/`.

---

## User guide

### Moving around the page
- Use the **navigation bar** at the top to jump to Home, About, Skills, Accessibility, Projects, or Contact. It stays visible while you scroll.
- **Keyboard users:** press **Tab** once after the page loads to show the **"Skip to main content"** link, then press **Enter** to skip the menu. Every button and link shows a clear outline when it has keyboard focus.

### Switching between dark and light mode
1. Click **"Switch to dark mode"** (or **"Switch to light mode"**) in the top-right corner.
2. Your choice is saved, so the site opens in the same mode next time.

### Making the page easier to read
1. Scroll to **"Make this page yours"** (or click **Accessibility** in the menu).
2. Click **"Customize page appearance"** to open the panel.
3. Adjust any of these settings. Changes apply immediately:
    - **Text size:** drag the slider (100% to 150%).
    - **Line spacing:** drag the slider (1.4 to 2.2).
    - **Contrast:** choose *High contrast* for black-and-white colours with stronger borders. Works in both dark and light mode.
    - **Content width:** choose *Narrow* for shorter lines of text.
4. Your settings are saved on this device. Click **Reset settings** to go back to the defaults.

### Exploring projects
1. Go to **Projects**.
2. Use **"Filter projects by status"** to show *All*, *Ongoing*, or *Completed* projects. The text below the menu shows how many projects are visible.
3. Click **Learn more** on any project to open its details.
4. Close the pop-up by pressing **Esc**, clicking **✕**, or clicking the dark area outside it.

### Checking live walking conditions
1. Click **Learn more** on the **Accessibility-Aware Route Planner**.
2. Scroll to **"Live demo: walking conditions in Boston"**.
3. You will see:
    - a **status** (🟢 Good conditions, 🟡 Use caution, or 🔴 Difficult conditions) with an explanation for blind pedestrians, and
    - the current **temperature**, **wind speed**, and **precipitation**.

### Sending a message
1. Go to **Contact** and fill in your **name**, **email**, and **message** (10–1000 characters).
2. Click **Send message**.
3. If something needs fixing, a red message appears under that field explaining what to change, and the cursor moves to it. The message disappears as soon as you fix the field.
4. When everything is valid, a thank-you message appears.

> **Note:** this is a demo form. The site has no server, so messages are not actually sent.

---

## Browser and device support

The site uses standard features supported by all current major browsers (`fetch`, `async/await`, `<dialog>`, CSS variables, Grid and Flexbox).

| Browser / device | Result |
|---|---|
| [TODO: e.g. Chrome on macOS] | [TODO: ✅ All features work] |
| [TODO: e.g. Safari on macOS] | [TODO] |
| [TODO: e.g. Safari on iPhone] | [TODO] |
| [TODO: e.g. Firefox on macOS] | [TODO] |

Responsive layouts were also checked in Chrome DevTools device mode (phone, tablet, and desktop sizes).

---

## Performance

Lighthouse results for the live site (Chrome DevTools):

| Device | Performance | Accessibility | Best Practices | SEO |
|---|---|---|---|---|
| Mobile | [TODO] | [TODO] | [TODO] | [TODO] |
| Desktop | [TODO] | [TODO] | [TODO] | [TODO] |

Main reasons the site is fast: no frameworks, one CSS and one JS file, small SVG images with lazy loading, and the weather API is only called when its pop-up is opened. Details are in the [technical documentation](docs/technical-documentation.md#7-performance).

---

## Documentation

| Document | Contents |
|---|---|
| [Technical documentation](docs/technical-documentation.md) | Architecture, how every feature works, API details, error handling, testing, performance, and accessibility |
| [AI usage report](docs/ai-usage-report.md) | AI tools used, benefits and challenges, learning outcomes, usage log, and declaration |
| [Presentation slides](presentation/slides.pdf) | Slides used in the video presentation |
| [Demo video](presentation/demo-video.mp4) | 5–7 minute video presentation and live demo |

---

## AI tools used (summary)

I used **Claude (Opus 5.5)** as a tutor and coding assistant during this assignment, mainly to:
- review the site against the assignment rubric and find bugs (for example, missing error styling and outdated text),
- reorganise `styles.css` and `script.js` into clear sections and remove duplicate rules,
- fix a bug where accessibility settings could be reset when browser storage is blocked,
- create the illustrations for the two new projects and draft their descriptions,
- plan and draft this documentation.

I reviewed and tested every change, rewrote the project descriptions in my own words, and asked for explanations of any code I did not fully understand. Commits containing AI-assisted work are marked with `Assisted-by: Claude (Opus 5.5)`.

The full details, the usage log, and my declaration are in [`docs/ai-usage-report.md`](docs/ai-usage-report.md).

---

## Known limitations and future work

| Limitation | Planned improvement |
|---|---|
| The contact form does not send messages (no backend). | Connect it to a form service or a Node.js/Express backend, with the same validation on the server. |
| The weather demo only shows Boston. | Let visitors choose a city. |
| The walking-condition rules are a simplified demo, not a safety tool. | Base the rules on research with blind pedestrians. |
| The Treasure Chamber project is described but cannot be tried on the site. | Add an interactive A* demo where visitors place walls and monsters and watch the path being found. |

---

## Credits

- Weather data: [Open-Meteo.com](https://open-meteo.com/), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- All illustrations are original SVG files made for this site.

---

## Author

**Leen Alhelal**
B.S. Software Engineering (minor in Cybersecurity), King Fahd University of Petroleum and Minerals (KFUPM)
Student ID: 202360550