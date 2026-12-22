# Geralane Ariño — Portfolio Website

A responsive, zero-dependency editorial portfolio website for **Geralane Ariño** (BS Entrepreneurship graduate with Academic Distinction from Pampanga State University; Growth Specialist, AI UGC & Social Media Marketer, and Business Operations coordinator based in Palihan, Hermosa, Bataan, Philippines).

Built with semantic HTML5, responsive CSS, vanilla JavaScript, and WCAG AA-conscious contrast so it runs directly on GitHub Pages without any build step.

## Live GitHub Pages URL

- Live URL: `https://lanearino96-cpu.github.io/geralane-portfolio/`
- Repository: `https://github.com/lanearino96-cpu/geralane-portfolio`

## Repository Structure

```text
geralane-portfolio/
├── index.html
├── README.md
└── assets/
    ├── Geralane-Arino-Resume.pdf
    └── images/
        ├── geralane-hero.jpg
        └── campaign-samples/
            └── .gitkeep
```

## Features Included

- **Hero & Portrait Framing**: Features `assets/images/geralane-hero.jpg` with `object-fit: cover; object-position: top center;`, clean editorial framing, and primary CTAs (*Book a Discovery Call*, *Explore Case Studies*, *Download Resume*, and *Copy Email*).
- **Verified Metrics Strip**: Highlights abandoned-checkout recovery calls (up to 1,200), managed social posts (40+), monthly prospect interactions (150+), and student business operations internship hours (320 hrs).
- **Filterable Work & Case Studies**: Keyboard-accessible category filters (`All`, `Growth & Outreach`, `AI UGC & Social`, `Operations`) with live result count announcements.
- **Experience, Credentials & Skills**: Full resume timeline, academic honors, BSP-partnered seminars, AI UGC Editor Associate Certification, and categorized core skills.
- **Print / Save-as-PDF Resume**: Header action (`Print / Save PDF`) paired with `@media print` styling for clean PDF export.
- **Inquiry Form**: Supports Formspree (`data-endpoint` attribute on `#inquiry-form`), Netlify Forms (`data-netlify="true"`), and automatic `mailto:lanearino96@gmail.com` fallback when no endpoint is set.

## Asset & Form Configuration Notes

- **Portrait Image**: Replace `assets/images/geralane-hero.jpg` with another high-resolution portrait if desired (keep the filename or update the `src` in `index.html`).
- **Campaign Sample Previews**: Add optional compressed `1080x1080` square campaign images inside `assets/images/campaign-samples/` and reference only verified project details when adding preview cards.
- **Resume PDF**: Replace `assets/Geralane-Arino-Resume.pdf` whenever your CV is updated.
- **Contact Form Endpoint**: To enable direct form submissions on GitHub Pages without opening the visitor's email app, create a free form at [Formspree](https://formspree.io/) and paste your form URL into `data-endpoint="https://formspree.io/f/your-form-id"` on `#inquiry-form` in `index.html`.

## Deploying to GitHub Pages

1. Initialize Git (if not already initialized) and push to your GitHub repository (`geralane-portfolio` or `<your-github-username>.github.io`):

   ```bash
   git init
   git branch -M main
   git add .
   git commit -m "Build editorial portfolio website for Geralane Arino"
   git remote add origin https://github.com/lanearino96-cpu/geralane-portfolio.git
   git push -u origin main
   ```

2. On GitHub, open **Settings → Pages**.
3. Under **Build and deployment → Source**, select **Deploy from a branch**.
4. Choose **`main`** and **`/ (root)`**, then click **Save**.
5. Wait 1–2 minutes for GitHub Pages to publish your live URL.
