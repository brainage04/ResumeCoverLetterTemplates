# Contact links

`pdfinfo -url` lists `mailto:candidate@example.com` for both files.

## Sub-features

- `contact`: Inspect the email link in each document header.

## How to get to it (user POV)

Inspect the email link in each document header.

## Driving it with pdfLaTeX

Preconditions: Complete Launch in `skill://verify-application-pdfs`.

- **Check the result.** `pdfinfo -url` lists `mailto:candidate@example.com` for both files.

## Gotchas

Visible link text does not prove the annotation target.
