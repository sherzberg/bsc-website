# Boone Softball Club website

Plain HTML and CSS, with no build step. Open `index.html` in a browser to see it locally.

- Pushing to `main` publishes the live site.
- Each pull request gets its own preview. Use the "View deployment" button on the pull request. The preview is removed when the pull request closes.

`.github/workflows/publish.yml` does both by updating the `gh-pages` branch. Don't edit that branch by hand.
