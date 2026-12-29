# Package entries

Add packages to `packages.yml`. GitHub repositories use the same name under
JuliaBayes. Only public repositories get source and issue links.

Add packages outside JuliaBayes to `wider.yml`, with `wider: true` and a
`repository` URL. They appear under "Wider ecosystem" without release data or
feeds, and need no entry in `releases.yml`. An optional `maintainers` list of
`{ name, github }` entries (with `github` optional) shows maintainers who are
not linked through `about/people/`.

Add an object with `"release-package": "PackageName.jl"` to `releases.yml`, then
run `node src/package-releases.mjs` from the project root. This uses your GitHub
CLI login to fetch the latest stable GitHub release. Repositories without one
fall back to their highest `vX.Y.Z` or `X.Y.Z` Git tag. Tag dates appear only
when the tag records one.

`releases.yml` uses JSON syntax, which is valid YAML. Commit the snapshot so
local renders work offline. Preview and publish builds refresh it, and the
publish workflow runs daily. API errors fail the update without replacing the
snapshot. Packages without a stable release or version tag show that explicitly.
Private or unavailable repositories show no source links or release metadata,
even when the local GitHub login can access them.

The same command builds `releases.xml` and the feeds in `releases/` from the
full public GitHub release history, excluding drafts and prereleases. GitHub
release IDs keep entries stable across edits and across feeds. Commit the RSS
snapshots for offline renders. Blog and news posts use a separate feed at
`news/index.xml`. Run `node src/check-feeds.mjs _site` after rendering to
check every feed.

Commit the generated `package-feeds.opml` alongside the RSS snapshots. The
sitewide `feeds.opml` bundles the blog and news feed with the combined release
feed.
