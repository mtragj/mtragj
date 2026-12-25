# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is the MTRA (Motorcycle Trail Riding Association) website - a Jekyll-based static site hosted on GitHub Pages. The site is built on the "Feeling Responsive" Jekyll theme and serves as the main web presence for the Western Slope dirt biking nonprofit organization.

## Build and Development Commands

### Local Development
```bash
# Serve the site locally with development config
bundle exec jekyll serve --config _config.yml,_config_dev.yml

# Build the site
bundle exec jekyll build

# Serve with future posts visible (useful for testing scheduled content)
bundle exec jekyll serve --future
```

### Dependencies
```bash
# Install Ruby dependencies
bundle install
```

## Content Quick-Reference

For routine content edits, jump straight to the file instead of searching:

- **Post location/pattern:** `_posts/<category>/YYYY-MM-DD-slug.md`, where
  `<category>` is `events`, `rides`, `volunteers`, or `news`. The filename date
  drives the post URL (`/:categories/:year/:month/:day/:title/`).
- **Images:** slug-based names in `images/`, two sizes per post —
  `<slug>-1024x768.jpg` (homepage/title) and `<slug>-300x225.jpg` (thumb),
  referenced in front matter and via `{{ site.urlimg }}`. Resize with
  ImageMagick `convert ... -resize WxH^ -gravity center -extent WxH`.
- **Verification altitude:** for simple content/copy edits (text, front-matter
  field tweaks, image swaps), the PR diff is the verification — do **not** run a
  local production build. Only build locally (`bundle exec jekyll build`) for
  changes touching layouts, `_config.yml`, the deploy workflow, URLs/permalinks,
  redirects, or assets, where the rendered output can actually break.

## Site Architecture

### Configuration
- `_config.yml`: Main production configuration
- `_config_dev.yml`: Development overrides (merge with main config)
- Site URL: `https://mtragj.org` (custom apex domain via `CNAME`; served at root, so `baseurl` is empty)
- Images base URL is configured in `urlimg` variable

### Content Organization

The site uses Jekyll's category-based content system with custom layouts for different content types:

**Post Categories** (in `_posts/`):
- `events/`: MTRA meetings and events (uses `event` layout)
- `rides/`: Organized group rides (uses `ride` layout)
- `volunteers/`: Trail maintenance and volunteer opportunities (uses `volunteer` layout)
- `news/`: General announcements (uses `news_post` layout)
- `design/`: Theme demo posts (can ignore)

**Custom Layouts** (in `_layouts/`):
- `event.html`: For meetings/events with when/where/what/who fields
- `ride.html`: For group rides with leader/difficulty/distance/pace/terrain fields
- `volunteer.html`: For volunteer opportunities with work type/access/bring fields
- `frontpage.html`: Homepage with widget system and latest post display

**Calendar** (`/calendar/`) is the single listing for events, rides, and volunteer posts:
- `_includes/_calendar.html` merges the three categories, splits upcoming/past, and renders the
  filter links (`#all`, `#events`, `#rides`, `#volunteers`) plus the small client-side filter script.
- `_includes/_calendar_section.html` (month grouping) and `_includes/_calendar_item.html` (one card,
  carries `data-type` used by the filter).
- The old `/events/`, `/rides/`, `/volunteer/` list pages are gone; redirect stubs in
  `pages/redirects/*-index.md` send them to `/calendar/#<category>`.
- **Archive:** `/calendar/` shows upcoming items plus past items from the *current* year only. Earlier
  years get auto-generated pages at `/calendar/<year>/` (`_plugins/calendar_archive.rb`, which also sets
  `site.calendar_archive_years`), linked under "Previous Years" at the bottom of every calendar page.
  No manual step at new year: the nightly rebuild rolls the year over. Archive pages reuse the
  `calendar` layout with `archive_year` set. Note the current year is the *build* date's year.
- `_includes/_events.html` is only kept for the `/blog/` theme demo page.

### Front Matter Structure

**Events:**
```yaml
layout: event
subheadline: Meeting
title: "MTRA Summer Meeting"
teaser: "Brief description"
categories:
  - events
image:
  thumb: filename-300x225.jpg
  homepage: filename-1024x768.jpg
  title: filename-1024x768.jpg
event:
  when: 6pm July 31st, 2024
  where: Edgewater Brewery
  what: MTRA Meeting
  who: MTRA members, prospective members
  directions: https://maps.app.goo.gl/...
```

**Rides:**
```yaml
layout: ride
subheadline: Moto Meetup
title: "18 Road Ride"
teaser: "Ride description"
categories:
  - rides
ride:
  when: 10am May 25th, 2024
  where: 18 Rd OHV Parking Area
  leader: Dave Clapp
  difficulty: Intermediate
  distance: 30-40 Miles
  pace: Moderate
  terrain: Single-track, hills, gullies, varied
  directions: https://maps.app.goo.gl/...
```

