# CivicVault Camera

Public website for CivicVault Camera.

This repository intentionally contains only public marketing, support, privacy, and GitHub Pages assets. It does not contain the iOS app source code, internal planning documents, signing materials, credentials, build artifacts, or private App Store Connect notes.

Pages:

- `index.html`: marketing page
- `support.html`: support page
- `privacy.html`: privacy policy
- `terms.html`: terms and lawful-use guidance
- `security.html`: security and responsible-disclosure guidance
- `404.html`: GitHub Pages fallback page

## Publishing

GitHub Pages is deployed from `main` through `.github/workflows/pages.yml`. The site is static and does not require a build step. Set the repository Pages source to GitHub Actions if it is not already enabled.

## App Store URLs

Use the deployed site root as the marketing URL, `/support.html` as the support URL, and `/privacy.html` as the privacy policy URL. Replace these relative paths with the final custom-domain URLs in App Store Connect after the Pages domain is confirmed.

