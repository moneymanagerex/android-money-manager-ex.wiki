As the release process is getting more and more complex, here is a handy list to assist any person performing it:

- Update the translations from Crowdin 
  - Upload new strings for translation
  - Download translations made since the last build
- <s>Set the build type to Release (Build -> Select Build variant)</s> This is done automatically
- Update the version number in build.gradle
- Update the changelog in the app.
- Create a new Tag in source control after committing all changes, naming it the next version number.
- Build the new signed .apk for distribution

# Publishing the binaries

The app is to be published on
- [Releases on GitHub](https://github.com/moneymanagerex/android-money-manager-ex/releases): create a Release on GitHub with the latest .apk file. Copy the changelog items.
- Google Play ([developer console](https://play.google.com/apps/publish))
- Amazon ([developer console](https://developer.amazon.com/home.html))
- Update the [demo app](https://appetize.io/) with the latest build.

## Release Notes

- [Milestone on GitHub](https://github.com/moneymanagerex/android-money-manager-ex/milestones). Set the current version number in the version page on GitHub. A version contains all the linked issues on GitHub.
- [Twitter](https://twitter.com/mmexforandroid)
- www.moneymanagerex.org

# Schedule 

The suggested release schedule is 
- weekly, for Beta versions
- monthly, for Release versions
but it will depend on the number and type of changes contained.