**Volunteers:**
```yaml
layout: volunteer
subheadline: Volunteer Opportunity
title: "North Unc Trail Maintenance"
categories:
  - volunteers
volunteer:
  when: 9am Aug 10th, 2024
  where: Meeting location
  leader: Chris Vestal
  work: Building trail bridges
  access: Ride In
  bring: Hand saws, loppers, battery powered trimmer
  directions: https://maps.app.goo.gl/...
```

### Images

Images are stored in `/images/` and referenced via `{{ site.urlimg }}` in markdown:
```markdown
![Alt text]({{ site.urlimg }}filename.jpg)
```

Standard image sizes:
- Thumbnails: 300x225 or similar
- Homepage/full: 1024x768 or similar

### Navigation

Navigation is defined in `_data/navigation.yml` with support for:
- Left-side menu items (main navigation)
- Right-side menu items (contact, etc.)
- Dropdown menus (supported by the theme; none currently in use)

**Hidden pages:** The Dirt Bike Game (`pages/game.md` at `/game/`, game itself at `/dirt-bike-game/`)
is still in the repo and still builds/serves, but its top-nav link was removed from
`_data/navigation.yml`. It is just hidden for now; re-add a nav entry (`url: "/game/"`) to bring it back.

### Includes System

Two types of includes:
1. **Template includes** (prefixed with `_`): Used by layouts (e.g., `_head.html`, `_footer.html`)
2. **Content commands** (no prefix): Usable in posts/pages (e.g., `alert`, `gallery`)

## Changing the Date of an Existing Event/Ride/Volunteer Post

Post URLs are derived from the date in the filename (permalink is
`/:categories/:year/:month/:day/:title/`). If an event's date changes, simply
renaming the file moves the URL and **breaks any links already shared** (404s),
but leaving the old filename makes the post sort/display under the wrong date.

Do both cleanly with the theme's built-in `redirect` layout (no plugins, no
"ignore this file" hacks — a redirect stub is a *page*, not a post, so it never
appears in `site.categories.*` listings or the calendar):

1. **Rename the post file** to the new start date (e.g.
   `_posts/volunteers/2026-06-26-foo.md` → `2026-06-27-foo.md`) and update the
   `when:` field and body text to the new date(s). Use `git mv`.
2. **Create a redirect stub** at `pages/redirects/<slug>-<old-date>.md` pointing
   the old URL at the new one:
   ```yaml
   ---
   title: "<Title> (moved)"
   layout: redirect
   sitemap:
       exclude: true        # NOTE: the theme's sitemap include checks
                            # `sitemap.exclude`, NOT `sitemap: false`
   permalink: /volunteers/2026/06/26/foo/   # OLD url path (no baseurl)
   redirect_to: /volunteers/2026/06/27/foo/ # NEW url path (no baseurl)
   ---
   ```
   - `permalink` and `redirect_to` are root-relative paths **without** the
     baseurl. `_layouts/redirect.html` prepends `site.url` + `site.baseurl` to
     produce a full URL, matching how the rest of the site links to posts
     (`{{ site.url }}{{ site.baseurl }}{{ post.url }}`). The site is served at the
     apex domain root (`mtragj.org`) with an empty `baseurl`, so this yields a
     direct `https://mtragj.org/...` target. Absolute `http(s)://` URLs are
     passed through as-is.
   - Add one stub per old URL. If a post's date changes more than once, chain or
     repoint stubs so every previously-shared URL still resolves.
3. **Verify with a production build** (`bundle exec jekyll build --config _config.yml`):
   the old URL's `index.html` should `<meta refresh>` to the full
   `https://mtragj.org/.../` target (identical to how a listing links to the
   post — compare `_site/volunteer/index.html`). The new URL should appear in the
   volunteer/calendar/frontpage listings, and the old URL should appear in
   *neither* the listings nor `_site/sitemap.xml`. Optionally confirm the target
   resolves live with
   `curl -s -o /dev/null -w "%{http_code}\n" https://mtragj.org/...` (expect 200).

## Git Workflow

- **Main branch**: `main` (used for GitHub Pages deployment and PRs)
- **Current branch**: Feature branches typically prefixed with `minor/` (e.g., `minor/biks_coffee_event`)
- Site automatically deploys from `main` branch

## Key Customizations

- Site credits: Acknowledges creation by Ben using Jekyll and Feeling Responsive theme
- Organization: MTRA is a nonprofit with volunteer board representing Western Slope dirt bikers
- Funding: Through annual membership fees, donations, and grants

## Work Log

Volunteer time on this site is tracked for annual reporting. When work reaches a
stopping point (a PR is opened or merged, or the user is wrapping up), use the
`log-site-work` skill if it is available. It suggests an hours estimate and must
get the user's confirmation before logging anything. Offer once per piece of work,
and skip it for quick questions. If the skill isn't available, ignore this section.
