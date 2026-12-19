# Jhumpa Sarma — Portfolio Website

A responsive, static portfolio built with HTML, CSS and vanilla JavaScript. It is suitable for GitHub Pages and requires no build step, framework, API key or server.

## Files
- `index.html` — page content and metadata
- `styles.css` — responsive academic-style layout
- `script.js` — mobile navigation, certificate filters and current year
- `assets/certificates/` — certificate photographs and a privacy-redacted IELTS Academic Test Report Form

## Publish at https://jhumpasarma.github.io

1. Sign in to GitHub as `jhumpasarma`.
2. Create a **public** repository named exactly `jhumpasarma.github.io` at https://github.com/new. A README is optional. If the repository already exists, use it instead.
3. Extract this ZIP on your computer.
4. Open the extracted `jhumpa-portfolio` folder. Select its contents (`index.html`, `styles.css`, `script.js`, `assets/`, `README.md`) — do not upload the enclosing folder itself.
5. In the GitHub repository, choose **Add file → Upload files**, drag the selected contents into the upload area, enter a commit message such as `Add personal portfolio website`, and commit to `main`.
6. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**. Select branch `main` and folder `/(root)`, then Save.
7. Wait for the Pages deployment to complete. Open `https://jhumpasarma.github.io`. The first publication can take several minutes.

Official instructions: https://docs.github.com/en/pages/quickstart and https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Before publishing — privacy and accuracy checklist
- The IELTS report in the public website is a privacy-redacted copy. Keep the original unredacted Test Report Form private and share it directly with admissions teams when required.
- Review every certificate image. These are photographs/crops of the images supplied, not original PDF scans. Replace with clean scans if available.
- A public GitHub Pages website is visible to anyone. Do not publish internal TCS information, confidential project details, private IDs, QR codes, certificate verification codes or personal addresses.
- The site currently displays both the personal and TCS email addresses supplied. Consider removing the work address if you do not want it public or if it may change.
- Update the LinkedIn link in `index.html` with your actual profile URL (currently a generic LinkedIn landing page).
- M.Tech final result is deliberately marked as awaiting confirmation. Update this only after you have the official result and decide how to present it.
- Check the 98.26% thesis metric against the final manuscript and repository before using it in applications.
- IELTS scores displayed from the supplied official TRF: Listening 8.5, Reading 8.0, Writing 7.5, Speaking 7.0, Overall 8.0 (CEFR C1); test date 28 November 2026.
- Add further verified technical certificates under `assets/certificates/` and add corresponding cards in `index.html`.

## Local preview
Double-click `index.html` to open it in a modern browser. No local server is required.


### Certificates and recognition
The Credentials section includes full-size, clickable certificate photographs, including the 2019 MICE Destination Marketing Contest participation certificate issued by TAITRA, TCS recognition certificates, the Government of India G20 appreciation certificate, and the privacy-redacted IELTS Academic TRF. Certificate previews use `object-fit: contain` so document edges and text are not cropped; select **View certificate** to open the full image.


## Academic record update
- M.Tech CGPA officially recorded through Semester V: 8.33/10.0.
- Semester VI grade declared: A (10.0 SGPA).
- Updated cumulative CGPA estimate: 8.67–8.72/10.0; consolidated transcript awaited. The estimate is explicitly labelled provisional on the website.
- Added the ISENSE 2026 poster (Paper ID 508) as a full-page preview and downloadable PDF under `assets/research/`.


## Research experience section
The website places the M.Tech research experience immediately after Education and before TCS professional experience. It describes the binary ECG baseline, extension to five PTB-XL diagnostic superclasses (NORM, MI, STTC, CD, HYP), the auxiliary three-level signal-quality branch, FiLM conditioning, Dirichlet-based evidential prediction, explainability, robustness, calibration and compression experiments. It explicitly distinguishes the five-class quality-conditioned research model from the separate binary ESP32-S3 demonstration.
