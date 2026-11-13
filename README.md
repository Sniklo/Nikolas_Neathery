# Nikolas Neathery — Portfolio

Personal portfolio site: robotics, industrial automation, and project write-ups.

Plain static HTML + one CSS file. No build step, no dependencies, no jQuery.

## Structure

```
index.html            Home: hero, projects, experience, skills, about, contact
projects/*.html       One page per project
assets/style.css      All styles (light + dark mode)
images/               WebP images (max 1600px)
videos/               H.264 MP4s (≤1280px, faststart)
files/                Résumé and project reports (PDF)
```

## Run locally

Open `index.html` in a browser, or serve it:

```
python -m http.server 8000
```

## Deploy (GitHub Pages)

Settings → Pages → Deploy from branch → `main` / root. `.nojekyll` is included.

## Adding a project

1. Copy an existing page in `projects/` (e.g. `turret.html`) and edit the text.
2. Add a card for it in the `#work` grid in `index.html`.
3. Update the "Next project" link on the page before it.

Media tips: convert photos to WebP (`cwebp -q 80`), and compress video with
`ffmpeg -i in.mov -vf scale=-2:720 -c:v libx264 -crf 28 -preset veryfast -movflags +faststart -c:a aac -b:a 96k out.mp4`.
