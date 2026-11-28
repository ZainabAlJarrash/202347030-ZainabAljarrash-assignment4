# Zainab Aljarrash – Personal Portfolio

A responsive personal portfolio web application created for SWE363 Assignment 4. It introduces me as a software engineering student and graphic designer, presents my projects and design work, shows live information from my GitHub profile, and provides ways to contact me.

This is the final version of a portfolio I built across four assignments. Assignment 4 brings everything together into a polished, deployed application and adds a filterable design gallery that shows my graphic design work.

**Live website:** <https://zainabaljarrash.github.io/202347030-ZainabAljarrash-assignment4/>

## Features

### Portfolio content

- About Me, Projects, Design Work, GitHub Activity, Skills and Interests, and Contact sections.
- Responsive layout for desktop, tablet, and mobile devices.

### Design gallery (new in Assignment 4)

- Five of my graphic designs created in Canva for the KFUPM Yearbook Committee and the Riwaq event.
- Filter buttons to show all designs, only Yearbook Committee designs, or only Riwaq designs.
- A live message showing how many designs are displayed.
- A lightbox that opens each design in full size with its title, caption, tool, and term.
- The lightbox can be closed with the close button, the Esc key, or a click outside it, and it can be used with the keyboard.

### Interactive features

- Live project search with a result count and a message when nothing matches.
- Live GitHub profile and public repositories loaded from the GitHub REST API.
- Repository search by name or description, with sorting by recently updated, name, or creation date.
- Loading, error, and retry states for the GitHub section.
- Contact form validation with clear error and confirmation messages.
- Light and dark themes, with the selected theme saved in `localStorage`.
- A greeting based on the time of day and an automatic copyright year.

## What Changed in Assignment 4

- Added the Design Work gallery with filters and a lightbox.
- Fixed a bug where repositories first appeared in alphabetical order even though "Recently updated" was selected.
- Made the GitHub section display API text safely as plain text.
- Moved all JavaScript into one organized `DOMContentLoaded` block.
- Compressed the Networking Assistant project image from about 376 KB to about 178 KB.
- Added a favicon, which also removed a `favicon.ico` 404 error from the browser console.
- Deployed the website publicly using GitHub Pages.

## Technologies Used

- **HTML5** for the page structure, including the `<dialog>` element for the lightbox.
- **CSS3** for styling, CSS variables for themes, Grid and Flexbox for layout, media queries for responsive design, and animations.
- **JavaScript** for filtering, searching, sorting, validation, the lightbox, theme storage, and API requests.
- **GitHub REST API** for live profile and repository information.
- **GitHub Pages** for public deployment.
- **Git and GitHub** for version control.
- **Chrome Lighthouse and browser developer tools** for testing.

## Project Structure

```text
202347030-ZainabAljarrash-assignment4/
├── assets/
│   └── images/
│       ├── designs/                  # Five design images shown in the gallery
│       ├── favicon.png               # Browser tab and home-screen icon (PNG)
│       ├── favicon.svg               # Browser tab icon (SVG)
│       ├── networking-assistant.jpg  # Image for the Networking Assistant project
│       └── seraj-project.jpg         # Image for the Seraj project
├── css/
│   └── styles.css                    # Layout, themes, gallery, lightbox, and responsive design
├── docs/
│   ├── ai-usage-report.md            # How AI was used in this assignment
│   └── technical-documentation.md    # How the website works and how it was tested
├── js/
│   └── script.js                     # All interactive features and the GitHub API integration
├── presentation/
│   ├── slides.pdf                    # Presentation slides
│   └── demo-video.mp4                # Recorded video presentation
├── .gitignore                        # Files Git should ignore, including AI evidence
├── index.html                        # Main page structure and content
└── README.md                         # Project overview and user guide
```

## How to Access the Website

### Option 1: Visit the live website

Open the website directly in any modern browser. No download or setup is needed:

<https://zainabaljarrash.github.io/202347030-ZainabAljarrash-assignment4/>

