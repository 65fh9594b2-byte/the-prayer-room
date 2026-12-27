# The Prayer Room | King’s Alaska

Static site for Cloudflare Workers. No build step or runtime dependencies.

## Deployment

Connect this repository to Cloudflare Workers Builds. Use main, Worker name the-prayer-room, blank build command, and deploy command `npx wrangler deploy`. Preview the workers.dev URL before connecting a custom domain or linking from The Church Co.

## Editing

- Update schedules and seasonal events in public/index.html. Review the January event after January 24, 2027.
- Edit individual prayer guides in public/resources/ and the directory in public/resources.html. Keep existing filenames for shared links.
- Replace public/prayer.webp to update every banner. Keep title lettering centered within the middle third of a 16:9 image.
- Shared styles live in public/style.css.

Run `npx wrangler dev` from the repository root to preview locally.
