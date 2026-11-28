# Technical Documentation

## Project Overview

This project is a responsive personal portfolio web application built with HTML, CSS, and JavaScript. It presents my software projects and graphic design work, shows live data from my GitHub profile, and provides my contact information.

Assignment 4 is the final version. It keeps the features from Assignments 1–3, fixes issues found during a review against the Assignment 4 rubric, adds a filterable design gallery, improves performance, and deploys the website publicly.

**Live website:** <https://zainabaljarrash.github.io/202347030-ZainabAljarrash-assignment4/>

## Architecture

The website is a static front-end application with no backend or database.

| Part | Responsibility |
| ---- | -------------- |
| `index.html` | Page structure and content |
| `css/styles.css` | Visual design, themes, and responsive layouts |
| `js/script.js` | All interactive behavior and API requests |
| `assets/images/` | Project images, design images, and the favicon |
| GitHub REST API | Live profile and repository data |
| GitHub Pages | Hosts the public website |

When a visitor opens the website, GitHub Pages sends the files to the browser. The script sets up every feature inside one `DOMContentLoaded` listener, requests data from the GitHub API with `fetch()`, and then handles all searching, filtering, sorting, and theme changes in the browser.

## Technologies Used

- **HTML5**, including the `<dialog>` element for the lightbox.
- **CSS3** with variables, Grid, Flexbox, media queries, and animations.
- **JavaScript** with `fetch()`, `async`/`await`, array methods, and `localStorage`.
- **GitHub REST API** for live data.
- **GitHub Pages** for deployment.
- **Git and GitHub** for version control.
- **Chrome Lighthouse and developer tools** for testing.

## HTML Structure

The page uses semantic elements: a `header` with the main `nav`, a `main` element with one `section` per topic, and a `footer`. The sections are Hero, About Me, My Projects, Design Work, My GitHub Activity, Skills and Interests, and Contact Me.

The **Design Work** section contains:

- Three filter buttons with `data-filter` values of `all`, `yearbook`, and `riwaq`.
- A status message that reports how many designs are shown.
- Five `figure` cards, each with a `data-category` value, a button containing the image, and a caption.
- One `dialog` element that is reused as the lightbox for every design.

Design images include `width`, `height`, and `loading="lazy"`. The `head` links to SVG and PNG favicons and an Apple touch icon.

## CSS Design

- **Themes:** CSS variables define the colors. The `dark-theme` class on the `body` changes the variables, so every component supports both themes.
- **Layout:** Cards use CSS Grid, and the navigation, filters, and lightbox header use Flexbox. The gallery has three columns on desktop, two on tablets, and one on phones.
- **Sections:** Neighboring sections alternate between two background colors.
- **Gallery cards:** Thumbnails use `aspect-ratio: 4 / 5` and `object-fit: cover` so all cards are the same size. The `align-top` class shows the top of designs whose title is at the top.
- **Filters:** The selected filter is styled with `[aria-pressed="true"]`, so its look always matches its accessible state.
- **Lightbox:** The dialog is centered with `margin: auto`, because the global `* { margin: 0; }` reset would otherwise place it in the top-left corner. The `::backdrop` darkens the page, and `html:has(.lightbox[open])` stops the page from scrolling behind it.
- **Reduced motion:** Animations are turned off for visitors who request reduced motion.

## JavaScript Features

Every feature is set up inside one `DOMContentLoaded` listener, and each one first checks that its elements exist.

