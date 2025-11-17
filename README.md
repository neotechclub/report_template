# report_template
This repo contains a short pandoc report template and a GitHub Actions workflow that builds PDF and HTML from this `README.md`. You can edit this to make documents using markdown. 

Link stylesheet used during build:

<link rel="stylesheet" href="https://matcha.mizu.sh/matcha.css">

---

Report template (one page):

Title: Short Report

Author: Your Name

Date: \\today

---

## Summary

A one-paragraph summary of the report. Keep this short — one to three sentences.

## Key Points

- Point 1: Short explanation.
- Point 2: Short explanation.

## Details

Provide concise supporting details here. Aim to keep the whole report to a single page when converted to PDF (use short paragraphs and minimal images).

## Footer

Contact: you@example.org

---

Notes:
- The workflow will fetch the `matcha.css` stylesheet at build time and use it for both HTML and PDF output.
- Outputs are placed into `out/` as `report_<repository>_<date>.pdf` and `report_<repository>_<date>.html`.
- The HTML is also deployed to GitHub Pages via the pages artifact flow.
