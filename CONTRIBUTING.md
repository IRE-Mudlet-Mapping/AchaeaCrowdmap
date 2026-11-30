# Contributing map updates

Target pull requests at `development`. For each map update:

1. Save your Mudlet map as the binary file `map` and upload it to `Map/map`.
2. Add a short description to `Map/changelog.txt`.
3. Increase the number in `Map/version.txt` by one.
4. Describe the affected areas in the pull request.

The platform generates the JSON exports and explorer files automatically. Use
these three source files when following the
[browser upload walkthrough](https://github.com/IRE-Mudlet-Mapping/AchaeaCrowdmap/wiki/Updates).

## Checks and publication

The [Crowdmap Platform](https://github.com/IRE-Mudlet-Mapping/CrowdmapPlatform)
provides shared Danger validation, textual and visual map diffs, and export
validation. Achaea adds its own Danger rules and NPC database plugin.

Merges to `development` publish the shared explorer and map downloads to
`gh-pages`. Maintainers can also run **Publish map artifacts** from Actions
on `development`.
