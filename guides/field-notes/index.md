# Build Field Notes

Download a text file, restore a draft after closing the app and require an unlock before opening the draft.

## Lessons

1. [Download a file and verify its contents](/guides/field-notes/network-request/index.md)

   Start an HTTP download from a button and display the file after the host verifies its digest.

2. [Save and restore a draft](/guides/field-notes/session-files/index.md)

   Save an edited note to a file and read it back after a reload.

3. [Lock and unlock the workspace](/guides/field-notes/local-access/index.md)

   Build a lock screen that checks the unlock result before allowing anyone to restore a draft.

## What the three checkpoints do {#what-you-will-build}

First, ask the browser to download the brief served with this guide and display it after checking its digest. Next, save a note to a file and restore it after a reload. Finally, add a lock screen so the draft opens only after a successful unlock.

## Run the examples {#what-to-bring}

Open the lesson previews to run the scene from `examples/field-notes`. When serving the docs yourself, use HTTPS or a loopback address so the browser can open the origin-private file system. [File System specification](https://fs.spec.whatwg.org/)

## Decide what survives a reload {#what-to-carry-into-your-app}

The preview writes the draft to storage. It keeps the unlocked state in memory so a reload requires another unlock. Each command updates the screen when the host returns a result.
