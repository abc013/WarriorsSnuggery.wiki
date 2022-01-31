# Workflows
## Creating a new Release
1. Update the release number in the `settings.cs`
2. Draft a release containing the binaries for `windows`, `linux` and `mac`
3. Make sure the [[Changelog]] is up to date
4. Update wiki [[Home]] accordingly
5. Publish!
## Upgrading to new .NET version
1. Upgrade to new .NET Version
2. Update `Readme` accordingly
3. Make sure to also update all `PublishProfile`s (both in `WarriorsSnuggery.Game` and `WarriorsSnuggery.Docs`)
4. Make sure building and publishing still works
5. Update the GitHub Actions Workflows