# Armor of God Quest

A free retro 2D top-down Bible adventure through Ephesians 6. Book One of The Scrollkeeper Chronicles. Recover the armor of God and learn real verses as you play: Scripture is the gameplay, verses open gates, clear the Fog, and answer Confusion and Doubt.

Enemies are never people (Ephesians 6:12). They are Fog, Doubt, and Confusion. Prayer places restore strength and save the game; prayer is talking with God, never a spell.

## Current build

Preview build, Chapters 1 to 4:

1. The Belt of Truth
2. The Breastplate of Righteousness
3. The Shoes of the Gospel of Peace
4. The Shield of Faith

Chapters 5 to 7 (Helmet of Salvation, Sword of the Spirit, and the final chapter) are in development and are closed off with "coming soon" fog in this build. Save codes from the preview keep working in the full game.

Scripture text is the Berean Standard Bible (BSB), which is public domain. Verses are checked against a BSB source before they ship, never typed from memory.

Feedback: info@lifewaych.com

## How it runs

The whole game is a single self-contained `index.html` file. No build step, no frameworks, no backend, no external files. Open it in any modern browser, or serve it as a static site.

## Deployment

Hosted on Cloudflare Pages (free plan) from this repository, under Stephen's personal accounts (decided Dec 7, 2026, after the steve@lifewaych.com email proved to be tied to a non-personal GitHub identity that cannot be claimed as a normal account):

- GitHub repository: this repo, in Stephen's personal GitHub account (scianci1)
- Cloudflare Pages project settings: framework preset None, build command empty, build output directory `/` (repository root), production branch `main`
- Live addresses: the project's pages.dev address, and game.lifewaych.com once the DNS CNAME at GoDaddy is added
- Church landing page: lifewaych.com/game (Ministry Designs) describes the project and links to the game

To ship an update, replace `index.html` with the new build and commit. Cloudflare Pages redeploys automatically.

See `docs/architecture.md` for the full account and hosting setup.
