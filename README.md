# Academic Website Template

A clean, responsive, GitHub Pages-ready personal academic website template for a researcher, professor, PhD scholar, scientist, or public-interest technologist.

The template uses static HTML, custom CSS, lightweight JavaScript, Bootstrap 5 via CDN, and local SVG placeholder images. It requires no build tools, no npm, and no backend.

## Folder Structure

```text
academic-website/
├── index.html
├── brief-bio.html
├── cv.html
├── publications.html
├── courses.html
├── talks.html
├── contact.html
├── README.md
└── assets/
    ├── css/
    │   └── style.css
    ├── js/
    │   └── main.js
    └── img/
        ├── portrait-placeholder.svg
        ├── urban-analytics.svg
        ├── complex-systems.svg
        ├── ai-health.svg
        └── climate-sustainability.svg
```

## 1. Editing the Text

Open each HTML file and replace the placeholder content.

Search for comments such as:

```html
<!-- Replace with your name -->
<!-- Replace with your bio -->
<!-- Replace with your publication list -->
```

Recommended edits:

- Replace `Your Name` with your actual name.
- Replace the title and affiliation in `index.html`.
- Replace the biography in `brief-bio.html`.
- Add education, appointments, awards, and skills in `cv.html`.
- Add real publications in `publications.html`.
- Add courses, seminars, and workshops in `courses.html`.
- Add invited talks and events in `talks.html`.
- Add email, office, and social profile links in `contact.html`.

## 2. Replacing Images

The placeholder images are stored in `assets/img/`.

To replace the portrait:

1. Add your portrait image to `assets/img/`.
2. Recommended format: `.jpg`, `.png`, or `.webp`.
3. Update this line in `index.html`:

```html
<img src="assets/img/portrait-placeholder.svg" class="img-fluid portrait-img" alt="Professional portrait placeholder">
```

Example:

```html
<img src="assets/img/my-portrait.jpg" class="img-fluid portrait-img" alt="Portrait of Your Name">
```

## 3. Adding Publications

Open `publications.html` and replace the placeholder publication entries with your real citations.

Example:

```html
<li>
  <strong>Your Name, Coauthor Name.</strong> “Title of Paper.”
  <em>Journal or Conference Name</em>, 2026.
  <a href="#">DOI / Link</a>
</li>
```

## 4. Uploading to GitHub

1. Create a new GitHub repository.
2. Name it either `yourusername.github.io` for a personal site or any repository name, such as `academic-website`, for a project site.
3. Upload all files and folders to the repository.
4. Commit the changes.

Using Git from the terminal:

```bash
git init
git add .
git commit -m "Initial academic website"
git branch -M main
git remote add origin https://github.com/yourusername/yourrepository.git
git push -u origin main
```

## 5. Enabling GitHub Pages

1. Open your repository on GitHub.
2. Go to **Settings**.
3. Go to **Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/root`.
6. Click **Save**.
7. GitHub will provide a live website URL after deployment.

## Customization Notes

### Colors

Edit colors in `assets/css/style.css`:

```css
:root {
  --color-bg: #f7f4ee;
  --color-bg-soft: #efe9df;
  --color-text: #232323;
  --color-muted: #6d6a64;
  --color-border: #d8d0c4;
  --color-accent: #7b4f2d;
}
```

### CV PDF

To add a downloadable CV, create a folder `assets/docs/`, add `cv.pdf`, and update the CV link:

```html
<a class="btn btn-accent" href="assets/docs/cv.pdf">Download CV PDF</a>
```

## Accessibility

The template includes semantic HTML5 structure, skip-to-content navigation, responsive Bootstrap navigation, alt text placeholders, keyboard-accessible links and buttons, sufficient contrast, and active navigation state via JavaScript.

## License

You may use, modify, and adapt this template for personal, academic, and research websites.

