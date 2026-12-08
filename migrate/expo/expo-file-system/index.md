# Expo FileSystem → FFCrate

Library · Partial coverage

17,230,652 npm · expo-file-system downloads for 2026-11-26 – 2026-12-02. [Source of indicator](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-file-system)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `File, Directory, Paths` | ffcrate-files, directory type and staged write |
| `downloadFileAsync, DownloadResumable` | ffcrate-transfer, HTTP Range, log |

## Port the feature

Take ffcrate-files for paths, ffcrate-blob for segments, and ffcrate-transfer for docking. On each OS, divide private, cache, shared, and share-sheet imports.

### Paths and records File/FileSystem

Separate documents, cache and temporary files. Save staging in the destination directory so that the atomic publication works within the file system.

`staged_file.rs`

```rust
use std::{fs, io, path::Path};

fn validate_and_publish(
    staged: &Path,
    destination: &Path,
    verify: impl FnOnce(&Path) -> io::Result<()>,
) -> io::Result<()> {
    verify(staged)?;
    fs::File::open(staged)?.sync_all()?;
    fs::rename(staged, destination)
}
```

**Check your changes**

Simulate the validation error and make sure the final file has not changed.

### Download, pause and resumption

Save the boot ID and check ETag/Range before docking. Do not call blocking transport when building the UI.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**Check your changes**

Restart in the middle of the download and check the final hash.

## Verify the result

Check cancellation, cache validators, SHA-256 and resumption after restart, separately test system URIs.

## What FFCrate supports

The Web uses a browser model and save downloads. Local paths and SAF URIs behave differently.

[FFCrate documentation](/api/#ffcrate-files) · [Primary source](https://docs.expo.dev/versions/latest/sdk/filesystem/)
