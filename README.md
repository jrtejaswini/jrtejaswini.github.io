# Tejaswini J R — Portfolio

Personal portfolio of **Tejaswini J R**, B.Tech student in Artificial Intelligence & Data Science at Sree Sastha Institute of Engineering & Technology, Chennai (2024–2028).

## Sections

- **Hero**: intro, CGPA, internships, credentials and contact links
- **About**: bio, portrait, skill chips and education
- **Skills**: programming, ML & AI, data & visualization, tools, development, soft skills
- **Experience**: 10 internships, shown as a timeline
- **Projects**: 8 featured projects, including Campus Sustainability Dashboard, Customer Segmentation, Yojana Agent and Explainable AI Fraud Detection
- **Certifications**: 23 credentials with filters for courses, internships and workshops

## Tech

A single static page (`index.html`) built with plain HTML, CSS and JavaScript. There is no build step and no framework.

- Fonts: Playfair Display and Outfit (Google Fonts)
- The portrait is embedded as a base64 image, so the file is fully self-contained
- Scroll-reveal animations use `IntersectionObserver`
- The certification filter is a small vanilla JS function
- Responsive layout with a breakpoint at 900px

## Run locally

Open `index.html` in any browser.

## Deploy on GitHub Pages

1. Create a repository, for example `jrtejaswini.github.io`.
2. Upload `index.html` and `README.md` to the root.
3. Go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. The site goes live at `https://<username>.github.io/`.

## Updating content

Everything is edited directly in `index.html`:

| To change | Look for |
|---|---|
| Stats and hero text | `.hero-stats`, `.hero-sub` |
| Experience | `.exp-item` blocks |
| Projects | `.proj-card` blocks |
| Certifications | `.c-card` blocks (set `data-type` to `course`, `intern` or `workshop`) |
| Colors | CSS variables under `:root` |
| Portrait | the `<img class="portrait-img">` tag in the About section |

If you add certifications, update the "All (23)" label on the filter button.

## Contact

- Email: jrtm0504@gmail.com
- LinkedIn: [linkedin.com/in/tejaswini-martin](https://linkedin.com/in/tejaswini-martin)
- GitHub: [github.com/jrtejaswini](https://github.com/jrtejaswini)
