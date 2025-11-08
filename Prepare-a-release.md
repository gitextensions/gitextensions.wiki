GitExtensions uses [semantic versioning](http://semver.org) for its releases. The basic workflow proceeds as follows.

1. General development work is performed on the **master** branch. During this time, new features may be added to the product.
2. In preparation for a release, a new branch is created with the name **release/<em>major</em>.<em>minor</em>**. For example, the branch **release/\<latest version\>** was created in preparation for the \<latest version\> release. These release branches are *feature frozen*; only small bug fixes are allowed to be added to one of these branches.

## Working on version

1. Work on the new version takes place in the `master` branch
2. Merge all PR that ready for new version
3. Create milestone for new version
4. Assign bugs (especially all regressions), features to that milestone
5. Update 3rd party tools (PuTTY remains - to be removed)
6. Fix all issues in milestone or move them to milestone 'Next version' if necessary

## Preparing to release

1. Freeze `master` branch for all PR's that add/change localized strings - that means do not accept any PRs that modify strings.
2. Bump up the version in the master branch
3. Create branch `release/3.x` in GitExtensions
4. Announce on [Transifex](https://www.transifex.com/git-extensions/git-extensions/announcements/) that new version is ready to ship in two(?) weeks. Remind that only the language in which the "User Interface (master)" translated 95% or more will be added in the installer.

## Release RC (after couple of weeks from step 2)

1. Build GE branch `master` with version equal or compatible to RC (for GE Extensibility used by Plugin Manager)
1. Bump version of Plugin Manager, build it and create a pre-release
1. Merge `master` into `release/x.y`
1. Create branch `release/x.y` in GitExtensionsDoc
1. To pull latest translations from Transifex website run the following:

    ```bash
    cd <project root> && .\setup\transifex\DownloadTransifexTranslations.ps1
    ```

1. Do a high level review of the updated translations
1. Review changes in `Setup\Product.wxs`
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
