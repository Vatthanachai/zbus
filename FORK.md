# zbus 5.19.0 with the fix of RUSTSEC-2026-0724

This branch, `rusty-explorer-5.19`, is for [Rusty Explorer](https://github.com/Vatthanachai/rusty-explorer), which takes it with
`[patch.crates-io]`, pinned to a commit. `main` follows https://github.com/z-galaxy/zbus and has no changes.

It starts at 7518d73d, the commit zbus 5.19.0 was published from.

## Why

A message whose header has a field with an unknown code, or an unknown flag, made zbus stop reading from the connection: the app
was cut off from D-Bus until it was started again. zbus fixed it in 6.9.0 only, and the crates GPUI's Linux layer and
accessibility use (`accesskit_unix`, `atspi`, `ashpd`, `oo7`) need zbus 5.

## Changes, all in `zbus/`

- `src/message/field_code.rs`, `src/message/fields.rs`: a field with an unknown code is skipped; the code 0 is still an error
  (as in https://github.com/z-galaxy/zbus/pull/2251).
- `src/message/header.rs`: an unknown flag is left out, as in zbus 6.0. The test is `unknown_field_or_flag_is_ignored`.
- `Cargo.toml`: `zvariant`, `zbus_names` and `zbus_macros` come from crates.io, so that a program has one `zvariant` only.

## Rules

- Do not delete or rewrite commits that Rusty Explorer has pinned, and keep the repository public: its builds fetch them.
- The branch is no longer needed once every crate above takes zbus 6.9 or later.
