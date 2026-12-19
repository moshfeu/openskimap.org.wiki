Feature tracking for this fork (issues are turned off on forks). Tick a box when done and move it to **Done**. Add the date and the commit when you can.

## Ideas, not started

- [ ] **Photos with Panoramax.** Upload public photos (for example of stations) with the user's OSM login, and show nearby photos on the map.
- [ ] **OSM public GPS traces as a map overlay.** Check first that a usable tile source exists (`gps.tile.openstreetmap.org` is unverified).
- [ ] **"My OpenStreetMap uploads" should show only traces made with this app.** Today it lists all of the user's OSM traces, also from other apps. Filter by label (OSM tag): every upload from this app already has the tags `skiing` and `openskimap`, and OSM returns the tags in the list, so older uploads from this app are covered. Traces made before the tags (if any) would be hidden. Maybe add a switch "Show all my traces".
- [ ] **Click a run to highlight it and show its slope chart.**
- [ ] **Show planned trips on the map**, and import trip plans.
- [ ] **Show who made a trace** (name and credit) when it is opened from a link.
- [ ] **Delete an uploaded trace from the app.** Decided not to build it for now: the uploads list links to the OSM page, where it can be deleted.

## Questions and checks

- [ ] **Share target on Android:** the app did not show in the "Share via" list on the phone. Unconfirmed. Check after reinstalling the PWA.
- [ ] **Route length mismatch:** the drawn route for Turistická is 2.0 km, the run in the data is 2.77 km. Find out why.
- [ ] **Medvědín, easy runs only:** the route planner finds no connected graph. Find the missing link.
- [ ] **Elevation tiles return 404 outside the Alps area** (seen in Guangzhou): the slope panel says "Could not load elevation data". Check other regions.
- [ ] **`/trace/<id>` helper and OSM rules:** it reads public traces from the website, which OSM discourages for automated use. Add a contact to its requests, or ask OSM Operations, before any wider release.
- [ ] **Run the "Build run and lift tiles" workflow once.** It has never run, so the first run may need fixes. See `PERSONAL_FORK.md`.
- [ ] **OSM sign-in on branch deploys:** their addresses are not registered in the OSM app.

## Housekeeping

- [ ] Hide the Netlify badge (a dashboard setting).
- [ ] Delete the empty Netlify project `openskimap-slope-planner`.
- [ ] Delete the old branch `feature/track-slope-profile` on the fork.
- [ ] Clean up `~/Documents/projects/openskimap-data` on the old computer when it is no longer needed.
- [ ] Split the work into small pull requests for upstream (`russellporter/openskimap.org`), one feature each.

## Done

- [x] Slope profile for tracks and a ski route planner
- [x] Record GPS tracks, with lift ride detection
- [x] Accept GPX files shared to the installed app (Android)
- [x] App version in the side menu and in Settings
- [x] Go-to-start button and color picker for tracks
- [x] Publish tracks to OpenStreetMap as GPS traces
- [x] Open a public OSM trace from a `/trace/<id>` link
- [x] List my OSM uploads in the layers modal
- [x] Deploy from GitHub `master` through Netlify
- [x] Own run and lift tiles, rebuildable on GitHub
