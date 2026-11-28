# Abdulaziz Saleh — Personal Portfolio (Assignment 4)

The final version of my personal portfolio for **SWE 363 — Web Engineering & Development** at KFUPM. It brings together everything from Assignments 1–3: a responsive single-page site that presents my projects, experience, education and skills, loads my live GitHub activity, remembers each visitor's preferences, and adds a keyboard-driven **Quick actions** palette. It is built with plain HTML, CSS and JavaScript, with no frameworks and no build step.

**Live site:** <https://abdulaziz20245.github.io/202456880-AbdulazizSaleh-assignment4/>

## Highlights

- **Quick actions palette** (new in A4): press <kbd>Ctrl</kbd> + <kbd>K</kbd> (<kbd>⌘</kbd> + <kbd>K</kbd> on Mac) or <kbd>/</kbd> to jump to any section, filter projects, switch the theme, copy my email or open my resume, all from the keyboard.
- **Working contact form** (new in A4): every field is checked as you type, and **Send** opens your email app with the message already written.
- **Live GitHub section:** profile and repositories from the GitHub API, with language filter, sorting, caching, and a clear message plus **Try again** when something goes wrong.
- **Smart project list:** filter by topic and experience level, search, sort, and reset. Your choices are remembered.
- **Personal touches:** greeting by name, light/dark theme, show/hide sections, visit timer, scroll progress bar, active section in the menu, back-to-top button, copy-email button, custom 404 page and a print-friendly layout.
- **Fast and accessible:** Lighthouse **100** in Performance, Accessibility, Best Practices and SEO on desktop and mobile.

## User guide

| I want to… | How |
|---|---|
| Find something quickly | Press <kbd>Ctrl</kbd> + <kbd>K</kbd> or <kbd>/</kbd>, or tap the 🔍 **Quick actions** button. Type a word such as `projects`, `dark`, `resume` or `cv`, use <kbd>↑</kbd> <kbd>↓</kbd> to choose, and press <kbd>Enter</kbd>. <kbd>Esc</kbd> closes it. |
| Be greeted by name | Type your first name in the box at the top and press **Save**. Use **Not you? Change name** to clear it. |
| Explore projects | Use the topic buttons, the **Experience level** and **Sort by** menus, or the search box. **Reset** goes back to the default view. |
| Browse my GitHub | Scroll to *Latest on GitHub* and use the **Language** and **Sort by** menus. |
| Tidy the page | Press **Hide** / **Show** next to Experience, Education or Skills. |
| Change the colours | Press **Dark** / **Light** in the top bar. The site also follows your system setting the first time. |
| Contact me | Fill in all four fields; **Send Message** turns on when everything is valid and opens your email app. No email app? Press **Copy email**. |
| Print or save as PDF | Use your browser's Print. Navigation and controls are hidden automatically. |

On phones, the section links are under **Menu**, and the 🔍 button opens Quick actions.

## Run locally

**Requirements:** a modern browser (Chrome, Edge, Firefox or Safari). Python 3 or VS Code is optional, for a local server.

1. Clone the repository:

   ```bash
   git clone https://github.com/Abdulaziz20245/202456880-AbdulazizSaleh-assignment4.git
   cd 202456880-AbdulazizSaleh-assignment4
   ```

2. Start a local server (recommended, so it behaves like the live site):

   ```bash
   python -m http.server 8000
   ```

   Then open <http://localhost:8000>. In VS Code you can instead right-click `index.html` and choose **Open with Live Server**. Opening `index.html` directly also works.

3. The GitHub section needs an internet connection. Offline, it shows a friendly message and a **Try again** button, and the rest of the site still works.

**Reset everything the site remembers:** clear this site's data in your browser, or run `localStorage.clear()` in the developer console.

### Deploy (GitHub Pages)

1. On GitHub, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and press **Save**.
3. After about a minute, the site is live at `https://<username>.github.io/<repository>/`.

No build step is needed. `404.html` is picked up by GitHub Pages automatically.

## Project structure

```
202456880-AbdulazizSaleh-assignment4/
├── README.md
├── index.html                  Page content and structure
├── 404.html                    "Page not found" page for GitHub Pages
├── css/
│   └── styles.css              Design tokens, layout, components, dark theme, print
├── js/
│   └── script.js               All interactivity, one commented block per feature
├── assets/
│   ├── documents/My_Resume.pdf
│   └── images/                 Portrait, project images (compressed), favicon
├── docs/
│   ├── ai-usage-report.md
│   └── technical-documentation.md
├── presentation/
│   ├── slides.pdf
│   └── demo-video.mp4
└── .gitignore
```

## Technologies

- **HTML5:** semantic sections, native `<dialog>`, ARIA for menus, toggles, live regions and the palette combobox.
- **CSS3:** custom properties for light/dark themes, Grid and Flexbox, `clamp()` typography, media queries at 800, 650 and 400 px, `prefers-reduced-motion` and print styles.
- **JavaScript (ES2020+):** `fetch` with `AbortController`, `IntersectionObserver`, Clipboard API, `localStorage` / `sessionStorage`, `requestAnimationFrame`.
- **API:** GitHub REST API (no key needed).
- **Tooling:** Git and GitHub, Prettier for formatting, Lighthouse and Playwright for testing.

## Performance and testing

| Lighthouse 12 | Desktop | Mobile |
|---|---|---|
| Performance | 100 | 100 |
| Accessibility | 100 | 100 |
| Best Practices | 100 | 100 |
| SEO | 100 | 100 |
| Largest Contentful Paint | 0.4 s | 1.8 s |

Total page weight is 337 KiB (it was 10.8 MB in Assignment 2, before the images were compressed). Automated tests in Chromium covered desktop (1280 px) and mobile (375 px) widths with no console errors and no horizontal scrolling. Firefox was also tested by hand. The code only uses features supported by current Chrome, Edge, Firefox and Safari, and falls back gracefully when `IntersectionObserver` or the Clipboard API is missing.

## AI use (summary)

I used **Claude Code** (Anthropic, Claude Opus 5.5) to plan and write the Assignment 3 and 4 features, compress images, run automated browser and Lighthouse tests, draft the documentation, and prepare the presentation slides and talk outline. I also used **ChatGPT** to review the requirements and help word parts of the AI usage report. I reviewed and tested the results. The full log, my changes and the declaration are in [`docs/ai-usage-report.md`](docs/ai-usage-report.md). Commits with AI-assisted code carry an `Assisted-by:` line.

## Documentation

- [Technical documentation](docs/technical-documentation.md): architecture, how each feature works, state, performance and testing.
- [AI usage report](docs/ai-usage-report.md)
- [Presentation slides](presentation/slides.pdf)
