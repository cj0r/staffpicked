# Changelog

Every release of StaffPicked, newest first. Versions follow [semantic versioning](https://semver.org): a new major version means a config or setting has to change by hand.

## 1.1.5 (2026-12-20)

- Updated the bundled Lucide icon library from 1.72.0 to 1.94.0.
- The Docker image uses the `python:3.15-alpine3.25` base.

## 1.1.4 (2026-11-12)

- Updated the bundled Lucide icon library from 0.469.0 to 1.72.0. The GitHub icon in the footer is now an inline SVG, because Lucide no longer includes brand icons.
- The footer shows the Buy Me A Coffee and Ko-fi links.
- The tests also run on Python 3.15, the version the image uses.

## 1.1.3 (2026-11-05)

- The badges at the top of the README did not always load on GitHub, whose image proxy gives up after a few seconds on a slow badge. The test badge now comes from GitHub itself, the version badge uses the lighter form, and the others are cached for a day.
- The Docker image is built on Python 3.15 (Alpine 3.24) instead of 3.14. Nothing in StaffPicked changes.
- The release build uses newer versions of the Docker build and Docker Hub overview actions.

## 1.1.2 (2026-10-07)

- The README says StaffPicked is developed with the help of AI coding tools.

## 1.1.1 (2026-10-07)

- The README is now a short introduction and quick start, and everything else moved to a multi-page user guide in `docs/`.

## 1.1.0 (2026-10-07)

- A Screen Effects switch in Settings turns off the worn-tape effects (the tracking band that rolls down the screen, tape grain, scanlines, the tube vignette and the blinking PLAY). Enabled by default; the choice is saved on the server, so it holds for every browser, sign-in and restart.

## 1.0.0 (2026-10-07)

The first public release.

- Collections and playlists on Emby and Jellyfin alike, from MDBList lists (public and private), Trakt lists and watchlists, and your own Markdown list files.
- Posters and backdrops from TMDB, fanart.tv, MediUX, any URL or a local file (posters from ThePosterDB are added by hand), plus your own artwork on the server's genres.
- Seasonal date windows with a season calendar, so a collection or playlist exists only while it's in season.
- Playlists in list order that drop watched films, shared or per person, edited in place so pins and resume spots survive.
- Several media servers at once, with each list able to pick its servers.
- A web UI with a first-run setup screen, scheduled and on-demand syncs, dry runs, logs, config editing with restore, config backup and restore as a zip, and imports of the collections and playlists already on a server.
- Missing films checked against Seerr, Radarr and Sonarr, with one-click requests.
- A safety brake that holds back a sync that would empty most of a list.
- Notifications to Discord, Slack, Gotify, ntfy or any webhook.
- Password sign-in with optional two-factor codes and recovery codes, local-network-only access without a password, and reverse proxy support (`TRUSTED_PROXIES`, `URL_BASE`).
