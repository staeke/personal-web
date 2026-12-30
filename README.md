# Working notes

Use Node.js 22 or later. Run `npm run dev` and open http://127.0.0.1:4173. Run `npm run build` after editing content and refresh the browser. The build and local preview use the included Markdown renderer and require no package installation.

## Publish a field note

Create `content/posts/my-post.md`. The filename becomes its public URL. Use a title on line one and an ISO date on line two, followed by a blank line and Markdown.

    # Making the first prototype
    2026-12-18

    The first paragraph goes here.

Place images in `public/images/` and reference them with paths beginning with `/images/`. Building regenerates the writing index in reverse date order.

## Add a project

A standalone HTML, CSS and JavaScript experiment can live at `public/projects/my-project/index.html`. Link it from the Projects section in `scripts/build.js`. For a page using the shared header and footer, call the build script’s page function. Add server-side routes to the shared api handler in `worker.js`. Both the preview server and Cloudflare use that handler. Keep credentials in Worker secrets.

## Deploy

With a Cloudflare Free account, run `npx wrangler@4 login`, then `npm run deploy`. Wrangler deploys the generated pages, images and Worker together and reports the public URL. The default workers.dev address can be used in applications. Redeploy after edits. Only files under dist are served as public assets.

The featured images are local renders from the gingerbread Golden Gate design study. Its third-party reference photos are excluded.

## Sharing

Send the URL directly. Choose a neutral workers.dev account subdomain or custom domain before sharing. The pages include a robots meta tag. Static files and API responses also send X-Robots-Tag. Keep these resources crawlable so search engines can read the directive. Anyone who receives the URL can open it and forward it.

The 3D modeling project is a production build of ../3d-testing. To refresh it after changing the tool, run `node scripts/import-modeler.js` with the sibling project’s dependencies installed, then rebuild the site. The bundled tool is included for standalone deployment.
