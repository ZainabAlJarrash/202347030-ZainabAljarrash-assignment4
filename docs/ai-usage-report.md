# AI Usage Report

## Tools Used and Use Cases

I used one AI tool in this assignment: **Claude (Opus 5.5)**, in a single conversation. I asked it to guide me one step at a time and to wait for my confirmation before moving on. I used it for:

- **Requirements review:** comparing my Assignment 3 portfolio with the Assignment 4 instructions and rubric.
- **Code review and debugging:** finding the repository sorting bug and making GitHub data display safely as plain text.
- **Code generation:** the design gallery, the lightbox, and the favicon.
- **Performance:** resizing and compressing images and preparing my design images for the web.
- **UI/UX suggestions:** three ideas for a creative improvement, from which I chose the design gallery.
- **Deployment and troubleshooting:** GitHub Pages setup and explaining a `favicon.ico` 404 console error.
- **Testing support:** automated checks in a headless browser with simulated GitHub data, and a check of my live website from a signed-out browser.
- **Documentation support:** drafting the README

This portfolio builds on my Assignments 1–3, where I used ChatGPT. That earlier use, including code carried over into this assignment, is declared in those assignments' AI usage reports.

## Benefits and Challenges

### Benefits

- Working in small steps meant I could test each change before moving on.
- Claude explained why each change was needed, which helped me understand problems instead of only fixing them.
- Changes were tested before I received them, so many mistakes were caught early.
- Using AI as a tester, not only as a code generator, was the most useful part. It simulated GitHub API failures that are hard to create on purpose, measured how large images are really displayed to choose their size, and confirmed that my live website worked without signing in.

### Challenges

- **A bug in the GitHub code:** After applying the GitHub changes, the GitHub code was still outside the `DOMContentLoaded` block. Claude helped me find the cause and fix it.
- **Wrong image format:** I asked for a compressed JPG image, but the file I received was a WebP image. I asked again, and Claude provided the JPG inside a ZIP file so it kept its format.
- **Gallery not opening:** After adding the gallery, the designs did not open when selected. I found and fixed this error myself.
- **Simulated testing is not enough:** The automated tests used simulated data, so I still tested the real website myself in several browsers and on my phone.
- **Drafts needed corrections:** Some drafted documentation in the readme did not match what I wanted, so I changed it before accepting it.

## Learning Outcomes

- How to use the HTML `<dialog>` element to build an accessible lightbox that closes with the Esc key and returns keyboard focus.
- Why text from an API should be escaped before it is added to a page with `innerHTML`.
- How to find a bug by comparing what the interface shows with what the code actually does, as in the sorting bug.
- How to choose image dimensions from the size an image is displayed, and how lazy loading reduces the first download.
- Why a GitHub Pages project site shows a `favicon.ico` 404 error, and how to fix it with favicon links.
- How to deploy a static website with GitHub Pages and test it with Lighthouse and in different browsers.
- That AI output must be tested in real conditions, because a passing automated test does not prove that the live website works everywhere.

## Responsible Use and Modifications

- I made the main decisions myself, including choosing the design gallery, the designs to show, and their categories, and I provided the real information for the captions.
- I applied every change myself and tested it with Live Server before committing it.
- I did not accept drafts without review.
- I fixed the gallery error on my own.
- I tested the final website in Chrome and Edge on desktop and in Safari on an iPhone 14, and ran Lighthouse on the live website. The scores were 100, 100, 100, and 100 on desktop, and 98, 100, 100, and 100 on mobile.
- I only documented tests that were actually performed, and I added an `Assisted-by:` line to commits that contain AI-assisted work.
- I understand all the code I submitted and can explain how each feature works.

## Usage Log

| **ID** | **Tool (model)** | **Date** | **Purpose** | **Files affected** | **What you changed and how you verified it** |
| ------ | ---------------- | -------- | ----------- | ------------------ | -------------------------------------------- |
| C01 | Claude (Opus 5.5) | 2026-11-28 | One conversation covering the whole assignment: requirements review, code fixes, design gallery, images, favicon, deployment, testing, and documentation. | All files listed below | I reviewed each step, applied the changes myself, and tested them locally and on the live website before moving on. |
| A01 | Claude (Opus 5.5) | 2026-11-28 | GitHub code update: fixed the first-load sorting bug, added `escapeHTML()`, and moved the code into the `DOMContentLoaded` block. | `js/script.js` | When I applied it, the GitHub code was still outside the `DOMContentLoaded` block, and I fixed this with Claude's help. I tested searching and sorting, and the live website shows repositories in recently updated order. |
| A02 | Claude (Opus 5.5) | 2026-11-28 | Compressed Networking Assistant image, reduced from about 376 KB to about 178 KB. | `assets/images/networking-assistant.jpg` | The first file I received was WebP, so I asked again for a JPG. I replaced the image and checked that it looked the same on the website. |
| A03 | Claude (Opus 5.5) | 2026-11-28 | Web-ready versions of five designs taken from my design PDF. | `assets/images/designs/` | I chose the designs, confirmed that I was allowed to share them, and provided the tool and term for the captions. I checked that every image displayed correctly. |
| A04 | Claude (Opus 5.5) | 2026-11-28 | Design gallery with filters and a lightbox. | `index.html`, `css/styles.css`, `js/script.js` | I added the code, fixed the error that stopped the designs from opening on my own, and tested the filters and lightbox in Chrome, Edge and Safari on an iPhone 14. |
| A05 | Claude (Opus 5.5) | 2026-11-28 | Favicon files and favicon links that fixed the `favicon.ico` 404 console error. | `assets/images/favicon.svg`, `assets/images/favicon.png`, `index.html` | I added the files and links. The icon loads on the live website, and Lighthouse Best Practices scored 100. |
| A06 | Claude (Opus 5.5) | 2026-11-28 | Drafts of the README | `README.md`| I reviewed the README section by section, removed Canva from the technologies used, asked for two ways to access the website, changed the favicon wording, and provided my real test results. |

## Declaration

> I declare that this report and the attached evidence document all of my AI use in this assignment, with complete and unedited conversations, and that I understand and can explain all the code I submitted. I understand that undeclared AI use or a false declaration will be treated as plagiarism according to KFUPM regulations.

**Name:** Zainab Aljarrash  
**Student ID:** 202347030  
**Date:** 2026-11-28