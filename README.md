# vishwanisingh.github.io

My personal site. It is one plain HTML file (`index.html`) with no build step, so GitHub Pages serves it as is.

## Adding things

Each list in `index.html` has a `COPY THIS` comment above it. Copy one example block, paste it where it belongs, and edit the text.

- **Update:** copy one `<li>` in Updates and paste it at the top. Write the date as `<time datetime="2027-01">Jan 2027</time>`, then one sentence. The list scrolls, so it can keep growing.
- **Project:** copy one `<article class="card">` in Selected projects. Put its figure in `images/work/` (about 1200 px wide; WebP, PNG or JPEG) and point the image at it. Set its tag (NeuroAI, Health & Sensing or a topic) and keep the skills line underneath.
- **Publication:** copy one `<article class="entry">` in Research and presentations and paste it under its area (NeuroAI or Health & Sensing). Wrap your name in `<b>`.
- **Substack post:** in Writing, remove the comment markers around the post list the first time, then copy one `<li>` per post.
- **New CV:** replace `Singh_Vishwani_Resume.pdf` with a file of the same name so existing links keep working.

## Changing the look

Colors and fonts are variables at the top of the `<style>` block. The dark colors are listed twice there (system setting and toggle), so change both. The signal trace under your name is drawn by the last script in the file. The browser tab icon is `images/favicon.svg` (with PNG copies and `favicon.ico` for older browsers and phones).

## Publishing

Commit and push to `main`. The site updates within a couple of minutes. The old project PNGs in `images/` and `images/profile-pic.png` are no longer used and can be deleted.
