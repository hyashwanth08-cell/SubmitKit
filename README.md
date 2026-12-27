# SubmitKit

**Every document, ready to submit.**

A free, browser-based PDF toolkit for college, job and scholarship applications. No backend, no account, no tracking. Your documents are processed in your own browser.

## Features

- **Image to PDF:** JPG and PNG, with previews, reordering, page size and margin options. Sideways phone photos are turned upright.
- **Merge PDF:** combine documents in the order you choose.
- **Split PDF:** extract pages such as `1-3, 5, 8`.
- **Rotate PDF:** select pages from thumbnails and turn them left, right or 180°.
- **PDF Preview:** page navigation and page count.
- File name, size and page count for your files and results.
- Light and dark theme, drag and drop, mobile-friendly layout.

## Installation

There is nothing to build.

**Run on your computer:** download `index.html` and double-click it. An internet connection is needed to load the libraries. If preview does not work when opened this way, run a small local server in the same folder and open <http://localhost:8000>:

```
python -m http.server 8000
```

(On some computers the command is `python3`.)

**Publish free with GitHub Pages:**

1. Create a free account at <https://github.com>.
2. Create a new public repository named `submitkit`.
3. Choose **Add file → Upload files**, then add `index.html`, `README.md`, `LICENSE` and `TESTING.md`. Commit.
4. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`. Save.
5. After a few minutes the site is at `https://YOUR-USERNAME.github.io/submitkit/`.

The footer's GitHub link appears automatically on GitHub Pages. Elsewhere, set `GITHUB_REPO_URL` near the top of the script in `index.html`.

## Usage

1. Choose a tool.
2. Add files by clicking the upload area or dropping them on it.
3. Reorder, choose pages or rotate as needed.
4. Create the PDF, then download it.
5. Open the download and check every page before submitting.

## Privacy

The code does not upload documents. There are no analytics, ads or cookies; only the theme choice is stored. The libraries are loaded from the jsDelivr CDN, which, like any host, can see your IP address and browser type. A Content Security Policy limits where the page can connect.

## Limitations

- No compression.
- Password-protected or permission-restricted PDFs are not supported.
- Merge and Split try to flatten form fields, drop bookmarks, and may not preserve links or other interactive features.
- Editing a digitally signed PDF invalidates the signature.
- Limits: 100 MB per file and 100 images. Phones may run out of memory sooner.

## Libraries

- [pdf-lib](https://github.com/Hopding/pdf-lib) 1.17.1 (MIT)
- [PDF.js](https://github.com/mozilla/pdf.js) 4.10.38 (Apache-2.0)

## License

MIT. See [LICENSE](LICENSE).
