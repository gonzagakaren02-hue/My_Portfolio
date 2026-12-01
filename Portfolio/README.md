# Karen J. Gonzaga — Portfolio

Personal web portfolio of **Karen J. Gonzaga**, a BSIT 4th year student at St. Anthony's College, San Jose, Antique. Karen is looking for an internship in project management, documentation or IT administrative support.

## Pages

| Page | What it shows |
|---|---|
| Home | Introduction, photo and the Download CV button |
| Projects | School system projects, with screenshots that open in a viewer |
| Tools | Office and planning tools, web development basics, MySQL / MariaDB |
| Leadership | Leadership roles and education |
| Certificates | Seminar and training certificates |
| Paperwork | Documents I handle |
| Contact | Email for internship inquiries |

## Built with

- HTML, CSS and JavaScript in one file (`index.html`), with no frameworks or build step
- Self-hosted fonts: Fraunces and Plus Jakarta Sans (SIL Open Font License)
- Hash links (`#projects`, `#tools`, and so on) to switch between pages

## Folder structure

```
karen-gonzaga-portfolio/
├── index.html              the whole site
├── Karen-Gonzaga-CV.pdf    file behind the Download CV button
├── README.md               this file
├── fonts/                  fraunces.woff2, plus-jakarta-sans.woff2
└── img/                    profile photo, project screenshots, certificates
```

## Viewing it on your computer

Open `index.html` in any browser. To test the Download CV button the way it works online, run a small local server in this folder:

```
python -m http.server 8000
```

Then go to http://localhost:8000.

## Deploying on Vercel

1. Open the existing project in the Vercel dashboard.
2. Drag this whole folder onto it. `index.html` must stay at the top level of the folder.
3. Vercel publishes the new version on the same link.

No GitHub repository is needed. If you put the project on GitHub later, Vercel can redeploy it automatically every time you push a change.

## Updating

- **Text and sections:** edit `index.html`.
- **CV:** replace `Karen-Gonzaga-CV.pdf` and keep the same file name.
- **Images:** put new images in `img/` and update their paths in `index.html`.

## Contact

gonzagakaren02@gmail.com
