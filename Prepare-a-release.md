GitExtensions uses [semantic versioning](http://semver.org) for its releases. The basic workflow proceeds as follows.

1. General development work is performed on the **master** branch. During this time, new features may be added to the product.
2. In preparation for a release, a new branch is created with the name **release/<em>major</em>.<em>minor</em>**. For example, the branch **release/\<latest version\>** was created in preparation for the \<latest version\> release. These release branches are *feature frozen*; only small bug fixes are allowed to be added to one of these branches.

## Working on version

1. Work on the new version takes place in the `master` branch
1. Merge all PR that ready for new version
1. Create milestone for new version
1. Assign bugs (especially all regressions), features to that milestone
1. Update 3rd party tools (PuTTY remains - to be removed)
1. Fix all issues in milestone or move them to milestone 'Next version' if necessary

## Preparing to release

1. Freeze `master` branch for all PR's that add/change localized strings - that means do not accept any PRs that modify strings.
1. Bump up the version in the master branch
1. Create branch `release/7.x` in GitExtensions
1. Announce on [Transifex](https://app.transifex.com/git-extensions/git-extensions/) that new version is ready to ship in two(?) weeks. Remind that only the language in which the "User Interface (master)" translated 95% or more will be added in the installer.

## Prepare GitExtensions.Extensibility

1. Update [GitExtensions.Extensibility](https://github.com/gitextensions/gitextensions.extensibility)
repo with new versions, according to semver rules.
This can be done before GE is released.
1. Update [Plugin Manager](https://github.com/gitextensions/gitextensions.pluginmanager)
repo, possibly also .net changes needed. The latest release in GitHub is included in
the Git Extensions packages.
1. Update [Plugin template](https://github.com/gitextensions/gitextensions.plugintemplate)
repo.
Note that the plugin is not currently not visible in the UI so a real plugin like
[Gerrit](https://github.com/gitextensions/GitExtensions.GerritPlugin)
may be used to verify functionality.
A plugin can use `GitExtensionsReferenceSource`: `AppVeyor` before GE is released,
should switch back to `GitHub` when GE is released.

## Release RC (after couple of weeks from step 2)

1. Build GE branch `master` with version equal or compatible to RC
1. Verify that Plugin Manager is released (see above).
1. Merge `master` into `release/x.y`
1. Create branch `release/x.y` in GitExtensionsDoc
1. To pull latest translations from Transifex website run the following:

    ```bash
    cd <project root> && .\setup\transifex\DownloadTransifexTranslations.ps1
    ```

1. Do a high level review of the updated translations
1. Review changes in `Setup\Product.wxs` - particularly provide all needed `.gif` files
1. Create documentation version on [Read the Docs](https://readthedocs.org/projects/git-extensions-documentation/) site. See [wiki](Update-documentation-for-the-next-release#manage-readthedocs)
1. Update `src/app/GitUI/Resources/ChangeLog.md` with the local file generated using

    ```bash
    cd <project root>\setup\installer && .\Prepare-Release.ps1 -milestone <number>
    ```

1. Update copyright year if needed
1. Commit and push the release branch
1. Check the installer
1. Set `ARTIFACT_SIGNING_ENABLED` to `true` at <https://ci.appveyor.com/project/gitextensions/gitextensions/settings/environment>
1. Rebuild the commit
1. Set `ARTIFACT_SIGNING_ENABLED` back to `false`
1. Approve the signing request on <https://app.signpath.io/Web/7c19b2cf-90f7-4d15-9b12-1b615f7c18c4/Home/Dashboard>
1. Download the signed archive (The name of the Zip does not change.)
1. Create a pre-release and upload the signed binaries (and let GH create a tag vx.y.z)
1. Give users the release candidate to test it

## Release final version

1. Update version date in `src/app/GitUI/Resources/ChangeLog.md` and port it to master branch
1. Declare the pre-release as latest release on GH
1. Update the 'latest' branch for GitExtensionsDoc to point to the release documentation. See [wiki](Update-documentation-for-the-next-release#manage-readthedocs)
1. If after week no critical error reported update version and link in `configdata` branch for autoupdater
1. Update `README.md` on master branch
   * version number in section `Downloads`
