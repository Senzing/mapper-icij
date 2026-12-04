# Changelog

All notable changes to this project will be documented in this file.

The changelog format is based on [Keep a Changelog] and [CommonMark].
This project adheres to [Semantic Versioning].

## [Unreleased]

### Changed in Unreleased

- Records use the FEATURES-array shape of the Entity Specification: every feature (record type, primary name,
  addresses, countries, group associations, relationship anchor and pointers) is one object in FEATURES; only scalar
  payload is left at the root.
- REL_POINTER_KEY is written as a string, matching the REL_ANCHOR_KEY it points at.
- A node id repeated across node files anchors every one of its records on the bare node id, so relationships reach
  them all (previously the `<id>-<n>` repeats could not be pointed at).
- The sqlite work database is created next to the output file and removed afterwards (`-d` keeps it), never in the
  input folder.
- Empty values (missing roles, dates or names) are no longer written.
- Python 3.11 or higher is required.

### Fixed in Unreleased

- icij_config_updates.g2c works on Senzing SDK 4.4: it creates the USED_FROM_DT / USED_THRU_DT elements and attaches
  them to REL_POINTER before adding the REL_POINTER_FROM_DATE / THRU_DATE attributes.
- Relationships to nodes that are only in nodes-others.csv are written. They were silently dropped before (2,278 in
  the release generated 2026-09-09).
- A blank (whitespace-only) name or address is no longer written as a feature.

### Added in Unreleased

- pandas is declared as the runtime dependency in pyproject.toml and pinned in the `test` dependency group.
- End-to-end tests (`tests/test_icij_mapper.py`), including the `-a` and `-d` options, and a CI workflow that runs
  them on Python 3.11, 3.12 and 3.13 against a pinned commit of Senzing/mapper-base.

## [1.0.0] - yyyy-mm-dd

### Added to 1.0.0

- Initial content

[CommonMark]: https://commonmark.org/
[Keep a Changelog]: https://keepachangelog.com/
[Semantic Versioning]: https://semver.org/
