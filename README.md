# Nexora Digital static export

This folder contains the portable static version of the Nexora Digital website. The entry point is `index.html`; it does not require Node.js, a build step, a database, or a framework runtime.

## Netlify

Create a new site in Netlify and either drag this folder into the deploy area or connect the repository containing it. If using the Netlify CLI, run `netlify deploy --dir=.` from this folder and use `netlify deploy --prod --dir=.` when ready to publish. The included `netlify.toml` sets the publish directory to the folder itself.

## Vercel

Import the repository into Vercel, select the folder containing this export as the project root, and leave the framework preset as “Other.” Set the output directory to `.` or leave the default static behavior. The included `vercel.json` adds the same basic security headers.

## Important note

The contact form uses a `mailto:` handoff so it can remain fully static. A visitor’s email application opens with the project details prefilled. To receive submissions without relying on the visitor’s email client, connect the form to a hosted form service or a backend endpoint after deployment.

## Local preview

Open `index.html` directly in a browser, or serve the folder with any static server. For example:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.
