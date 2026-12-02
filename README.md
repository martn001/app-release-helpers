# app-release-helpers
Repository contains workflows that helps with automatically releasing new app versions towards distributions centrums.

## Todo
- [ ] ...

VERSION=$GITHUB_REF_NAME    BUILD=$GITHUB_RUN_NUMBER

## Ideas (that needs to be refined)
- Validate all required secrets before running workflows?
- Summary user commits, to auto generate defaukt release logs in store?
- Auto generate versionName instead manual input?
- Validate versionName with App Store and Play Store, fail before creating a build?
- Documentation: Readable diagram for workflows
- Add flutter deployment
- Add ReactNative deployment
- Workflow health monitoring, monitor errors, warnings and logs
- Slack messaging, simply add Slack to auto receive updates (about what?)
