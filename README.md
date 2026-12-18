# Student Project Gallery: Beyond the Classroom
 
A public, university-themed gallery that showcases student capstones, research and course projects from across the **University of St. Thomas**. Visitors can browse, search and filter projects. Students submit their own work through a simple form, and an admin approves it with one click.
 
**Live site:** https://kristhild.github.io/capstoneStudentProjects/
 
Built by **Team Gallery Gals** (Erica Ganske, Kristina Hildebrandt, Parnian Semsar) for CISC 480 Senior Capstone, Fall 2026.
 
---
 
## Purpose
 
St. Thomas had no single place for students to show their projects. This gallery connects students, faculty, alumni and community partners with the work students have made, and gives students a portfolio-ready page for their projects.
 
## Features
 
- **Home page** with search, department buttons, sorting and project cards that load more on request
- **Search & filters page**: department, level (undergraduate or graduate), semester, project type and community partner
- **Official lists**: all College of Arts and Sciences departments, matching the submission form
- **Project details pop-up** with summary, team, advisor, partner, overview, purpose, process, outcomes, pictures and links
- **Shareable links** for every project and search (for example `index.html?project=gold-leaf-challenge`)
- **Placeholder artwork** when a project has no picture
- **Submission form + automation**: approved projects appear on the site automatically
- **Responsive** on phones, tablets and large screens
 
## Tech stack
 
- HTML, CSS and JavaScript, with no framework and no build step
- Hosted on **GitHub Pages**
- Submissions through a **GitHub Issue Form**
- **GitHub Actions** + a Node.js 20 script update the project list
 
## How to access it
 
Open the live site: https://kristhild.github.io/capstoneStudentProjects/
 
### Run it on your computer
 
The site loads data with JavaScript, so open it through a local server (not by double-clicking the file):
 
- **VS Code:** right-click `index.html` → **Open with Live Server**, or
- **Terminal:** in this folder run `python3 -m http.server 8001`, then open http://localhost:8001
 
### Dependencies
 
- **To view or edit the site:** none. Any modern browser and a text editor.
- **For the automation:** Node.js 20, which GitHub Actions installs automatically. No packages to install.
 
## Add, edit or remove a project (no coding)
 
1. A student goes to **Issues → New issue → Add a capstone project** and fills in the form.
2. An admin reviews it and adds the **approved** label.
3. Within a few minutes the project is on the gallery, and the issue gets a confirmation comment.
 
- **Edit:** edit the issue; the gallery updates automatically.
- **Remove:** remove the **approved** label, or close the issue.
- **If something is missing or wrong** (for example, the semester isn't written like "Fall 2026"), the project is skipped and the issue gets a comment listing what to fix. The rest of the gallery is not affected.
 
Students need a free GitHub account to submit, or they can send their answers to the admin, who fills in the form for them.
 
## Setup for a new owner (one time)
 
1. **Settings → Pages:** Deploy from a branch → `main` → `/ (root)`.
2. **Settings → Actions → General → Workflow permissions:** choose **Read and write permissions** and save. Without this, approved projects cannot be saved.
3. To rebuild the gallery by hand: **Actions → Update gallery projects → Run workflow**.
 
### Good to know
 
- The department, level and project type lists are in **two places**: the form (`.github/ISSUE_TEMPLATE/add-project.yml`) and the top of `js/main.js` (`DEPARTMENTS`, `LEVELS`, `TYPES`). Change both together.
- After changing `css/style.css` or `js/main.js`, ask visitors to refresh, or add a version number to the file link in the HTML (for example `style.css?v=2`).
- `data/sample-projects.json` holds placeholder projects. It is empty now and can be deleted.
 
## Project structure
 
```
index.html                    Gallery home: hero, search, department buttons, project cards
search.html                   Search results: search, filters, sort
about.html                    About Capstone page
css/style.css                 Design, colors and fonts
js/main.js                    Reads the data files and builds the pages
data/projects.json            The project list (written by the automation; do not edit by hand)
data/sample-projects.json     Placeholder projects (can be deleted)
images/                       Logo, hero photo and sample pictures
images/projects/              Project pictures (saved by the automation)
.github/ISSUE_TEMPLATE/       The "Add a capstone project" form
.github/workflows/            The automation that updates the gallery
scripts/update-projects.mjs   The script the automation runs
```
 
## Credits
 
Projects and their pictures belong to the student teams named on each project. Photos and logos belong to the University of St. Thomas.