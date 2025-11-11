Pinkfolio (HTML/CSS/JS, no frameworks)
=====================================

A clean, pink-themed multi-page template. No WordPress, React, or build tools. Fully static HTML/CSS/JS with working navigation and a Formspree‑ready contact form.

What's inside
-------------
- index.html: Home + hero, projects, animations, pink theme
- about.html: Bio/skills with matching styles
- contact.html: Validated form (POST), status messages, social links
- Google Fonts: Poppins
- No external CSS/JS files required

Customize
---------
1) Brand/text
- Edit headlines and copy in each page.

2) Colors
- Search for variables in each file (e.g. --accent, --text, --primary) to tweak.

3) Social links
- Update placeholder URLs:
  - https://linkedin.com/in/yourprofile
  - https://github.com/yourprofile
  - https://twitter.com/yourprofile
  - mailto:your.email@example.com

4) Contact form (Formspree)
- In contact.html, replace the form action:
  action="https://formspree.io/f/your-form-id"
- Create a free endpoint at https://formspree.io and paste your ID.

Run locally
-----------
- Double-click any HTML file, or run a tiny server:

```bash
python -m http.server 8000
# Open http://localhost:8000
```

Deploy quickly
--------------
- Netlify Drop: https://app.netlify.com/drop (drag the folder)
- GitHub Pages: push the three HTML files and enable Pages

Notes
-----
- Navigation uses real pages (no broken links).
- Images are from Unsplash and can be swapped for your own.
- The template avoids external dependencies beyond Google Fonts.