### Option 2: Run it locally

The website is made only of HTML, CSS, and JavaScript, so it does not need any installation, package manager, or backend.

**Requirements**

- A modern web browser such as Chrome, Edge, Firefox, or Safari.
- An internet connection for the live GitHub section.
- Optional: Visual Studio Code with the Live Server extension.

**Steps**

1. Clone the repository:

   ```bash
   git clone https://github.com/ZainabAlJarrash/202347030-ZainabAljarrash-assignment4.git
   ```

   You can also select **Code → Download ZIP** on GitHub and extract the folder.

2. Open the project folder in Visual Studio Code.
3. Right-click `index.html` and select **Open with Live Server**.
4. The website opens in your browser and reloads automatically when you save changes.

If you do not use Live Server, you can open `index.html` directly in a browser.

## Deployment

The website is deployed with GitHub Pages from the `main` branch:

1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select the `main` branch and the `/ (root)` folder, then select **Save**.

Every push to `main` updates the live website automatically after GitHub finishes the deployment.

## How to Use the Website

- **Navigate:** Select a link in the top menu to jump to a section.
- **Search projects:** Type in the **Search my projects** box. The cards update as you type, and a message shows how many projects match.
- **Browse designs:** Select **All**, **Yearbook Committee**, or **Riwaq** to filter the gallery.
- **View a design in full size:** Select a design image, or press **Tab** to reach it and then **Enter**. Close the preview with the **×** button, the **Esc** key, or a click outside the preview.
- **Explore GitHub repositories:** Search by repository name or description, and use the sorting menu to change the order. Select **View Repository** to open a repository on GitHub.
- **If GitHub does not load:** A message explains the problem. Select **Try again** to request the information again.
- **Change the theme:** Select **Dark mode** or **Light mode** in the top-right corner. The website remembers your choice.
- **Try the contact form:** Fill in your name, email, and message, then select **Send message**. The form shows a message for any field that needs correcting.

**Note:** The contact form is a demonstration of validation and feedback. It does not send messages, because the website has no backend.

## Performance and Testing

- Images are compressed and lazy-loaded, so images lower on the page load only when they are needed.
- GitHub data is requested once and then searched and sorted in the browser without extra requests.
- The first visit downloads about 285 KB, and the complete page, including all gallery images, is about 650 KB, not counting the live GitHub data.
- The live website was tested in Chrome and Edge on desktop, and in Safari on an iPhone 14. All features worked in every browser.

Final Chrome Lighthouse results for the live website:

| Category | Desktop | Mobile |
| -------- | ------- | ------ |
| Performance | 100 | 98 |
| Accessibility | 100 | 100 |
| Best Practices | 100 | 100 |
| SEO | 100 | 100 |

The mobile Performance score is slightly lower because Lighthouse simulates a mid-range phone on a slow 4G connection.

Full testing details are in the [technical documentation](docs/technical-documentation.md#testing).

## AI Use

I used **Claude (Opus 5.5)** as my main AI assistant in this assignment. It helped me audit my Assignment 3 code against the Assignment 4 rubric, fix the repository sorting bug, make the GitHub code safer and better organized, compress images, build the design gallery and lightbox, add the favicon, plan the deployment, and draft this documentation. It also tested changes in a headless browser before I applied them and checked the live website from a signed-out browser.

I reviewed every suggestion, applied the changes myself, tested them in my own browser, and corrected problems I found during review. Full details, the Usage Log, and my declaration are in [`docs/ai-usage-report.md`](docs/ai-usage-report.md).

## Documentation

- [Technical Documentation](docs/technical-documentation.md)
- [AI Usage Report](docs/ai-usage-report.md)

## Author

**Zainab Aljarrash** – Software Engineering student, KFUPM

- University email: <s202347030@kfupm.edu.sa>
- LinkedIn: <https://www.linkedin.com/in/zainab-aljarrash/>
- GitHub: <https://github.com/ZainabAlJarrash>