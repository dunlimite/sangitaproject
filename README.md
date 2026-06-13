# 🧬 Biotechnology Student Portfolio — SVIMS 2026

A personal portfolio website for a B.Sc. Biotechnology student at
**Swami Vivekananda Institute of Modern Science**, Kolkata.

---

## 📁 Folder & File Structure

```
portfolio/
│
├── index.html              ← Home Page
├── about.html              ← About Me Page
├── achievements.html       ← Achievements & Certifications Page
├── contact.html            ← Contact Page
│
├── css/
│   └── style.css           ← Single external stylesheet (all pages link here)
│
├── images/                 ← Place certificate/photo images here
│   ├── cert_lab_internship.jpg
│   ├── cert_nptel.jpg
│   ├── cert_msoffice.jpg
│   ├── cert_clinical_internship.jpg
│   ├── cert_bioinformatics.jpg
│   └── madhyamik_marksheet.jpg
│
└── assets/                 ← Other assets (fonts, icons, documents, PDFs)
    └── (add your CV PDF here, e.g. resume.pdf)
```

---

## 🌐 Pages Overview

| Page | File | Description |
|------|------|-------------|
| Home | `index.html` | Hero introduction, skills snapshot, CTA |
| About | `about.html` | Personal bio, education timeline, skills deep-dive, college info |
| Achievements | `achievements.html` | Certifications & internships with modal viewer |
| Contact | `contact.html` | Contact form + location info |

---

## 🖼 Adding Your Certificate Images

1. Place your certificate image files inside the `images/` folder.
2. Name them exactly as listed in the table above (or update the `achievements.js` data in `achievements.html`).
3. When a user clicks "View Certificate", the modal will automatically display your real image.

### Supported formats: `.jpg`, `.jpeg`, `.png`, `.webp`

---

## 🎨 Design System

- **Display Font:** Playfair Display (serif) — for headings and hero text
- **Body Font:** DM Sans — for all body copy and UI elements
- **Mono Font:** DM Mono — for labels, dates, and codes

| Token | Hex | Use |
|-------|-----|-----|
| `--bio-deep` | `#0d2b1f` | Dark backgrounds, hero |
| `--bio-teal` | `#1a6b55` | Primary brand colour |
| `--bio-mint` | `#3cb88a` | Accents, CTAs, highlights |
| `--bio-gold` | `#c8a84b` | Special accents |
| `--bio-cream` | `#f5f0e8` | Light page sections |

---

## 🧪 Student Details

- **Name:** (Add your name)
- **College:** Swami Vivekananda Institute of Modern Science (SVIMS)
- **Department:** B.Sc. in Biotechnology
- **Batch:** 2023 – 2027
- **Current Semester:** 6th (2026)
- **Secondary School:** United Missionary Girls High School
- **Madhyamik Score:** 87% · Grade A+ · 2021

---

## ✅ Features

- Semantic HTML5 throughout
- External CSS via single stylesheet
- Responsive (mobile-friendly)
- Achievement filter tabs (All / Certifications / Internships / Academic)
- Certificate modal viewer — click "View Certificate" on any card
- Accessible ARIA labels and keyboard support
- Smooth scroll, CSS animations, hover interactions

---

*Built as part of Web Development coursework · 2026*
