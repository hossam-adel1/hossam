# Hossam Adel — Portfolio

Personal portfolio website of **Hossam Adel — Full Stack .NET Developer** (Fayoum, Egypt).

Plain HTML, CSS and vanilla JavaScript. No framework, no build step, no dependencies.

## Features

- Bilingual: English (default) and Arabic, with full RTL support. Language is saved in `localStorage`.
- Dark and light themes, saved in `localStorage`.
- Cinematic intro (about 2 seconds, with a Skip button). It shows once per browser session (`sessionStorage`).
- A cinematic transition on every section change. It shows the Arabic poem in Arabic mode and its English translation in English mode.
- Expandable/collapsible sidebar with tooltips. On tablets and phones it becomes a drawer.
- Projects grid with category filters and a details dialog for each project.
- Dedicated **My CV** section: a grayscale preview, a zoom view and a download of the original PDF.
- Contact section with copy-to-clipboard and an honest contact form. The site has no backend, so the form opens the visitor's email app.
- Respects `prefers-reduced-motion`, has keyboard navigation and visible focus states.

## Project structure

```
hossam-adel-portfolio/
├── index.html                 # all sections (single-page, one section shown at a time)
├── assets/
│   ├── css/
│   │   ├── style.css          # design tokens, layout, components
│   │   ├── animations.css     # intro, poem transition, motion, reduced-motion rules
│   │   └── responsive.css     # tablet / mobile / drawer
│   ├── js/
│   │   ├── translations.js    # ALL English + Arabic text (incl. the poem)
│   │   ├── theme.js           # dark / light switch
│   │   ├── projects.js        # projects, skills and services data + rendering
│   │   ├── navigation.js      # section routing, poem transitions, sidebar
│   │   └── main.js            # config, language switch, intro, particles, contact
│   ├── images/
│   │   ├── profile.jpg        # ← replace with your real photo
│   │   ├── hero-banner.jpg    # social-share (Open Graph) image
│   │   ├── cv/cv-page-1.jpg   # grayscale CV preview image
│   │   ├── projects/*.jpg     # 8 project covers (1600×900)
│   │   └── project-icons/*.svg
│   └── files/
│       └── Hossam_Adel_CV.pdf # downloaded by the CV buttons
├── README.md
└── .gitignore
```

## Run locally

Opening `index.html` directly works. A local server is closer to GitHub Pages:

```bash
cd hossam-adel-portfolio
python -m http.server 8000
# then open http://localhost:8000
```

Or use the **Live Server** extension in VS Code.

## Publish on GitHub Pages

1. Create a new **public** repository on GitHub named `hossam-adel-portfolio`.
2. Upload the *contents* of this folder (so `index.html` is at the root of the repo):
   - **On the website:** open the repo → **Add file → Upload files** → drag everything in → **Commit changes**.
   - **With Git:**
     ```bash
     cd hossam-adel-portfolio
     git init
     git add .
     git commit -m "Portfolio website"
     git branch -M main
     git remote add origin https://github.com/hossam-adel1/hossam-adel-portfolio.git
     git push -u origin main
     ```
3. In the repo go to **Settings → Pages**. Under **Build and deployment** choose **Deploy from a branch**, pick **main** and **/ (root)**, then click **Save**.
4. After about 1–2 minutes the site is live at
   **https://hossam-adel1.github.io/hossam-adel-portfolio/**
5. Open it and check that the images load, the CV downloads and both languages work.

All paths are relative, so the site works in a sub-folder like this.

## Replacing content

| What | How |
|---|---|
| **Your photo** | Save a square photo (at least 800×800) as `assets/images/profile.jpg`. Replace the file and keep the same name. The hero and sidebar both use it. |
| **CV PDF** | Replace `assets/files/Hossam_Adel_CV.pdf` with your original PDF (same file name). |
| **CV preview** | Export each PDF page as an image and save it as `assets/images/cv/cv-page-1.jpg` (and `cv-page-2.jpg`… if more pages; add a `<figure class="cv-page">` per page in `index.html`). The page shows it in grayscale automatically. |
| **Project covers** | Replace any file in `assets/images/projects/` and keep its file name (16:9, e.g. 1600×900). |
| **Project icons** | Replace any file in `assets/images/project-icons/` and keep its file name. |
| **Project text / links** | Edit the `PROJECTS` list in `assets/js/projects.js`. Set `repo` / `demo` to `null` to hide a button. |
| **Any text** | Edit `assets/js/translations.js` (English in `en`, Arabic in `ar`). |
| **WhatsApp button** | In `assets/js/main.js` set `whatsappUrl` to your verified link, e.g. `https://wa.me/20XXXXXXXXXX`. The button only appears when this is filled in. |

## Contact form

GitHub Pages is static hosting, so the site cannot send emails by itself. The form checks the fields, then opens the visitor's email app with the message addressed to `hossam11@gmail.com`. To receive messages directly, connect a form service such as Formspree or EmailJS and update the submit handler in `main.js`.

## Notes on content accuracy

- Project cover images are illustrative artwork, not application screenshots. The site says so.
- GitHub and Live Demo buttons appear only for repositories and GitHub Pages sites that exist on `github.com/hossam-adel1`.
- HR Management System and Smart Health have no public repository linked.
- Training, education and skills come from the CV. No certificates, employers or clients are claimed.
