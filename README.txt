أنمي ستوديو — static site for GitHub Pages

Entry file: index.html
Files: index.html, app.js, app.css, manifest.webmanifest, icon.svg
No build step: upload these five files as they are.

GitHub Pages: put the files in the repository root (or in /docs), then Settings > Pages >
Source: Deploy from a branch > pick the branch and the folder. Wait for the green URL.
All paths are relative, so it also works from a project subpath like /anime-studio/.
No server, no headers, no API keys needed.

Storage: images and the cast list are kept in IndexedDB (localStorage as fallback) on the
device that opens the page. Nothing is uploaded anywhere. The optional Pollinations key is
kept in localStorage on the same device only.
