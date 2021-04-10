The dependency URI's allowed in the settings can be:

## Steam Workshop links
* `steam://url/CommunityFilePage/1680840999`
* `https://steamcommunity.com/sharedfiles/filedetails/?id=1680840999`

## GitHub Releases

* `github:///drok/TransferBroker[/branch]`

The branch is optional. If specified, only releases on that specific branch will be used. Most mods will omit the branch. It is useful to allow side-by-side versions of the same mod, for instance to run a city with a `/beta` release, and another with the `/stable` release. Releases from different branches are automatically conflicting, so only one will be enabled at a time. Examples: `/release`, `/beta`, `/testing`

## Namespace.Type

This form of URI is only valid for the **conflicts** list, whereby mods identified by the namespace/type of the `IUserMod` type are marked as incompatible:

* `app:///IncompatibleNamespace.IncompatibleMod`


