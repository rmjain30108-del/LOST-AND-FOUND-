# CampusFound — Campus Lost & Found

CampusFound is a responsive, standalone campus lost-and-found website. It opens directly on the dashboard without login, account creation, Firebase or any backend service.

## Features

- Report a lost item or a found item
- Browse listings with keyword search, category filters and sorting
- Open item details and send a local claim request
- Review claim requests on reports created in the same browser
- Mark an item as returned
- Dashboard statistics and campus location hotspots
- 5-to-7 characteristic entry on both lost and found reports
- Automatic possible-match detection at 4 or more matching characteristics
- In-app notifications identify the found item, finder name and found location
- Optional browser desktop alerts when permission is enabled
- Responsive layout for desktop and mobile
- Local persistence using browser `localStorage`

## Important limitation

This is a frontend-only demonstration build. Reports and claim requests are saved only in the browser and device where they were created. They are not shared with other students, browsers or devices and are not backed up to a server. Clearing browser site data can remove the saved records. Do not enter sensitive personal information.

## Project structure

```text
CampusFound/
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── app.js
├── assets/
│   └── favicon.svg
├── docs/
│   ├── PROJECT-OVERVIEW.md
│   ├── PROJECT-PITCH.md
│   ├── DEPLOYMENT.md
│   ├── SECURITY-AND-PRIVACY.md
│   ├── MATCHING-FEATURE.md
│   └── TEST-CHECKLIST.md
├── GITHUB-PAGES-DEPLOYMENT.md
└── README.md
```

## Run locally

Extract the ZIP, then open `index.html` in a modern browser. For a local web server, run this command from the project folder:

```bash
python -m http.server 5500
```

Then visit `http://localhost:5500`.

## Publish with GitHub Pages

1. Create a public GitHub repository.
2. Upload the contents of this folder to the repository root (make sure `index.html` is at the root).
3. Use one branch, preferably `main`.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then save.
6. Open the Pages URL shown by GitHub.

No build step, secrets, API keys or backend setup are required.

## Official technical references

- [MDN: Window.localStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
- [GitHub Pages documentation](https://docs.github.com/en/pages)


### Characteristic-based matching

- Both lost and found reports ask for 5 to 7 item characteristics across the same seven fields: colour, brand, model/product type, material, size, distinctive visible feature, and included accessory/contents.
- A possible match is generated when at least 4 characteristic values match exactly after case, spacing and punctuation normalisation, and the reports use the same item category.
- The in-app notification identifies the found listing, its location, the finder name, and the number of matched characteristics. Characteristic values themselves are not displayed in the notification.
- Optional desktop notifications can be enabled by the user in the notification panel.
- This build stores reports and notifications in the current browser only. It cannot notify another student's device or synchronise data across browsers; a shared backend and per-student identity are required for that.
