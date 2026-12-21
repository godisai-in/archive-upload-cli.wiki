# PDF to archive.org command line tool

[Problem statement](https://github.com/tossconf/TossHack26-ProblemStatements/issues/10) | [Issues](https://github.com/godisai-in/archive-upload-cli/issues) | [Project board](https://github.com/orgs/godisai-in/projects/12)

This is the intended approach. It is a starting point: change it through discussion on an issue.

## What we are building

One command that publishes a PDF to archive.org and adds its link to a static site.

## Intended approach

1. Accept a local path or a link. Download links to a temporary file and check that it really is a PDF.
2. Require title, author, language and licence before uploading.
3. Use the `internetarchive` library with the user's own `ia configure` credentials.
4. Search for an existing item before uploading.
5. Update the site through a pull request, never by pushing directly.
6. Provide `--dry-run` so students can work without uploading.

## Design

```mermaid
flowchart LR
    A[Path or link] --> B[Fetch and check PDF]
    B --> C[Validate metadata]
    C --> D{Already on archive.org}
    D -- yes --> E[Stop and show the link]
    D -- no --> F[Upload]
    F --> G[Site adapter]
    G --> H[Pull request]
```

The site adapter is a separate module, so the listing format can change without touching the upload code.

## Sample workflow

```bash
archive-upload https://example.org/book.pdf --title "Book title" --author "Author" --language tam --licence cc-by-sa --dry-run
```

```mermaid
sequenceDiagram
    actor User
    participant CLI
    participant IA as archive.org
    participant Repo as Site repository
    User->>CLI: Link and metadata
    CLI->>CLI: Download and check
    CLI->>IA: Search for duplicates
    CLI->>IA: Upload
    IA-->>CLI: Item link
    CLI->>Repo: Branch with the new entry
    CLI-->>User: Item link and pull request link
```

## Plan

| Stage | Issues | Done when |
|---|---|---|
| Decide the target | [1](https://github.com/godisai-in/archive-upload-cli/issues/1) | Site and file format are agreed |
| Input | [2](https://github.com/godisai-in/archive-upload-cli/issues/2), [3](https://github.com/godisai-in/archive-upload-cli/issues/3) | Bad files and missing metadata are refused |
| Publish | [4](https://github.com/godisai-in/archive-upload-cli/issues/4), [5](https://github.com/godisai-in/archive-upload-cli/issues/5) | A test item is uploaded once |
| Site and release | [6](https://github.com/godisai-in/archive-upload-cli/issues/6), [7](https://github.com/godisai-in/archive-upload-cli/issues/7) | Pull request opened and tool installable |

## Open questions

- Which site and listing file should be updated?
- Which archive.org collection should test uploads go to?
- Who confirms that a book may legally be uploaded?
