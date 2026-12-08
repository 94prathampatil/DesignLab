# DesignLab — interview workspace

A static question bank with browser-local bookmarks, notes, theme and revision status. `questions.json` is the canonical shared bank; `index.html` includes an offline starter bank. No secrets or personal study history belong in this public repository.

## Run locally

`python3 -m http.server 8080` then open `http://localhost:8080/`.

The app fetches the public GitHub raw question bank on load, on window focus, on reconnection, and every five minutes while visible. The Sync button refreshes immediately. If a request fails, the last valid cached bank (or the embedded starter bank) remains usable. Local edits override shared content by ID. Personal progress is tied to stable question IDs and a browser origin; export/import a backup when moving between origins.

## Maintain the bank

Edit `questions.json` and commit to `main`. Each record has a unique stable `id`, `topic`, `difficulty` (`Easy`, `Medium`, `Hard`), `question`, and `answer`. Keep IDs unchanged on revisions. Do not introduce duplicate normalized question text. Only generic interview content should be committed; personal notes stay local.

## Publish the website (optional)

In GitHub repository Settings → Pages, choose Deploy from a branch, `main`, `/ (root)` and Save. The GitHub Pages site uses a separate browser origin from localhost. Alternatively deploy the repository as a static website on Vercel.
