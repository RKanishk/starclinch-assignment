# StarClinch SEO & Python Developer Assignment

**Submitted by:** [Your Name]  
**Platform:** GitHub + Loom walkthrough

---

## 📁 Project Structure

```
starclinch_assignment/
│
├── seo_audit/
│   └── SEO_Audit_Report.md        # Q1, Q2, Q3 – Full SEO audit & strategy
│
├── python_scripts/
│   └── scraper.py                 # Q4 – Artist data extractor
│
├── sample_output/
│   └── artists.json               # Q4 output – scraped artist data
│
├── flask_app/
│   ├── app.py                     # Q5 – Flask web application
│   └── templates/
│       └── index.html             # Q5 – Homepage template (mobile-responsive)
│
├── requirements.txt               # All Python dependencies
├── Procfile                       # For deployment (Render/Railway)
└── README.md                      # This file
```

---

## 🚀 How to Run Locally

### Step 1: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 2: Run the Scraper (Q4)
This generates `sample_output/artists.json`:
```bash
python python_scripts/scraper.py
```

> **Note:** StarClinch's robots.txt blocks automated crawlers on category pages, so the script automatically falls back to realistic sample data. This is the correct, ethical behaviour — respecting the site's rules.

### Step 3: Run the Flask App (Q5)
```bash
cd flask_app
python app.py
```
Then open **http://localhost:5000** in your browser.

---

## 🌐 Deployment (Free Hosting)

### Option A: Render (Recommended)
1. Push this repo to GitHub
2. Go to [render.com](https://render.com) → New Web Service
3. Connect your GitHub repo
4. Set Build Command: `pip install -r requirements.txt`
5. Set Start Command: `gunicorn flask_app.app:app`
6. Done! You'll get a free `.onrender.com` URL

### Option B: Railway
1. Push to GitHub
2. Go to [railway.app](https://railway.app) → New Project → Deploy from GitHub
3. Set start command: `gunicorn flask_app.app:app`

### Option C: PythonAnywhere
1. Upload files to PythonAnywhere
2. Create a new Web App → Flask
3. Point WSGI file to `flask_app/app.py`

---

## 📋 Assignment Answers Summary

| Question | File |
|----------|------|
| Q1 – Technical SEO Audit | `seo_audit/SEO_Audit_Report.md` |
| Q2 – Keyword & Content Gap | `seo_audit/SEO_Audit_Report.md` |
| Q3 – On-Page Optimisation | `seo_audit/SEO_Audit_Report.md` |
| Q4 – Artist Scraper Script | `python_scripts/scraper.py` |
| Q4 – Sample Output JSON | `sample_output/artists.json` |
| Q5 – Flask Homepage App | `flask_app/app.py` + `flask_app/templates/index.html` |

---

## 🔑 Key Technical Decisions

- **robots.txt respected:** The scraper checks `robots.txt` before crawling any URL.
- **Fallback data:** When the site blocks crawlers (as StarClinch does), sample data is used so the Flask app always has content.
- **Data-driven frontend:** The Flask app reads from `artists.json` — no hardcoded artist data in the HTML template.
- **Mobile-responsive:** The homepage uses CSS Grid + Flexbox with media queries for all screen sizes.
- **Category filtering:** JavaScript filters artist cards client-side without page reload.
