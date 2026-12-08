# Deployment guide

CampusFound is a static site. Extract the project and publish the folder containing `index.html` with GitHub Pages, Netlify or another static host. No build step, login provider, Firebase configuration or API keys are required.

For GitHub Pages, follow [GITHUB-PAGES-DEPLOYMENT.md](../GITHUB-PAGES-DEPLOYMENT.md).

**Data limitation:** this demonstration stores records in browser localStorage. Each visitor has their own separate set of records. A shared campus-wide system would require a backend and authentication service.
