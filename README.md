# Premier Secondary School – Hoima Official Website Prototype

A responsive, multi-page institutional website prototype built for **Premier Secondary School – Hoima** (*Partnership for Success*), benchmarked against the structural and typographic standards of `https://www.mandelasshoima.ac.ug/` while establishing an original school identity in **Black, Warm Cream, White, Refined Gold, and Dark Yellow**.

## Verified School Information
- **School Name:** Premier Secondary School – Hoima
- **Motto:** Partnership for Success
- **Established:** 1999 (originally Harvard College; renamed Premier Secondary School – Hoima in 2005)
- **Founders / Directors:** Katusabe Diana Rouse (Princess Dianah Jane Rouse Mugenyi Abwooli) and Mugenyi Isaac
- **Type:** Mixed, Day and Boarding (Ordinary Level & Advanced Level)
- **Registration Number:** `PSS/H/51` (Ministry of Education and Sports)
- **Location:** Hoima West Division, Hoima City, Bunyoro-Kitara Kingdom, Uganda
- **Postal Address:** P.O. Box 452
- **Telephone:** `0782369449`
- **Email:** `premiersecondary@yahoo.com`
- **Official Social Accounts:**
  - X: `https://x.com/PremierSS_info`
  - TikTok: `https://www.tiktok.com/@premier_admissionsinfo`

## Project Structure

```text
Premier_Site/
├── index.html                  # Homepage with continuous photographic hero carousel
├── about.html                  # History, founders, vision, mission, core values, pillars
├── academics.html              # O-Level & A-Level curricula, science labs, sports & clubs
├── admissions.html             # Admission fee, uniform fees, and boarding requirements
├── staff.html                  # Searchable register of 55 documented teaching staff
├── news.html                   # Official announcements (clean empty state, no mock news)
├── contact.html                # Verified contacts and validated email enquiry composer
├── README.md
└── assets/
    ├── css/
    │   └── styles.css          # Institutional design system (Playfair Display + Inter)
    ├── js/
    │   ├── main.js             # Accessible mobile nav, hero carousel, contact validation
    │   └── staff.js            # Verified 55-entry teaching staff search and filter
    └── images/
        ├── identity/           # Transparent school crest (crest.png)
        ├── hero/               # 5 campus & student hero photographs
        ├── campus/             # Campus walkways, verandas, avenues, and main gate
        ├── academics/          # Science laboratory and peer study photographs
        └── student-life/       # O-Level & A-Level uniform, sports, and campus life photos
```

## Typography & Design Reference
- **Font Families (matched to `mandelasshoima.ac.ug`):**
  - Headings / School Masthead: `'Playfair Display', Georgia, serif` (weight `700`)
  - Body / Navigation / Controls / Tables: `'Inter', Arial, sans-serif` (weights `400`, `600`, `700`, `800`)
- **Hero Carousel Features:** Smooth crossfade transitions, continuous looping, Previous/Next buttons, slide indicator dots, Pause/Play control, keyboard `ArrowLeft`/`ArrowRight` navigation, mobile touch swipe support, and `prefers-reduced-motion` compliance.

## Local Preview
Because the site is built with clean static HTML, CSS, and JavaScript, it can be previewed locally with any static server:

```powershell
npx --yes serve .
```

Or open `index.html` directly in a browser, or use VS Code Live Server.

## GitHub & GitHub Pages Deployment
1. If not yet linked to your GitHub remote, add the remote repository and push:
   ```bash
   git remote add origin https://github.com/<your-org-or-username>/<repo-name>.git
   git push -u origin main
   ```
2. To host on **GitHub Pages**:
   - Open your repository **Settings → Pages**.
   - Under **Build and deployment**, set **Source** to **Deploy from a branch**.
   - Select branch `main` and folder `/ (root)`, then click **Save**.
   - Your site will be published at `https://<your-org-or-username>.github.io/<repo-name>/`.
