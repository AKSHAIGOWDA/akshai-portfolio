# Akshai Narayanappa — Data Engineering Portfolio

Personal portfolio website for **Akshai Narayanappa** (`Data Engineer | GCP | Python | SQL | BigQuery | Apache Airflow | AI/ML`), built as a lightweight, zero-build static web application (`index.html`) alongside downloadable resume PDFs.

---

## Overview

- **Single-File Static Architecture**: Self-contained `index.html` using semantic HTML, custom CSS (`Inter` font), and client-side tab navigation across Home, About, Experience, Projects, and Contact views.
- **Resume Assets**: Includes PDF copies of the resume for direct download/reference.

---

## Folder Structure

```text
akshai-portfolio/
├── index.html               # Complete static portfolio site (HTML/CSS/JS)
├── akshain_resume.pdf       # Resume PDF
├── Akshai_N_Resume 1.pdf    # Resume PDF copy
├── linkdin_prompt.md        # LinkedIn branding & copywriting notes
└── README.md
```

---

## Local Preview

Open `index.html` directly in any browser, or serve locally with Python:

```bash
git clone https://github.com/AKSHAIGOWDA/akshai-portfolio.git
cd akshai-portfolio
python -m http.server 8080
```

Then visit `http://localhost:8080`.

---

## Deployment

### GitHub Pages
1. Go to **Repository Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch** → `main` → `/ (root)`.
3. Your site will be published at `https://akshaigowda.github.io/akshai-portfolio/`.

### Vercel
Import `AKSHAIGOWDA/akshai-portfolio` in Vercel with **Framework Preset: Other** and no build command.

---

## Limitations & Future Improvements

- Replace inline resume PDFs with a single canonical `resume.pdf` filename.
- Add direct links to the 6 Data Engineering & AI portfolio repositories and live GitHub Pages deployment.
