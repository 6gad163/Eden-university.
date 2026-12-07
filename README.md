# Eden University — Static Student Portal

A zero-dependency static student portal for **Eden University** (*Your Dream University*).

## Features
- **Single-file architecture**: `index.html` contains all HTML, CSS, JavaScript, and the Base64-encoded university crest permanently embedded—no external asset folders or backend server required.
- **Student Authentication**: Validates User ID and Password client-side and persists session state until logout.
- **Academic & Fee Dashboard**: Displays enrolled course, fee clearance status, and subject examination results.

## Repository Structure
- `index.html` — Complete standalone website (ready for GitHub Pages, Netlify, Vercel, or any static host).
- `README.md` — Repository documentation.

## Deployment (GitHub Pages)
1. Upload `index.html` and `README.md` to the root of your repository.
2. Go to **Settings > Pages** in your GitHub repository.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` (or `master`) and `/ (root)`, then click **Save**.
