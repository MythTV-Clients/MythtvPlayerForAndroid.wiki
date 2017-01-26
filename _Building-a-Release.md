These instructions are to be followed for preparing a release to the Google Play Store, Amazon App Store, etc.

## Prerequisites
* Verify all GitHub Issues for a Milestone have been completed
  * If outstanding issues exist, then these need to be moved to another Milestone

## Update local `develop` branch
The local `develop` branch needs to be updated to the latest remote `develop` branch. All outstanding issues need to be resolved, per the above prerequisites, for the intended release Milestone. This also includes all outstanding Pull Requests intended for the Milestone.

* Checkout the develop branch

  `git checkout develop`

  `git pull`

* Handle any merge conflicts

## Prepare a local release branch
This must be initiated from the `develop` branch as it will contain code for all existing completed issues. This branch will also be used to flush out any last minute bugs that might have surfaced from testing.

* Create a `release` branch

  On GitHub, create a release branch from the `develop` branch
  * From the `Code` view on the `develop`, search for `release/[version number]`
  * Click the Create Branch button when displayed

  `git checkout -b release/[version number] origin/develop`

* Update the version details

  Edit `build.gradle`
  Update the values for:
    allProjects -> 
      ext -> 
        androidVersionCode
        androidVersionName

* Update any screenshot
  * Make sure they are placed in the appropriate device-type directory under `/metadata/[language code]`
  * Always update the Navigation Drawer and About screenshots to reflect the new version of the application for promotional screenshots
* Create a changelog
  * Create a changelog file: `/metadata/[language code]/changelogs/[androidVersionCode].txt
  * Add all git changelog details to the file
  * Commit the change to the `release` branch
* Adjust any other details for any of the other supported languages under `/metadata`
  * Commit the changes to the `release` branch
* Commit these values to the branch

## Build a Release
This action needs to occur in the root of the project. **Note that the correct signing key needs to have been previously established in the local gradle configuration files or the build will not produce a valid APK for uploading to the Google Play Store.**

* Tag the release

  `git tag -a mythtv-player-[androidVersionName] -m 'Release of mythtv-player-[androidVersionName]'`

* Assemble the release

  `./gradlew clean assembleRelease`

* Push changes and tags to the remote `release` branch

  `git push`

  `git push --tags`

* Create a Pull Request on GitHub to merge the `release` branch to the `develop` branch

* Use Fastlane Supply to issue the release to the Google Play Store
  * Fastlane Supply can update all metadata, including changelogs and screenshots

  `fastlane supply --json_key=[path to json file] --skip_upload_apk -p org.mythtv.android`

  * Fastlane Supply can be used to upload the APK, artwork and screenshots, and Google Play Store listing details.

  `fastlane supply --json_key=[path to json file] --apk path/to/apk -p org.mythtv.android`

  * Verbose output: `--verbose`
  * Skip options: `--skip_upload_apk`, `--skip_upload_metadata`, `--skip_upload_images`, `--skip_upload_screenshots`
  * Deploy to Alpha, Beta or Production: `-a` or `--track`
    * production
    * beta
    * alpha
* Merge the Release Tag to `master`

  `git checkout master`

  `git merge --no-ff mythtv-player-[androidVersionName]`

  `git push`

  `git checkout develop`

  `git merge master`

* Create a Release on GitHub
  * Use the interface to create a Release from the newly created tag
  * Upload the APK to the Release
  * Update the changelog for the Release
