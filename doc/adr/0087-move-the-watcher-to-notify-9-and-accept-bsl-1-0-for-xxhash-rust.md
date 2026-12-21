# 0087. Move the watcher to notify 9 and accept BSL-1.0 for xxhash-rust

Date: 2026-12-21

## Status

Proposed. Amends [ADR 0047](0047-notify-watcher-registration.md) (the `notify` version).

## Context

ADR 0047 pinned `notify` 8.2 because 9.0 was a release candidate. 9.0 is released (9.0.1,
2026-12-19), and Dependabot proposed it (PR #29). Two things break: `notify::ErrorKind` is now
`#[non_exhaustive]` and gains `WatchStartFailed` (an FSEvents stream that cannot be created or
started, which 8.2 reported as `Generic`), and `notify` now depends on `xxhash-rust` (used by its
`PollWatcher`, which site-preview does not use), licensed BSL-1.0, which `deny.toml` did not allow.

## Decision

- `preview-adapter-fs` depends on `notify` 9.0.0 or later, with the features ADR 0047 names.
- `WatchStartFailed`, and any kind a later `notify` adds, map to `WatchFault::Unavailable`, the
  category `Generic` already had, so a watcher that cannot start degrades as before. Pinned by
  `should_map_notify_errors_to_categories_when_converted`.
- `deny.toml` accepts BSL-1.0 for the `xxhash-rust` crate only, and `about.toml` accepts it for
  the notices. BSL-1.0 is permissive (OSI and FSF approved) and asks for no notice in binaries.
- Registration stays as ADR 0047 decides, re-opening each watched directory through the root
  capability and re-watching after a withdrawal. `notify` 9 adds `IN_DONT_FOLLOW` to a watch
  that does not follow links, which narrows the case ADR 0047 guards against, but the guard is
  kept: it does not depend on the backend.

## Consequences

- The fixes of 9.0 apply: inotify keeps the watch of a recreated path and reports deletions it
  missed under a linked recursive watch; FSEvents drops events from before a registration.
- A new BSL-1.0 dependency elsewhere still fails `cargo deny`.
- ADR 0047's notes on 8.2 (no `IN_DONT_FOLLOW`, the FSEvents panic on a non-UTF-8 path) describe
  the earlier version; the refusal of a non-UTF-8 root on macOS stays.
