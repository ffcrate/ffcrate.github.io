# Expo Print → FFCrate

Library · Partial coverage

1,333,689 npm · expo-print downloads for 2026-11-26 – 2026-12-02. [Source of indicator](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-print)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `printAsync({ uri }), PDF` | `ffcrate-print::pdf, Source` |
| `printToFileAsync, html, margins` | Preparation of PDF and staged publish |

## Port the feature

Separate document generation, PDF preview and print. For a finished PDF, open a system dialog, export HTML to PDF by separate server or platform.

### Print PDF and documents

Transfer the source as verifiable Source, and consider the result as a systemic response.

`print.rs`

```rust
#[cfg(feature = "document-services")]
use ffcrate::{
    print,
    system::{Reply, Request, Source, Status},
};

#[cfg(feature = "document-services")]
fn print_order(path: &str) -> Option<Request> {
    let document = Source::new(path)?;
    Some(print::pdf(52, &document, "Orders"))
}

#[cfg(feature = "document-services")]
fn print_result(reply: &Reply) -> &'static str {
    match reply.status {
        Status::Ready => "Print request accepted",
        Status::Cancelled => "Cancelled",
        _ => "Printing unavailable",
    }
}

#[cfg(feature = "document-services")]
fn print_command(path: &str) -> Option<ffcrate::WindowCommand> {
    Some(print_order(path)?.into())
}
```

**Check your changes**

Check to cancel the system dialog and PDF with multiple pages.

### HTML output and temporary file

Save the HTML print template in a suitable PDF generator. Before printing, save the temporary file and check its integrity.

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

Compare fields, page breaks, and offline image loading.

## Verify the result

Check the A4 and letter, field size, cancellation and failure of the selected printer.

## What FFCrate supports

Universal HTML browser layout in PDF is not included in ffcrate-print.

[FFCrate documentation](/api/#ffcrate-print) · [Primary source](https://docs.expo.dev/versions/latest/sdk/print/)
