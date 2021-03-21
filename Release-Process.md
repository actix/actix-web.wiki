## Prepare:
1. Update version number in `Cargo.toml`.
1. Update dependent crates in repo with new version.
    1. Check deps.rs for crates with outdated or known-vulnerable version ranges.
1. Give release number and date to unreleased section of changelog (and re-add unreleased section).
1. Update badge versions in README(s).
1. Submit merge request with updated files.

## Tag:
1. Create new release on GitHub.
1. Use format `{short_pkg_name}-v{version}` for tag. Eg. `http-v2.0.0-beta.1`
1. Use format `{pkg_name}: v{version}` for release name: Eg. `actix-http: v2.0.0-beta.1`
1. Use updated version changelog as release notes.
1. Mark as pre-release if alpha/beta/pre release.

## Release:
1. `rm Cargo.lock`
1. Navigate to package directory (`cargo publish` doesn't support `--package` option).
1. `cargo clean`
1. `cargo publish --dry-run`
1. `cargo publish`