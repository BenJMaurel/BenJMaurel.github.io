# Benjamin Maurel — Academic Website

Source for [benjmaurel.github.io](https://benjmaurel.github.io/), built with [Hugo](https://gohugo.io/) and Pascal Michaillat's modified [PaperMod](https://github.com/pmichaillat/hugo-website) academic theme.

## Preview locally

```bash
hugo server -D
```

Then open `http://localhost:1313/`.

## Deploy to GitHub Pages (`benjmaurel.github.io`)

1. Create a public GitHub repository named **`BenJMaurel.github.io`** under your GitHub account (`BenJMaurel`).
2. Push this directory to `main`:
   ```bash
   git remote add origin https://github.com/BenJMaurel/BenJMaurel.github.io.git
   git push -u origin main
   ```
3. In the repository on GitHub, go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
4. The workflow in `.github/workflows/hugo.yml` will build and deploy the site to `https://benjmaurel.github.io/`.

## Updating the CV

Rebuild `../context/master_cv.tex` (with `../scripts/build_cv.sh`), copy the PDF to `static/cv.pdf`, commit, and push.
