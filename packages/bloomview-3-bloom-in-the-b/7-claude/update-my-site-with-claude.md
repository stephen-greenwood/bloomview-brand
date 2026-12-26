# Let Claude do the swap

## Teach Claude the brand

- **Claude app or website:** open Plugins, choose Add, then Upload plugin, and pick `bloomview-brand-skill.zip`.
- **Claude Code:** unzip it into `.claude/skills/` in your site's project folder.

After that, ask for a report, a deck or a post and mention Bloomview. Claude will use the right logo and colors.

## Update the website

Put this whole package in your site's project folder as `brand/`, then paste this into Claude Code:

> I have a new logo. The package is in `brand/`. Read `brand/4-website-swap/HOW-TO-SWAP.md` and `brand/6-brand/BRAND.md` first.
>
> 1. Copy the files in `brand/4-website-swap/` over the ones with the same names.
> 2. Copy the files in `brand/3-favicon/` to the site root and replace the icon tags in every page with `paste-into-head.html`.
> 3. Change the accent colors to the brand blue, using the lines at the bottom of `brand/6-brand/tokens.css`. Find any hard-coded `#6C5CE7`, `#5B4CC4` or `#7D6CF0` too.
> 4. Look for any other place the old logo appears.
> 5. Check the header and buttons on desktop and phone sizes.
>
> Leave the client logos and proof images alone. Show me a list of what changed and a preview before anything goes live.
