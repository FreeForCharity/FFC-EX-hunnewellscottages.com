# FFC-EX-hunnewellscottages.com

Hunnewell's Cottages — lakefront cottage rentals in Avon Park, FL (static, GitHub Pages).

This repository holds a fully localized static capture of the former WordPress site at
`hunnewellscottages.com`, migrated as part of the FFC Wave-1 WordPress-to-Pages program
([FFC-Cloudflare-Automation#702](https://github.com/FreeForCharity/FFC-Cloudflare-Automation/issues/702)).

> **Note:** this is a for-profit property (sites-list classification: For-Profit),
> migrated as a host-exit necessity. The footer carries the minimal
> "Site hosted by Free For Charity" credit, not charity attribution.

## Manage this site

The "Manage this site" link in the website footer points here. Anyone on the charity's team who
wants to change the website starts with this section.

### Site owners: the charity's staff and board

You decide what the site says. You do not need to know any code. You describe a change in plain
English to an AI assistant, check the preview, and approve it.

1. **Get access.** Create a free GitHub account with two-factor sign-in turned on, then ask FFC
   to add you to this repository. Then
   [accept the repository invitation](https://ffcadmin.org/site-owner/accept-invitation/).
2. **Set up your AI assistant once.** Follow
   [Edit your charity's website](https://ffcadmin.org/site-owner/). It covers the one-time AI assistant and GitHub
   setup. When it asks which repository to use, give it `FreeForCharity/FFC-EX-hunnewellscottages.com`.
3. **Take the training.** [Site owner training](https://ffcadmin.org/site-owner/training/) covers making a first edit,
   previewing it and publishing it safely.
4. **Look up common changes.** The [common edits cookbook](https://ffcadmin.org/site-owner/common-edits/) shows how to update
   contact details, add an event, or swap a photo.

The optional FFC helper skills give your assistant FFC's rules and steps:

- Claude: <https://github.com/FreeForCharity/FFC-IN-Claude-Plugins>
- Gemini: <https://github.com/FreeForCharity/FFC-IN-Gemini-Gems/releases/download/latest/free-for-charity-helper.zip>

### Site managers: volunteers who make larger changes

You work in this repository directly, with an AI coding assistant or by hand.

- [Web developer training](https://ffcadmin.org/training/web-developer/)
- [Developer environment setup](https://ffcadmin.org/developer-environment-setup/), with separate guides for each AI coding
  tool
- [All FFC guides](https://ffcadmin.org/guides/)

### Getting help

The help section of [Edit your charity's website](https://ffcadmin.org/site-owner/) explains how to reach FFC,
including by text message. Please don't post personal details in GitHub issues; this repository
is public.

## Hosting

- Deployed to GitHub Pages on the default URL:
  <https://freeforcharity.github.io/FFC-EX-hunnewellscottages.com/>
- Deployment runs from `.github/workflows/static.yml` on every push to `main`.
- No custom domain and no DNS changes are configured at this stage.

## Structure

Plain static HTML capture — no build step. Main pages: home, `/about/`, `/rooms/`,
`/amenities/`, `/nearby-attractions/`, `/blog/` (+ 10 posts), `/contact-us/`,
`/terms-conditions/`, plus category/author archives.

## Migration notes

- Google Fonts (Source Sans Pro) localized to `wp-content/ffc-local-fonts/`.
- Booking stays on the external Cloudbeds reservation engine (working provider, kept).
- Contact Form 7 form replaced with the phone numbers published on the same page.
- Mangled `tel:` links (capture-tool artifact) repaired — 54 occurrences.
- Stripped: Cloudflare rocket-loader, UserWay widget loader, GA4/gtag, analytics
  beacons, WP runtime cruft (wp-json/, feeds, xmlrpc, wp-login, `?p=` duplicates,
  `sample-page`, `rooms-old`).
- Known pre-existing broken ref: `gallery-by-supsystic` CSS points at a
  `loading.gif` that 404s on the origin site too.

## Maintenance

- Edit the HTML in place; every push to `main` redeploys.
- `linkcheck.yml` runs lychee weekly and on pushes/PRs to catch link rot.

---

Site hosted by [Free For Charity](https://freeforcharity.org).
