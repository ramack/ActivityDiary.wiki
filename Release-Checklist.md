For a new release finish this checklist
* update versionCode and versionName in app/build.gradle
* check all issues associated with the next milestone and clsoe the milestone on github
* check README if updates are needed
* check for needed updates in [User Manual](https://github.com/ramack/ActivityDiary/wiki/Usage)
* check localization and request updates from contributors
* create new screenshots
* update meta data in ActivityDiary/app/src/main/play (so far a status is in "fulldescription")
* drop summary of changes since last revision into a file called whatsnew in each locale folder and in the release notes on github
* update translations in crowdin
* create a tag
    `git tag vX.Y.Z`
    `git push origin vX.Y.Z`
    beta versions shall have "-beta" suffix, which will prevent f-droid to include it
* create release note from [github tag](https://github.com/ramack/ActivityDiary/tags)
* build/Generate Signed APK (and publish it to GPlay) by `./gradlew publishGplayRelease`, f-droid should be automated by tagging
* for stable releases check the box in Google Play Console to push that beta version to the stable track