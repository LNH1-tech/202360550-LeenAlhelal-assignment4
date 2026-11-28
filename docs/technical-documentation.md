# Technical Documentation

Portfolio of Leen Alhelal · SWE 363 Assignment 4 (final version)
Plain HTML, CSS, and JavaScript, with no frameworks, libraries, or build step.
**Live site:** https://lnh1-tech.github.io/202360550-LeenAlhelal-assignment4/

---

## Contents

1. [Architecture overview](#1-architecture-overview)
2. [Design system (CSS)](#2-design-system-css)
3. [JavaScript features](#3-javascript-features)
4. [API integration: Open-Meteo](#4-api-integration-open-meteo)
5. [State management](#5-state-management)
6. [Error handling](#6-error-handling)
7. [Performance](#7-performance)
8. [Accessibility](#8-accessibility)
9. [Testing and browser compatibility](#9-testing-and-browser-compatibility)
10. [Deployment](#10-deployment)
11. [Code conventions](#11-code-conventions)
12. [Changes in Assignment 4](#12-changes-in-assignment-4)
13. [Challenges and lessons learned](#13-challenges-and-lessons-learned)
14. [Known limitations and future work](#14-known-limitations-and-future-work)

---

## 1. Architecture overview

The site is a **single static page**. There is no server: GitHub Pages sends the three files to the browser, and all behaviour runs in the browser. The only outside connection is the Open-Meteo weather API.

```mermaid
flowchart LR
    V[Visitor's browser] -->|loads| H[index.html]
    H --> C[css/styles.css]
    H --> J[js/script.js]
    H --> I[assets/images/*.svg]
    J -->|reads / saves settings| L[(localStorage)]
    J -->|fetch, only when the Route Planner pop-up opens| A[Open-Meteo API]
```

### Files

| File | Purpose |
|---|---|
| `index.html` | All content and structure: header and navigation, hero, About, Skills, accessibility panel, Projects, 4 project pop-ups, Contact form, footer |
| `css/styles.css` | All styling, in 14 numbered sections that follow the page from top to bottom |
| `js/script.js` | All behaviour, in 7 numbered sections (one per feature) |
| `assets/images/` | `favicon.svg` and one SVG illustration per project |

### Page structure (`index.html`)

| Section | Element and id | Notes |
|---|---|---|
| Header | `<header class="site-header">` | Sticky. Logo, navigation, theme button |
| Hero | `<section id="home">` | Name, tagline, two call-to-action buttons |
| About | `<section id="about">` | Introduction and interests |
| Skills | `<section id="skills">` | Four skill groups shown as "pill" chips |
| Accessibility panel | `<section id="accessibility-tools">` | `<details>` panel with 4 settings |
| Projects | `<section id="projects">` | Filter, live count, 4 project cards |
| Pop-ups | 4 × `<dialog class="project-dialog">` | One per project |
| Contact | `<section id="contact">` | Form with field-level validation |
| Footer | `<footer class="site-footer">` | Copyright with automatic year |

Semantic elements (`header`, `nav`, `main`, `section`, `article`, `footer`) are used instead of generic `div`s, so the structure is meaningful to browsers, search engines, and screen readers. Every section is labelled with `aria-labelledby` pointing to its heading.

### Load order
`script.js` is loaded at the **end of `<body>`**, so every element already exists when the script runs and the script does not delay the first paint of the page.

---

## 2. Design system (CSS)

### 2.1 Organisation
`styles.css` has a table of contents at the top and is organised by page section:

1. Theme variables → 2. Base styles → 3. Reusable pieces → 4. Header → 5. Hero → 6. About and Skills → 7. Accessibility panel → 8. Projects → 9. Pop-ups → 10. Weather panel → 11. Contact form → 12. Footer → 13. Motion preferences → 14. Responsive design

All media queries are grouped in section 14, so the responsive behaviour can be read in one place.

### 2.2 Theming with CSS custom properties
Every colour is defined **once** as a variable in section 1, and every rule uses `var(--name)`. Switching theme only means changing the variables, not rewriting rules.

| Selector | When it applies |
|---|---|
| `:root` | Default light theme |
| `:root[data-theme="dark"]` | Dark theme (`data-theme` is set on `<html>` by JavaScript) |
| `:root[data-contrast="high"]:not([data-theme="dark"])` | High contrast + light |
| `:root[data-contrast="high"][data-theme="dark"]` | High contrast + dark |

Because theme and contrast are two separate attributes, all **four combinations** work.

Main variable groups:

| Group | Examples |
|---|---|
| Surfaces and text | `--color-bg`, `--color-surface`, `--color-text`, `--color-text-muted`, `--color-border` |
| Accent and focus | `--color-accent`, `--color-accent-hover`, `--color-on-accent`, `--color-focus` |
| Status | `--color-ongoing-*`, `--color-completed-*`, `--color-good`, `--color-caution`, `--color-difficult` |
| Layout | `--radius`, `--max-width`, `--scroll-offset` |
| Reading settings | `--text-scale`, `--reading-line-height` (changed by JavaScript) |

### 2.3 Layout
| Component | Technique |
|---|---|
| Header | Flexbox (`justify-content: space-between`) |
| Project grid | Grid, `repeat(2, 1fr)`, becoming 1 column on mobile |
| Skills and weather tiles | Grid, `repeat(auto-fit, minmax(…, 1fr))`, so the number of columns adapts to the screen automatically |
| Project cards | Flex column with `margin-top: auto` on the button, so all buttons line up at the bottom |
| Headings | `clamp()` font sizes that scale with screen width, within limits |

### 2.4 Responsive breakpoints
| Breakpoint | Changes |
|---|---|
| ≤ 768 px (tablet) | Navigation moves to a second row and wraps; less section padding; larger `--scroll-offset` for the taller header |
| ≤ 600 px (mobile) | Smaller page padding; one project per row; full-width hero buttons; filter label above the menu; less padding in pop-ups and the settings panel |

The viewport `<meta>` tag makes the page scale correctly on phones.

---

## 3. JavaScript features

`script.js` is split into 7 numbered sections. Each feature checks that its elements exist before it adds listeners, so a missing element never stops the rest of the script.

### 3.1 Dark / light mode (section 1)
- `applyTheme(theme)` sets `data-theme` on `<html>` and updates the button text, which describes what the button *will do* ("Switch to light mode").
- `getInitialTheme()` decides the starting theme:
  1. the theme saved in `localStorage` (`portfolio-theme`), if it is valid, otherwise
  2. the device preference, using `matchMedia("(prefers-color-scheme: dark)")`.
- Clicking the button flips the theme and saves it. Saving is wrapped in `try/catch`, so the theme still changes even if storage is blocked.

### 3.2 Contact form validation (section 2)
- The form has `novalidate`, which replaces the browser's pop-up bubbles with clearer custom messages.
- One check function per field returns an error message, or `""` if the value is valid:

| Field | Rules (checked in this order) |
|---|---|
| Name | not empty → at least 2 characters → only letters in any language (`\p{L}`), spaces, `-` and `'` |
| Email | not empty → matches `something@something.xx` (a simple typo check, not full verification) |
| Message | not empty → 10 to 1000 characters after trimming, with the current count shown in the error |

- The `formFields` array pairs each input with its check function, so the same loops handle every field.
- **When fields are checked:**
  - `blur`: when the visitor leaves a field that is not empty
  - `input`: while typing in a field that already has an error, so the error disappears as soon as it is fixed
  - `submit`: every field is checked (`map` makes sure all errors are shown, not just the first), the number of errors is shown, and focus moves to the first invalid field
- `validateField()` writes the error into the `<p>` under the field and sets or removes `aria-invalid="true"`. CSS uses that attribute to give the field a red border.

### 3.3 Footer year (section 3)
`new Date().getFullYear()` fills in the year automatically.

### 3.4 Project filter (section 4)
- Each card has `data-status="ongoing"` or `data-status="completed"`.
- `filterProjects()` sets `card.hidden` on each card and counts the visible ones.
- The count is written to `#project-count` (a live region, so it is announced). `#project-empty` is shown when no cards match.
- Cards use `display: flex`, which would override the `hidden` attribute, so CSS includes `.project-card[hidden] { display: none !important; }`.

### 3.5 Accessibility customisation (section 5)
- Four settings: text size, line spacing, contrast, and content width.
- **`currentSettings`** holds the settings that are currently applied. Every control updates this one object. `localStorage` is only **read once**, when the page loads.
- `applyAccessibilitySettings(settings, announce)`:
  1. **clamps** every value to the allowed range (for example, text size stays between 100 and 150), so invalid saved data can never break the page,
  2. applies the values through CSS variables (`--text-scale`, `--reading-line-height`, `--max-width`) and the `data-contrast` attribute,
  3. updates the controls and the displayed values,
  4. saves the settings and, if `announce` is true, writes a confirmation in the live region.
- **How text size works:** `html { font-size: calc(100% * var(--text-scale)); }`. Because almost every size in the CSS uses `rem`, all text and spacing grow together.
- Sliders apply changes on `input` (instantly while dragging) and announce once on `change` (when released), so screen readers are not flooded with messages.
- `loadAccessibilitySettings()` merges the saved settings over the defaults (`{ ...defaults, ...saved }`), so a missing value falls back to its default.

### 3.6 Project detail pop-ups (section 6)
- Each "Learn more" button has `data-dialog="<id of its pop-up>"`. **One loop** handles all four buttons, so adding a project needs no new JavaScript.
- `dialog.showModal()` opens the native `<dialog>`, which provides for free: a backdrop, focus kept inside the pop-up, **Esc** to close, and focus returned to the button when it closes.
- **Clicking outside closes the pop-up:** all content is inside `.dialog-inner`, so a click whose `event.target` is the `<dialog>` itself can only be on the backdrop.
- Opening the Route Planner pop-up also calls `loadWeather()` (section 4 below).

---

## 4. API integration: Open-Meteo

### 4.1 Why this API

| Requirement | Open-Meteo |
|---|---|
| Free | Yes, for non-commercial use |
| No API key | Yes. Important because this is a public repository with no backend, so any key would be visible to everyone |
| Works from the browser (CORS) | Yes |
| Licence | CC BY 4.0, credited under the weather panel |

I also considered Meteosource, but it requires an API key, which would be exposed in `script.js`.

### 4.2 Request
Built with the URL builder on the official documentation page (open-meteo.com/en/docs). The example below uses Boston's coordinates:

```
https://api.open-meteo.com/v1/forecast
  ?latitude=42.3584&longitude=-71.0598
  &current=temperature_2m,precipitation,weather_code,wind_speed_10m
  &timezone=America%2FNew_York
```

Only the four values the feature uses are requested, which keeps the response small.

### 4.3 Response (fields used)

```json
{
  "current": {
    "time": "2026-11-20T15:30",
    "interval": 900,
    "temperature_2m": 16.9,
    "precipitation": 0,
    "weather_code": 0,
    "wind_speed_10m": 11.7
  }
}
```

| Field | Meaning |
|---|---|
| `temperature_2m` | Air temperature 2 m above the ground (°C) |
| `wind_speed_10m` | Wind speed 10 m above the ground (km/h) |
| `precipitation` | Rain or snow during the last `interval` (900 s = 15 minutes), in mm |
| `weather_code` | WMO weather code (for example, 0 = clear sky, 61 = slight rain) |

### 4.4 Request flow (`loadWeather()`)

```mermaid
flowchart TD
    A[Route Planner pop-up opened] --> B{weatherRequested?}
    B -- yes --> Z[Do nothing: data already shown or loading]
    B -- no --> C[weatherRequested = true]
    C --> D[fetch WEATHER_URL]
    D --> E{response.ok?}
    E -- no --> F[throw Error]
    E -- yes --> G[response.json]
    G --> H[assessWalkingConditions]
    H --> I[Show status + 3 weather tiles]
    D -. network error .-> J[catch]
    F --> J
    J --> K[weatherRequested = false, so the next opening tries again]
    K --> L[Show friendly error message]
```

1. The request runs only when the Route Planner pop-up is opened, **never on page load**, so the API cannot slow down the first view of the page.
2. The `weatherRequested` flag means the API is called **once per visit**. Reopening the pop-up shows the same data without another request. The weather changes slowly, so this avoids unnecessary calls.
3. If the request fails, the flag is reset in `catch`, so the next opening tries again.

### 4.5 Walking-condition rules (`assessWalkingConditions()`)
Rules are checked from the most to the least serious, and the first match wins:

| Order | Condition | Level |
|---|---|---|
| 1 | Freezing drizzle/rain (codes 56, 57, 66, 67), or temperature ≤ 0 °C with precipitation | 🔴 Difficult |
| 2 | Snow (71, 73, 75, 77, 85, 86) | 🔴 Difficult |
| 3 | Thunderstorm (code ≥ 95) | 🔴 Difficult |
| 4 | Drizzle/rain (51–55, 61–65, 80–82) | 🟡 Caution |
| 5 | Wind ≥ 40 km/h | 🟡 Caution |
| 6 | Fog (45, 48) | 🟡 Caution |
| — | Anything else (clear or cloudy, codes 0–3) | 🟢 Good |

The function returns an object (`level`, `icon`, `title`, `message`). `level` becomes a CSS class (`weather-good`, `weather-caution`, `weather-difficult`) that sets the colour of the status box. The status always shows an icon **and** a text title, so it never relies on colour alone.

---

## 5. State management

| State | Where it is stored | Kept after reload? |
|---|---|---|
| Theme (light/dark) | `localStorage` key `portfolio-theme` + `data-theme` on `<html>` | Yes |
| Accessibility settings | `localStorage` key `leen-portfolio-accessibility` + `currentSettings` variable | Yes |
| Weather already requested | `weatherRequested` variable | No (a new visit fetches fresh data) |
| Project filter | Value of the `<select>` + `hidden` on each card | No |
| Form field validity | `aria-invalid` attribute on each input | No |

---

## 6. Error handling

The site is designed so that no single failure breaks the page.

| Possible failure | How it is handled | What the visitor sees |
|---|---|---|
| No internet / API down | `try/catch` around `fetch` | "Sorry, live weather isn't available right now. Please try again later." |
| API returns an HTTP error (404, 500) | `fetch` does not reject on these, so `response.ok` is checked and an error is thrown | Same friendly message |
| Weather request fails once | `weatherRequested` reset in `catch` | Next opening of the pop-up tries again |
| `localStorage` blocked | Every read and write is wrapped in `try/catch` | Settings still apply for this visit; the panel says they "could not be saved" |
| Saved settings are corrupted | `JSON.parse` is inside `try/catch`, and every value is clamped or checked | Defaults are used |
| Invalid form input | Field-level validation | A clear message under the field explaining how to fix it |
| A feature's HTML is missing | Each feature checks its elements exist before adding listeners | The rest of the page still works |

Errors are logged to the console with `console.error` / `console.warn` for debugging, while the visitor only sees friendly text. The weather error was tested by deliberately breaking the API URL.

---

## 7. Performance

### 7.1 Lighthouse results (live site)

| Device | Performance | Accessibility | Best Practices | SEO |
|---|---|---|---|---|
| Mobile | [TODO] | [TODO] | [TODO] | [TODO] |
| Desktop | [TODO] | [TODO] | [TODO] | [TODO] |

![Lighthouse results](lighthouse.png)

### 7.2 Optimisations
- **No frameworks or libraries:** the browser downloads one HTML, one CSS, and one JS file.
- **SVG images:** small vector files that stay sharp at any size.
- **Images have `width` and `height`:** the browser reserves space before they load, which prevents the layout from jumping (Cumulative Layout Shift).
- **`loading="lazy"`** on project images, so images below the fold load only when needed.
- **API called on demand:** only when the Route Planner pop-up opens, and once per visit.
- **Script at the end of `<body>`:** it does not block the page from appearing.
- **No duplicate CSS:** in Assignment 4, repeated `:root` blocks and media queries were merged, and unused files (an old profile image and an IDE file) were removed.

---

## 8. Accessibility

| Feature | Implementation |
|---|---|
| Skip link | "Skip to main content", hidden until it receives keyboard focus |
| Semantic structure | Landmarks (`header`, `nav`, `main`, `footer`); one `h1`, then `h2`/`h3` in order |
| Keyboard focus | `:focus-visible` outline (3 px) in a colour chosen for each theme |
| Live regions | Filter count, settings confirmation, weather panel, and form status use `role="status"` / `aria-live="polite"` |
| Pop-ups | Native `<dialog>` with `showModal()`: focus stays inside, Esc closes, focus returns |
| Forms | Every input has a `<label>`; errors are linked with `aria-describedby`; invalid fields have `aria-invalid` |
| Not colour alone | Status badges and weather status use text (and icons), not just colour |
| Images | Descriptive `alt` text on every project image |
| Adjustable display | Text size, line spacing, high contrast, and content width |
| Motion | `prefers-reduced-motion` turns off smooth scrolling and transitions |
| Language | `<html lang="en">` so screen readers use the correct pronunciation |

---

## 9. Testing and browser compatibility

### 9.1 Browsers and devices

The site uses standard features supported by all current major browsers: `fetch`, `async/await`, `<dialog>`, CSS custom properties, Grid, Flexbox, and Unicode regular expressions (`\p{L}`).

| Browser / device | Result |
|---|---|
| [TODO: e.g. Chrome on macOS] | [TODO] |
| [TODO: e.g. Safari on macOS] | [TODO] |
| [TODO: e.g. Safari on iPhone] | [TODO] |
| [TODO: e.g. Firefox on macOS] | [TODO] |
| Chrome DevTools device mode (phone, tablet, desktop sizes) | [TODO] |

### 9.2 Feature test checklist

| Test | Expected result | Pass? |
|---|---|---|
| Click the theme button, then reload | Theme changes and is remembered | [TODO] |
| Change all 4 accessibility settings, then reload | All settings stay applied | [TODO] |
| Turn on high contrast in both light and dark mode | Colours change in both modes | [TODO] |
| Click Reset settings | Everything returns to the defaults | [TODO] |
| Filter: Ongoing / Completed / All | Shows 2 / 2 / 4 projects and the count updates | [TODO] |
| Open each of the 4 pop-ups; close with Esc, ✕, and a click outside | Opens and closes correctly | [TODO] |
| Open the Route Planner pop-up | Weather status and 3 tiles appear | [TODO] |
| Break the API URL on purpose | Friendly error message, no crash | [TODO] |
| Submit the empty form | 3 errors shown, focus on Name | [TODO] |
| Enter an invalid email, then fix it | Error appears, then disappears while typing | [TODO] |
| Submit a valid form | Thank-you message, fields cleared | [TODO] |
| Navigate the whole page with the keyboard only | Every control reachable, focus always visible | [TODO] |
| Check DevTools → Console on the live site | No errors | [TODO] |
| Click every navigation link | Each jumps to the right section, heading not hidden behind the header | [TODO] |

---

## 10. Deployment

The site is hosted on **GitHub Pages** from the `main` branch, root folder (`Settings → Pages → Deploy from a branch → main / (root)`). Every push to `main` automatically rebuilds the live site within about a minute.

All file paths are **relative** (for example, `css/styles.css`), so the same files work both when opened locally and on GitHub Pages, where the site lives in a sub-folder (`/202360550-LeenAlhelal-assignment4/`). File names are all lowercase, because GitHub Pages is case-sensitive.

---

## 11. Code conventions

| Area | Convention |
|---|---|
| Indentation | 4 spaces in all files |
| CSS class names | Lowercase with hyphens (`project-card`, `weather-status`) |
| JavaScript names | `camelCase` for variables and functions (`loadWeather`); `UPPER_CASE` for fixed values (`WEATHER_URL`, `MESSAGE_MIN_LENGTH`) |
| Strings | Double quotes; template literals for text with values in it |
| Comments | Each file starts with a table of contents; each section has a header comment; comments explain *why*, not just *what* |
| Git | One commit per change, with a clear message; AI-assisted commits end with `Assisted-by: Claude (Opus 5.5)` |
| Ignored files | `.gitignore` excludes `.idea/`, `*.iml`, `.DS_Store`, and the AI evidence folder/ZIP |

---

## 12. Changes in Assignment 4

| Change | Why |
|---|---|
| Added **Skills** section | Show all the technologies learned in one place |
| Added **Grad Path** and **Treasure Chamber Pathfinder** projects with pop-ups and illustrations | A fuller portfolio that also shows team work, React, and algorithms |
| Added **Skills** and **Accessibility** to the navigation | The accessibility panel is a key feature, so it should be easy to reach |
| Filled in the Route Planner pop-up content | It still had placeholder text |
| Added styling for form errors (`.field-error`, `[aria-invalid]`) | Errors were shown as plain text and invalid fields looked normal |
| Reorganised `styles.css` by page section | It was organised by assignment, with `:root` defined 4 times and 3 separate mobile media queries |
| Reorganised `script.js` and made indentation consistent | Mixed 2- and 4-space indentation; sections were named by assignment |
| Accessibility settings kept in memory (`currentSettings`) | Before, every slider movement re-read `localStorage`; if storage was blocked, other settings were reset |
| Added a favicon | Removes the browser's 404 error for `favicon.ico` and looks more professional |
| Removed an unused image and an IDE file | Clean repository |
| Deployed to GitHub Pages | Publicly accessible site |

---

## 13. Challenges and lessons learned

| Challenge | How it was solved | Lesson |
|---|---|---|
| Content written in Assignment 3 (pop-up text and some weather code) was missing from the final files | Rewrote the content and checked every file against what was actually committed | Commit and push often, and check the version on GitHub, not only the local one |
| The CSS grew assignment by assignment and became hard to follow | Merged everything into one structure ordered like the page | Organise code by feature, not by when it was written |
| Settings could reset when `localStorage` was blocked | Kept one `currentSettings` object in memory | Keep one source of truth for state; use storage only to save it |
| `fetch()` does not fail on HTTP errors | Checked `response.ok` and threw an error manually | Always test the failure path, not just the success path |
| The documentation described a refresh feature that the code did not have | Updated the documentation to match the code | Documentation must be checked against the code, just like tests |

---

## 14. Known limitations and future work

- **Contact form:** it does not send messages because there is no backend. A future version could use a Node.js/Express backend, which must repeat the same validation on the server, since client-side checks can be bypassed.
- **Weather:** only Boston is shown, and the walking rules are a simplified demo, not a safety tool.
- **Interactive A\* demo:** let visitors place walls and monsters on a grid and watch the Treasure Chamber algorithm find a path.
- **Arabic version:** a right-to-left (RTL) Arabic translation of the site.