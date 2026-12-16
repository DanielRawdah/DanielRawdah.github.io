# Daniel Rawdah — Engineering Portfolio

A responsive, static personal portfolio for GitHub Pages. Built with HTML, CSS, and a small amount of vanilla JavaScript; no build step or package manager is required.

## Preview locally

Open `index.html` in a browser, or run a local server from this directory:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages

1. Create a public GitHub repository named `YOUR-USERNAME.github.io` (or another repository name if you prefer a project site).
2. Upload the contents of this folder to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
5. Wait for the Pages deployment to finish. The site will be available at `https://YOUR-USERNAME.github.io/` for a user-site repository, or the corresponding project URL.

## Before publishing — personal details to verify

- Add the actual LinkedIn URL and GitHub profile URL if you want social links displayed.
- Confirm the preferred public contact email.
- Add an approved PDF résumé as `Daniel_Rawdah_CV.pdf` in the repository root if you want the résumé link to work.
- Add approved project photographs, diagrams, source-code links, and demo videos where available.
- Confirm the public wording and status of ongoing laboratory research with the faculty supervisor before publishing.
- Confirm the IEEE publication citation and conference status against the final proceedings record.

## Accuracy notes

Project descriptions and metrics are based on the supplied CV and project portfolio. The website deliberately distinguishes completed prototypes from ongoing research and planned work. It does not invent GitHub repository links, project source code, research results, or performance metrics that were not present in those materials.

## Suggested repository structure

```text
.
├── index.html
├── styles.css
├── script.js
├── README.md
└── projects/
    ├── smart-cane.html
    ├── neuromorphic-vision.html
    ├── ros2-slam.html
    ├── neosorter.html
    ├── design-build-fly.html
    └── fpga-verilog.html
```
