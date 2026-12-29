# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Documentation standardised to the unified layout: README restructured (Overview / Features / Requirements / Installation / Usage / Examples / Safety / Logging & Exit Codes), badge row reduced to the standard set, and this CHANGELOG plus CONTRIBUTING.md introduced. (2026-12-29)
- Repository organization pass: README Project Structure now documents every root folder (cert, config, docs, images, src, xaml) and how the entry point, constants, settings, embedded XAML, and certificate output fit together. (2026-12-29)
- Removed `xaml/PSWrap.embedded.xaml`: a duplicate of `xaml/PSWrap.xaml` (identical except one trailing blank line) that no code references; the runtime UI comes from the copy embedded in `src/UiLoader.ps1` with `xaml/PSWrap.xaml` as fallback. (2026-12-29)
- `docs/ABOUT.md`: corrected the Author and License fields to match the repository (Mohammad Abdelkader Omar, MIT License). (2026-12-29)

> For the project history before this file was introduced, see the Git commit history.
