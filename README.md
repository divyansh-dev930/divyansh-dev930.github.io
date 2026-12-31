# Divyansh Malviya — Portfolio V6

A static, recruiter-focused software engineering portfolio. V6 adds In-Memory Database and Online Coding Judge to the existing four featured projects, preserves nine additional project entries, and shortens the destination URL.

## Final intended portfolio URL

**https://divyansh-dev930.github.io/**

The same URL is already embedded as a clickable header link in the résumé, canonical homepage metadata, and the Copy portfolio link button. It is the GitHub Pages user-site address, not a project-site URL with a repository path. It becomes usable when GitHub Pages is published at that address.

This is a free, predictable option under the existing GitHub username. A custom address such as divyanshmalviya.me requires owning or registering that domain and configuring DNS; this package does not purchase or configure a custom domain.

## Preview on Windows / Chrome / Edge

1. Extract the complete ZIP to a folder.
2. Open `index.html` directly or run `python -m http.server 8000` from the extracted directory; browse to `http://localhost:8000/`.
3. Scroll up and down to see stars falling more quickly, try the Systems filter, search, expand technical details, and open the résumé.
4. View in a narrow browser window or on your phone to check the mobile layout.

## Deploy to GitHub Pages (free)

1. Sign in to GitHub as **divyansh-dev930**.
2. Create a **Public** repository at https://github.com/new with the exact name **divyansh-dev930.github.io**. This exact name is critical: a GitHub Pages user site uses the GitHub username as its root address. If the repository already exists, review its current contents and back them up before replacing the portfolio files.
3. Extract the ZIP. Upload the extracted root contents to that repository's `main` branch (not the ZIP itself, and not an enclosing portfolio folder). Include index.html, styles.css, script.js, the assets/ and blog/ folders, blog.html and .nojekyll. The assets/ folder includes the revised PDF, favicon and licensed local fonts. If the upload UI skips the empty hidden .nojekyll file, create it separately in the root using Add file → Create new file.
4. Commit the files to the main branch.
5. Open **Settings → Pages**. Set the publishing source to **Deploy from a branch**, branch **main**, folder **/(root)**. Save.
6. Wait for the Pages deployment to complete, then select Visit site from the Pages settings. Confirm the actual address is exactly https://divyansh-dev930.github.io/.
7. Open the résumé from the website and click its header portfolio link; confirm it returns to the exact new address.
8. Open each of the five project demo links and repo links in your browser, and test the menu and filters. Then share the new URL with recruiters.

GitHub's official setup guide: https://docs.github.com/en/pages/quickstart

If you choose another host, account or custom domain, the PDF header, canonical URL, preview metadata, and copy-link action need to be updated to match. The old V5 source is unchanged.

## Project links

| Project | Repository | Demo |
|---|---|---|
| Distributed Task Scheduler | https://github.com/divyansh-dev930/distributed-task-scheduler | https://distributed-task-scheduler-d930.divyansh-dev930.workers.dev/ |
| Real-Time Collaborative Code Editor | https://github.com/divyansh-dev930/real-time-code-editor | https://real-time-code-editor-d930.divyansh-dev930.workers.dev/ |
| In-Memory Database | https://github.com/divyansh-dev930/in-memory-database | https://in-memory-database-d930.divyansh-dev930.workers.dev/ |
| Online Coding Judge | https://github.com/divyansh-dev930/online-coding-judge | https://online-coding-judge-d930.divyansh-dev930.workers.dev/ |
| URL Shortener & Analytics Platform | https://github.com/divyansh-dev930/url-shortener_new | https://url-shortener-d930.divyansh-dev930.workers.dev/ |
| Tomato Live | https://github.com/divyansh-dev930/tomato-live | No demo link included |

The portfolio presents the provided project descriptions, outcomes and contest achievements. The in-memory database and online coding judge links are carried from the prior project workflow; their current reachability was not independently confirmed. Conceptual architecture diagrams are illustrations of the described project flows, not screenshots or live monitoring.

## Design and features

- Pure black star canvas with downward motion at rest; scrolling in both directions accelerates the stars. Motion pause, reduced-motion support, light/dark theme controls, and on-demand welcome animation.
- Evidence-first hero, links into the project collection, visual engineering outcome cards, custom architectural flow diagrams, source and demo buttons, project category filters, and text search.
- Six featured projects and nine existing project entries. Preserve attribution for repositories with upstream sources.
- Clickable résumé preview / download, direct contact links, and one-click copy of the email and final portfolio URL.
- New résumé URL: divyansh-dev930.github.io. Same email, achievements, four résumé projects, certificates and project hyperlinks as V5.
- Local typefaces licensed under SIL OFL; optional existing skill icon CDN with local text fallback. No npm, build step, API keys, or paid server.

## Verification

See TEST-RESULTS.md. The public Pages deployment has not yet been performed. Use the checklist before distributing the link.
