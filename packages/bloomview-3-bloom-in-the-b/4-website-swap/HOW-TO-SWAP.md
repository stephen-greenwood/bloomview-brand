# Swap the logo on bloomviewgrowth.com

These files have the same names as the ones on the live site. Upload them over the old ones and no page needs editing.

| This file | Replaces | Where it shows |
|---|---|---|
| `assets/bloomview-logo-h64.png` | `/assets/bloomview-logo-h64.png` | Homepage header |
| `assets/bloomview-logo-h80.png` | `/assets/bloomview-logo-h80.png` | Guide pages |
| `assets/og-bloomview-v2.jpg` | `/assets/og-bloomview-v2.jpg` | Preview when a link is shared |
| `favicon.png` | `/favicon.png` | Browser tab, Google results. The old one is 16px, this one is 192px |
| `favicon.ico` | `/favicon.ico` | Older browsers |

The logo files keep the old proportions, so the header will not shift. They are three times sharper than the old ones.

## Two upgrades worth making

1. **Full icon set.** Upload everything in `3-favicon/` to the site root, then paste `paste-into-head.html` over the current icon lines.
2. **Matching buttons.** The site accent is `#6C5CE7`, which is a different purple from the logo. `6-brand/tokens.css` has the lines that match it to the logo blue.

After uploading, clear the site cache. Link previews and Google icons can take days to update. To speed up the icon, ask Google to re-crawl the homepage in Search Console.