- **Greeting and year:** The current hour selects a morning, afternoon, or evening greeting, and the footer shows the current year.
- **Contact form:** The form checks for a name, a valid email, and a message. Invalid fields get an error message and `aria-invalid`, and focus moves to the first invalid field. Valid input shows a confirmation and clears the form.
- **Project search:** Cards that do not contain the search text are hidden, and the result count updates as the visitor types.
- **Gallery filters:** `filterDesigns()` reads the selected button's `data-filter` value, hides cards from other categories, updates the status message, and sets `aria-pressed` on the selected button only.
- **Lightbox:** `openLightbox()` copies the selected card's image, title, and caption into the dialog and opens it with `showModal()`. It closes with the close button, the Esc key, or a click outside it. The outside-click check also confirms that the click target is the dialog itself, so keyboard-activated buttons do not close it by mistake. When it closes, focus returns to the opened design.
- **GitHub data:** `loadGitHubData()` uses `async` and `await` to request the profile and up to 100 repositories, checking `response.ok` before using each response. The repositories are stored in an array, so searching and sorting do not send new requests.
- **Safe display:** `escapeHTML()` converts characters such as `<` and `>` before API text is added to the page, so repository names and descriptions are always shown as plain text.
- **Search and sorting:** `updateRepositories()` filters by name and description, then sorts by update date, name, or creation date. The first display now calls this function, which fixed a bug where repositories appeared in alphabetical order even though "Recently updated" was selected.
- **Error handling:** `try`, `catch`, and `finally` disable the controls while loading, show an error message and a **Try again** button if a request fails, and enable the controls when the data loads.
- **Theme:** The selected theme is saved in `localStorage` under `portfolio-theme` and restored when the page opens.

## Accessibility

- Form fields have labels, `autocomplete` values, and linked error messages.
- Status and error messages use `aria-live`.
- Gallery filters use `role="group"` and `aria-pressed`.
- Each design opens from a real button with a descriptive `aria-label`.
- The lightbox keeps focus inside, closes with Esc, and returns focus to the opened design.
- All images have alternative text, focus outlines are visible, and reduced motion is respected.

## Performance

- **Image compression:** The Networking Assistant image was resized from 1280 × 1280 to 1000 × 1000 pixels, reducing it from about 376 KB to about 178 KB with no visible loss of quality.
- **Gallery images:** The five design images are between 43 KB and 103 KB each.
- **Lazy loading:** Images load only when the visitor scrolls near them.
- **Page weight:** The first visit downloads about 285 KB in 6 requests. The whole page, including all gallery images, is about 650 KB in 11 requests, not counting the live GitHub data.
- **Fewer requests:** GitHub data is requested once and reused for searching and sorting.

## Deployment

The website is deployed with GitHub Pages from the `main` branch and the repository root. Every push to `main` updates the live website automatically.

On a GitHub Pages project site, the browser's automatic `favicon.ico` request goes to the root of the `github.io` domain instead of the project folder, which caused a 404 console error. Linking the favicon files directly in the HTML fixed it.

## Testing

### Automated checks

Before I applied each change, Claude tested it in a headless Chrome browser using simulated GitHub data. The checks covered sorting, search, safe display of API text, loading errors and retry, the gallery filters and lightbox, keyboard focus, responsive layouts, and console errors. Claude also confirmed that the live website loads publicly in a browser that was not signed in.

### Manual testing

I tested every feature on the live website:

| Browser or device | Result |
| ----------------- | ------ |
| Chrome (desktop) | All features worked |
| Edge (desktop) | All features worked |
| Safari on iPhone 14 | All features worked |

### Lighthouse results

| Category | Desktop | Mobile |
| -------- | ------- | ------ |
| Performance | 100 | 98 |
| Accessibility | 100 | 100 |
| Best Practices | 100 | 100 |
| SEO | 100 | 100 |

The mobile Performance score is slightly lower because Lighthouse simulates a mid-range phone on a slow 4G connection. In Assignment 3, the scores were 99, 100, 96, and 100.

## Known Limitations

- The contact form does not send messages, because the website has no backend.
- The GitHub API allows about 60 unauthenticated requests per hour from each IP address. If the limit is reached, the error message appears until it resets.
- Up to 100 repositories are loaded.
- Adding a design requires editing `index.html`.
- The lightbox needs a modern browser that supports `<dialog>`. In older browsers without `:has()` support, the page behind the lightbox may still scroll.

## Future Improvements

- Previous and next buttons in the lightbox.
- Loading gallery designs from a JSON file.
- Connecting the contact form to a form service.