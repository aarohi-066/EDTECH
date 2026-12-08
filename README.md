# TEAM EVOLVE – Student Notes & Study Material Sharing Platform

**Tagline:** *Learn Together, Grow Together.*

A modern, responsive EdTech web application built for college students to discover, preview, upload, download, and review Notes, Previous Year Question Papers (PYQs), and Assignments.

## Key Features
- **Modern Dark Gradient UI:** Purple, blue, cyan, and pink glassmorphism theme across mobile, tablet, and desktop.
- **Persistent Student Accounts & Library (`IndexedDB`):** Real student registration/login with hashed passwords (`SHA-256`), profile editing, and persistent PDF/document binary storage.
- **Study Material Hubs:** Dedicated sections for **Notes**, **Previous Year Question Papers (PYQs)**, and **Assignments**.
- **Search & Multi-Filter:** Live filtering by subject, university, course, semester, category, and sorting (recent, downloads, rating).
- **PDF Preview & Real Downloads:** Inline PDF preview via Blob URLs, real file downloads, and student ratings & reviews.
- **Membership Plans:** Free Membership (₹0) and proposed Premium Membership (₹49/month) with transparent early-access waitlist (no simulated payment processing).
- **About TEAM EVOLVE & Contact:** Dedicated About Us page featuring leadership team members, FAQ accordion, and Contact Us form.

## Local Development
Serve the directory with any static HTTP server (e.g. Python):

```bash
python -m http.server 8080
```

Then open `http://localhost:8080`.

## Deploying to Vercel
This repository includes `vercel.json` and requires zero build steps:
1. Push the folder to GitHub or run `vercel` in the project directory.
2. Vercel serves `index.html` and static assets automatically.
