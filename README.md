# Gulf Pipe People & Organization

## Run locally

Install the project dependencies once:

```sh
npm install
```

Start the local development server:

```sh
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`).

## Build and preview

```sh
npm run build
npm run preview
```

The production-ready static website is generated in `dist/`.

## Deploy for free with GitHub Pages

The included GitHub Actions workflow builds and deploys the site to GitHub Pages whenever code is pushed to `main` or `master`.

1. Create a GitHub repository and push this project to its `main` or `master` branch.
2. In the repository, open **Settings → Pages** and select **GitHub Actions** as the build and deployment source.
3. Each subsequent push to `main` or `master` will build and publish the site. The published URL appears in the workflow run and the repository's Pages settings.

GitHub Pages sites are publicly accessible. Do not deploy employee names or photos unless you have permission to publish them.

### Alternative: Netlify

The included `netlify.toml` also configures Netlify to run `npm run build` and publish `dist/`. You can connect the repository in Netlify for automatic deployments or upload the generated `dist/` folder manually.
