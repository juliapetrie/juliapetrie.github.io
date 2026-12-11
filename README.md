# Portfolio starter

A GitHub Pages / Jekyll portfolio with editable Markdown content, classic case studies and subtle glass styling.

## Publish

Upload the contents of this folder (not the enclosing folder) to the root of your GitHub Pages repository. In Settings → Pages choose Deploy from a branch, main, / (root). If replacing an older site, remove or rename its index.html so it does not compete with index.md. Do not add a .nojekyll file. If one exists, remove it.

## Edit

- `_config.yml`: name and site description.
- `index.md`: introduction, metrics, portrait and contact.
- `about.md`: biography, CV, publications.
- `_projects/project-1.md` etc.: case studies. Duplicate a project file and change its order to add more.
- `assets/css/style.css`: colors and styling.
- `assets/images/`: add your own images. Set `image: /assets/images/filename.jpg` and `image_alt: Description` in the project front matter. Set the portrait similarly in index.md.

Markdown is rendered by Jekyll; GitHub's normal file preview will not show the designed website. Use your published Pages URL. Fonts are loaded from Google Fonts with local fallbacks. No JavaScript or external build framework required.
