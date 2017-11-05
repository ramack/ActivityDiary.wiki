For a new release finish this checklist
* Check all issues associated with the next milestone
* update versionCode and versionName in app/build.gradle
* create a git tag
    git tag vX.Y
    git push origin vX.Y
* check README if updates are needed
* for alpha-2: add automated release info (#21), later update it
* build/Generate Signed APK
* publish new version in GPlay (f-droid should be done automatically)