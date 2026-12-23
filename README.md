# Vasanthakumar V — Mechanical Design Engineer Portfolio

A modern, responsive engineering portfolio website for **Vasanthakumar V** (`Mechanical Design Engineer | CAD / CAM / CAE`), built with **React.js (Vite)** on the frontend and a **zero-framework Python Serverless Function** on Vercel for the backend API.

> All resume content is sourced strictly from `Vasanthakumar_V_Resume.pdf`, and the profile image uses the original photograph converted cleanly to WebP (`frontend/public/images/profile.webp`).

---

## Tech Stack

- **Frontend:** React 18, Vite 6, JavaScript (ES Modules), HTML5, CSS3, React Icons
- **Backend:** Python 3.12 (standard library only — no Flask or Django) as a Vercel Serverless Function (`api/index.py`)
- **Deployment:** Vercel + GitHub integration

---

## Project Structure

```text
portfolio/
├── frontend/
│   ├── public/
│   │   ├── images/
│   │   │   └── profile.webp        # Optimized original profile photo
│   │   ├── resume/
│   │   │   └── resume.pdf          # Downloadable resume PDF
│   │   └── favicon.svg             # Custom geometric engineering favicon
│   ├── src/
│   │   ├── components/
│   │   │   ├── Navbar.jsx / .css
│   │   │   ├── Hero.jsx / .css
│   │   │   ├── About.jsx / .css
│   │   │   ├── Skills.jsx / .css
│   │   │   ├── Experience.jsx / .css
│   │   │   ├── Projects.jsx / .css
│   │   │   ├── Education.jsx / .css
│   │   │   ├── Internships.jsx / .css
│   │   │   ├── Certifications.jsx / .css
│   │   │   ├── Contact.jsx / .css
│   │   │   ├── Footer.jsx / .css
│   │   │   ├── Preloader.jsx
│   │   │   └── BackToTop.jsx
│   │   ├── data/
│   │   │   └── portfolioData.js    # Centralized editable resume content
│   │   ├── hooks/
│   │   │   └── useReveal.js        # Scroll-reveal animation hook
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.jsx
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
├── api/
│   └── index.py                    # Vercel Python serverless API handler
├── requirements.txt                # No external Python dependencies required
├── .python-version                 # Python runtime version hint for Vercel (3.12)
├── vercel.json                     # Vercel build, routing, and security headers
├── .gitignore
└── README.md
```

---

## Editing Portfolio Content

All personal information, summary paragraphs, skills, experience entries, project phases, education, internships, certifications, and languages live in one editable file:

- `frontend/src/data/portfolioData.js`

To update your resume PDF or profile photo:
- Replace `frontend/public/resume/resume.pdf`
- Replace `frontend/public/images/profile.webp`

---

## Running Locally

### 1. Start the Frontend
```bash
cd frontend
npm install
npm run dev
```
The React app runs at `http://localhost:5173`. Vite proxies `/api/*` requests to `http://127.0.0.1:8000`.

### 2. Start the Python API (optional, for testing the contact form locally)
In a separate terminal from the project root:
```bash
python api/index.py
```
Available endpoints:
- `GET http://127.0.0.1:8000/api/health`
- `GET http://127.0.0.1:8000/api/info`

The Contact Me form submits directly via WhatsApp (`https://wa.me/919080662078`) with a pre-filled, URL-encoded enquiry message—no SMTP credentials or backend email server are required.

### 3. Production Build Check
```bash
npm --prefix frontend run build
```
Output is written to `frontend/dist`.

---

## Deploying to Vercel via GitHub

### Step 1: Push to GitHub
Make sure `.gitignore` is committed so `node_modules/`, `frontend/dist/`, `venv/`, and `.env*` files are **never** uploaded.

```bash
git init
git add .
git commit -m "Initial portfolio website commit"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo-name>.git
git push -u origin main
```

### Step 2: Import into Vercel
1. Sign in to [vercel.com](https://vercel.com) and click **Add New → Project**.
2. Connect your GitHub account and select your repository.
3. Keep the **Root Directory** as `./` (the repository root — `vercel.json` handles building `frontend/` and routing `/api/*` to `api/index.py`).
4. Leave Framework Preset as **Other** (configured via `vercel.json`):
   - Install Command: `npm --prefix frontend install`
   - Build Command: `npm --prefix frontend run build`
   - Output Directory: `frontend/dist`
5. Click **Deploy**.

### Step 3: Contact Form (WhatsApp Integration)
The **Contact Me** form validates Name, Email, Subject, and Message on the client side, formats the enquiry message, encodes it with `encodeURIComponent()`, and opens WhatsApp directly (`https://wa.me/919080662078`) with the message pre-filled. If a browser blocks popups, a clickable fallback link is shown and the form is preserved. No SMTP environment variables are needed.

---

## Verification Status

Before considering deployment complete:
- Confirm `npm --prefix frontend run build` succeeds without errors.
- Test `/api/health` and `/api/info` after deploying to Vercel.
- Test submitting the Contact Me form to verify WhatsApp opens with the pre-filled message.
- Verify `/images/profile.webp` and `/resume/resume.pdf` load cleanly on the deployed URL.
