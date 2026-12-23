# Power Electronics — Course Website

A responsive, static course website for **Power Electronics**. It includes:

- Course overview and application areas
- Five course outcomes (CO1–CO5)
- A suggested 12-week teaching schedule
- Textbooks, simulation tools and laboratory learning resources
- Suggested assessment plan totalling 100%
- Editable instructor and department contact details

## Repository files

```text
power-electronics-course/
├── index.html
├── styles.css
├── script.js
├── .nojekyll
└── README.md
```

## Publish with GitHub Pages

1. Create a new GitHub repository, for example `power-electronics-course`.
2. Upload all files and folders from this package to the repository's root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then save.
6. Wait for the deployment to finish. GitHub will show the published Pages URL in the Pages settings.

The homepage is `index.html`; no build process is required.

## Before publishing

- Replace `[Faculty Name]`, `[Department / Institution Name]`, `[official-email@institution.edu]` and `[Days and time]` in `index.html`.
- Check the weekly schedule against the approved syllabus and academic calendar.
- The assessment percentages (15%, 10%, 25%, 20%, 30%) are suggested values from the course-page content. Confirm them against the approved institutional scheme before use.
- Add or replace course-specific notes, laboratory sheets and learning-management-system links as appropriate.

## Local preview

Open `index.html` in a modern web browser. The website uses plain HTML, CSS and JavaScript and does not require installation or a package manager.

## Customisation

- Edit content and sections in `index.html`.
- Change colours, layout and typography in `styles.css`.
- Mobile navigation and footer year are handled in `script.js`.

## Content note

This repository is a teaching-site template. Verify course details, prescribed references, assessment rules and contact information before official academic use.


## Language selection (English / Marathi)

The navigation bar includes an **English / मराठी** language selector. Choosing Marathi translates the main course content, outcomes, weekly schedule, learning resources, assessment labels and contact section. The selected language is saved in the browser for the next visit. English is the default for first-time visitors. To edit Marathi wording, update the `mr` translation object in `script.js`. Technical abbreviations and textbook titles are retained where appropriate.
