# Announcing Actix Web v4.0

The Actix Web team is proud to announce v4.0 of the popular Rust web framework.

This has been a large effort over ~600 commits by 57 contributors and we thank each and every one of them for contributing. We also thank our users for being patient and understanding during the extended beta period.

Actix Web framework prides itself on being powerful, pragmatic, and fast. We think that this release

## Key Changes

- Full compatibility with Tokio v1 ecosystem including `#[tokio::main]` support.
- Make `actix-http` more lean. This crate underpins Actix Web, containing our HTTP/1 implementation and lower-level HTTP handling.
- API refinements, generally to increase expressiveness and developer productivity.
- Reducing the number of paper-cuts and non-obvious behavior in specific APIs.
- Vastly improved documentation on a large number of key items.

The [migration guide] has explanations and diffs showing how to update. It is worth reading at least the items marked with a warning emoji because these show behavioral changes and will not surface compiler errors. Changelogs for `actix-http` and `actix-web` contain the complete, exhaustive list (~400 entries) of changes.

## Looking Foward

The first couple of point releases for the v4 cycle are largely planned out. Many of the items slated for inclusion are already available in the [`actix-web-lab`] crate.

[migration guide]: https://github.com/actix/actix-web/blob/master/actix-web/MIGRATION-4.0.md
[`actix-web-lab`]: https://crates.io/crates/actix-web-lab