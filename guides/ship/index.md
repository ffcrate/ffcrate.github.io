# Verify and ship Night Signal

Run the UI tests, build the desktop executable and export the first screen to HTML.

## Lessons

1. [Test search, navigation and playback](/guides/ship/verify/index.md)

   Run the scene with Testkit, then check sound and keyboard input in the running app.

2. [Build a desktop release](/guides/ship/desktop-release/index.md)

   Build Night Signal with its covers and audio, then check the dependencies for your release target.

3. [Export the first screen to HTML](/guides/ship/web-host/index.md)

   Render the same Rust scene to HTML and compare the file with a live session in the browser.

4. [Check the phone layout and native input](/guides/ship/mobile-host/index.md)

   Try the compact player in the browser, then check system keyboard and navigation in the native Storybook.

## Start with the completed example {#starting-point}

Use the `playback` checkpoint in the repository. It includes the complete app, so you can start here without taking the course. [Build Night Signal](/guides/start/)

## What each lesson checks {#host}

Start with the behavior tests. The desktop lesson builds an executable with the audio and covers. The web lesson exports the initial scene as HTML. On mobile, compare the phone preview with system input in the native Storybook.

## Test on the host you will ship {#boundary}

The headless tests exercise the search and back navigation. For release, inspect the dependency graph with your exact target and features, then check playback and keyboard focus in the installed app.
