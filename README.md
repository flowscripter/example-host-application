# example-host-application

[![version](https://raw.githubusercontent.com/flowscripter/example-host-application/badges/version.svg)](https://github.com/flowscripter/example-host-application/releases)
[![build](https://github.com/flowscripter/example-host-application/actions/workflows/release-bun-executable.yml/badge.svg?branch=main)](https://github.com/flowscripter/example-host-application/actions/workflows/release-bun-executable.yml?query=branch%3Amain+is%3Asuccess)
[![coverage](https://raw.githubusercontent.com/flowscripter/example-host-application/badges/coverage.svg)](https://github.com/flowscripter/example-host-application/blob/badges/coverage.md)
[![license](https://raw.githubusercontent.com/flowscripter/example-host-application/badges/license.svg)](https://github.com/flowscripter/example-host-application/blob/main/LICENSE)

> Example host application for
> [dynamic-plugin-framework](https://github.com/flowscripter/dynamic-plugin-framework)

## Binary Executable Usage

**NOTE**: The binaries are 10's of megabytes in size as the entire Bun runtime
is included.

#### MacOS

Via [Homebrew](https://brew.sh/):

`brew install flowscripter/tap/example-host-application`

#### Linux

In a terminal:

`curl -fsSL https://raw.githubusercontent.com/flowscripter/example-host-application/main/script/install.sh | sh`

#### Windows

Via [Winget](https://github.com/microsoft/winget-cli):

`winget install Flowscripter.example-host-application`

#### Manual Install

You can download and extract the binary zip files from the
[releases](https://github.com/flowscripter/example-host-application/releases)
page.

## Functional Tests

Refer to [functional_tests/README.md](functional_tests/README.md)

## Development

Install dependencies:

`bun install`

Test:

`bun test`

Run:

`bun run index.ts`

Compile binary:

`bun build index.ts --compile --outfile /tmp/example-host-application`

Format:

`bun fmt`

Format check:

`bun fmt --check`

Lint (warnings fail the check):

`bun lint --max-warnings=0 index.ts src/ tests/`

Formatting and linting use Bun's built-in `bun fmt` and `bun lint` with their default style and rules. Lint warnings fail the check, as they do in CI.

## Documentation

Refer to the
[dynamic-plugin-framework](https://github.com/flowscripter/dynamic-plugin-framework)
for an overview of what this example is demonstrating.

## Design Records

- [Architecture decision records](design/adr/) for decisions specific to this repo
- [Change specs and plans](design/changes/) from the agentic development workflow

## License

MIT © Flowscripter
