# # LithicScout

Mobile-first installable web app for iPhone and Android.

## Publish with GitHub Pages

The workflow in `.github/workflows/pages.yml` deploys the site whenever changes
are pushed to `main`. If GitHub Pages is not enabled for the repository, open
**Settings → Pages** and select **GitHub Actions** as the build and deployment
source. After the workflow succeeds, the public app URL is:

<https://jholtke67-cloud.github.io/LithiScout/>

Use this HTTPS link when sharing the app. Camera and location access require a
secure HTTPS page; opening `index.html` directly from a file does not provide
those permissions.

## Install on a phone

- **iPhone:** Open the link in Safari, tap **Share**, then **Add to Home Screen**.
- **Android:** Open the link in Chrome, then use **Install app** or **Add to Home
  screen** from the browser menu. Chrome may also show an install prompt.

The app shell and resources are cached after they are visited online. Map tiles
may still require an internet connection.