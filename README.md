# Achaea Crowdmap

The community-maintained Achaea map for Mudlet.

- [Map explorer](https://ire-mudlet-mapping.github.io/AchaeaCrowdmap/)
- [Open the explorer at the previous starting area](https://ire-mudlet-mapping.github.io/AchaeaCrowdmap/?area=14)
- [Contributing map updates](CONTRIBUTING.md)

`Map/map` is the canonical binary map. `Map/changelog.txt` and
`Map/version.txt` track updates. [`crowdmap.json`](crowdmap.json) configures the
[Crowdmap Platform](https://github.com/IRE-Mudlet-Mapping/CrowdmapPlatform)
workflows at `@v1`.

The [Achaea Danger extension](crowdmap/plugins/achaea-danger-rules/) checks
room marks, stockrooms, unlocked wormholes, and wings exits. To test proposed
rule changes locally, use Node 22.12 or newer and run `npm ci`, `npm test`,
`npm run typecheck`, and `npm run danger -- --base origin/development`.
The shared PR check runs the extension from the PR's target revision.

GitHub Pages serves the root of `gh-pages`. Publication generates the shared
explorer and JSON exports alongside the binary map, version, and changelog.
The [NPC database plugin](crowdmap/plugins/achaea-npc-database/) carries over
the published `Map/denizen.json` for NPC search while the old update service
is unavailable. The old explorer's `Map/mapExport.js` and `Map/colors.js`
are retired at cutover. `Map/current.js` stays published, and the shared
explorer accepts `?area=14` for the previous starting area.

The organization Actions event policy must allow `pull_request_target` for
the Danger, JSON diff, and visual diff callers. Visual diff uses the
organization's three named Cloudinary credentials.
