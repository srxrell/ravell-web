# Ravell Web

Ravell is a social storytelling app for publishing stories, discovering authors, replying to posts, and interacting with a community. This repository contains the Flutter Web deployment build of Ravell.

For the application source code, see [`srxrell/ravell_flutter`](https://github.com/srxrell/ravell_flutter).

## Features

- Stories feed with **Seeds** and **Branches**
- Story creation and editing
- Replies and comments
- Hashtags and Markdown content
- Story drafts with autosave
- Story and author search
- Category and date filters
- User profiles and subscriptions
- Achievements and streaks
- Favorites and story sharing

## Deployment Contents

This repository contains the generated Flutter Web output, including the app entry point, JavaScript bundle, Flutter runtime files, icons, and web app manifest. It is intended to be hosted as a static website; it is not the Flutter source project.

To deploy, publish the repository's web files to a static web host and serve `index.html` from the site root. The build currently uses `/` as its base path, so hosting it under a subdirectory requires rebuilding the Flutter app with the matching `--base-href` value.

## Updating the Web Build

Make application changes in [`srxrell/ravell_flutter`](https://github.com/srxrell/ravell_flutter), then generate and publish a fresh Flutter Web build. For local Flutter development and build instructions, refer to that repository's README.

## Notes

- The generated bundle is not intended for manual source-code development; update the Flutter project and regenerate the build instead.
- The application depends on the Ravell backend. Backend configuration belongs in the Flutter source project.
- The web manifest currently identifies the app as `readreels`; update the Flutter web configuration and regenerate the build if the installed app name should be changed to Ravell.
