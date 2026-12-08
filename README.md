# Cloday — Developer Portfolio

A personal portfolio website for **Cloday**, showcasing software and game development projects, social profiles, and contact information.

## Features

- Responsive, single-page portfolio
- Light and dark themes
- Project cards for Tiny Tails and Empty Can Decoy
- Links to GitHub, Twitter, YouTube, Roblox, and Ko-fi
- Email contact and a copyable Discord username
- Profile photos and project cover artwork

## Project structure

```text
.
├── README.md
└── outputs/
    ├── index.html                 # Main portfolio page
    ├── assets/
    │   └── images/                # Profile photos and project covers
    └── drafts/
        └── roblox-portfolio.html  # Older portfolio draft
```

## Run locally

No build tools or dependencies are required. Open `outputs/index.html` in a browser, or serve the `outputs` folder with any static web server.

For Vercel, set the project’s **Root Directory** to `outputs` so it can find `index.html`.

## Customize

- Edit `outputs/index.html` to update the text, links, projects, theme, or layout.
- Replace images in `outputs/assets/images/` while keeping the same filenames, or update their paths in `index.html`.
- The portfolio is built with plain HTML, CSS, and JavaScript in one file.

## License

No open-source license has been added yet. Until a license is added, the source remains viewable, but others do not automatically receive permission to reuse or redistribute it.
