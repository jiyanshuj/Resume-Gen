# NextStep CV — Resume Atelier

A modern resume builder built with React and Vite. It lets users choose from multiple professional resume templates, fill in their details, live-preview the result, and export the final resume as a PDF using the browser print flow.

This project is currently a frontend-only app with local autosave in the browser, no backend service, and no database requirement.

---

## Overview

NextStep CV is designed to make resume writing faster and cleaner. Instead of manually formatting a CV, users can:

- choose a resume template from a gallery of polished layouts
- fill personal, experience, project, education, skill, and achievement fields
- see the resume update in real time
- print or save the final result as a PDF
- keep progress saved locally in the browser

The interface is intentionally minimal and aesthetic, with motion-based transitions, a hero template selector, and a responsive builder workflow.

---

## Key Features

- 5 resume template styles with live preview
- Responsive builder form for personal info, experience, projects, skills, and education
- Auto-save using browser localStorage
- Clear all data option
- PDF export via browser print
- Modern dark premium UI with animated transitions
- No signup required
- Works entirely on the frontend

---

## Tech Stack

### Frontend
- React 19
- Vite
- Tailwind CSS
- Motion (animation library)
- Three.js (background/visual effects)

### Project structure
- `src/App.jsx` — app shell and theme switching
- `src/component/hero.jsx` — landing template selector
- `src/component/form.jsx` — resume form builder + autosave + PDF export
- `src/component/ResumeTemplates.jsx` — template rendering for live preview
- `src/data/templates.js` — template metadata and styles
- `public/templates/` — resume template image previews

---

## Current Project Structure

```bash
Resume Gen/
├── index.html
├── package.json
├── vite.config.js
├── postcss.config.js
├── tailwind.config.js
├── README.md
├── images/
│   ├── 01-hero-section.png
│   ├── 02-resume-form-basic-info.png
│   ├── 03-projects-section.png
│   ├── 04-education-section.png
│   ├── 05-work-experience-certifications.png
│   ├── 06-skills-section.png
│   └── resume.png
├── public/
│   └── templates/
│       ├── 1st resume.png
│       ├── 2st resume.png
│       ├── 3rd resume.png
│       ├── 4rd resume.png
│       └── 5th resume.png
├── src/
│   ├── App.css
│   ├── App.jsx
│   ├── index.css
│   ├── main.jsx
│   ├── assets/
│   └── component/
│       ├── form.jsx
│       ├── hero.jsx
│       └── ResumeTemplates.jsx
└── src/data/
    └── templates.js
```

---

## Template Gallery

The app includes five template styles:

1. Classic
2. Minimal
3. Modern
4. Sidebar
5. Academic

### Template preview images

![Hero section](./images/01-hero-section.png)

![Resume form](./images/02-resume-form-basic-info.png)

![Projects section](./images/03-projects-section.png)

![Education section](./images/04-education-section.png)

![Experience and certifications section](./images/05-work-experience-certifications.png)

![Skills section](./images/06-skills-section.png)

![Final resume preview](./images/resume.png)

---

## How the App Works

1. User selects a resume theme from the landing section.
2. User fills in personal and professional information in the builder form.
3. Experience, projects, education, skills, and achievements can be added dynamically.
4. The right-side live preview updates instantly.
5. The user prints the page and saves it as a PDF or uses the browser’s print dialog.
6. Data is saved automatically in the browser using localStorage.

This approach keeps the app lightweight and easy to use without any server setup.

---

## Installation and Setup

### Prerequisites
- Node.js 18 or newer
- npm

### Install dependencies

```bash
npm install
```

### Run locally

```bash
npm run dev
```

This will start the Vite development server. Open the local URL shown in the terminal to view the app.

### Production build

```bash
npm run build
```

### Preview production build

```bash
npm run preview
```

### Linting

```bash
npm run lint
```

---

## Features in the Current Code

The current implementation includes the following behavior:

- template switching with color themes and animated background effects
- keyboard navigation for template selection
- form sections for:
  - full name and title
  - contact details
  - summary
  - experience entries
  - project entries
  - education entries
  - skills and achievements
- live resume preview on the right panel
- print-to-PDF functionality with clean A4 print styling
- autosave to local browser storage
- clear all data confirmation

---

## Notes

### Browser-only app
This repository does not currently include:
- Flask backend
- PostgreSQL database
- authentication system
- Gemini or AI resume evaluation API
- document generation server

The current app is a frontend resume generator that works entirely in the browser.

### Data persistence
User entries are stored in `localStorage` under a project key, so the form remains available after refresh in the same browser.

---

## Deployment

This project is easy to deploy as a static frontend app on platforms such as:

- Vercel
- Netlify
- GitHub Pages

### Example deployment command

```bash
npm run build
```

Then deploy the generated `dist` folder to your hosting provider.

---

## Customization Ideas

- add more resume templates
- add dark/light theme toggle
- support custom fonts
- support JSON import/export for resumes
- add cover letter generation
- add downloadable DOCX/PDF export with a backend service

---

## License

This project is open for personal and educational use. Add your own licensing terms if you want to distribute it publicly.

---

## Contact

If you want to continue improving this project, you can update the design, add new templates, or connect a backend export feature next.

**Project:** NextStep CV
**Built with:** React + Vite + Tailwind CSS

---

Last updated: October 2026