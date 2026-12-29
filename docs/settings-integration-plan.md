# TV Settings Integration Plan

Target branch: `integration/latest-ui-preserve-features`

## Objective
Port the TV-friendly, four-section Settings navigation from
`feature/tv-multiplatform-foundation` into the fuller feature set on
`feature/kids-mode-category-discovery`, without removing existing settings
or changing playback, source, activation, or network behavior.

## Existing settings inventory to preserve
- App language and saved language preference.
- IPTV sources and playlists, including inline add/manage entry points.
- Playback resume preference, playback engine selection, and watch-history
  management.
- Kids Mode enablement, parent PIN create/change/remove flows, content allow/block
  rules, exit-PIN verification, and parental schedule.
- Display zoom/aspect behavior and interface scale.
- Accessibility: high contrast and remote-focus highlight.
- Network: auto-reconnect preference, Android TV auto-start, and internet test.
- Updates: release link and startup update-check information.
- Backup/export and restore; preserve the encrypted source-store boundary.
- Storage: cache size, clear temporary cache, and reset interface settings.
- Sleep timer.
- Premium code save and OATEC website entry.
- About OATEC refresh/status and app exit.

## UI integration requirements
- Use the four-section side navigation pattern from the newer Settings design.
- Keep every existing control and dialog reachable under an appropriate section.
- Keep content area scrollable and ensure focus can move between navigation and
  content using a TV remote.
- Provide a visible selected-section state and predictable initial focus.
- Preserve existing callbacks, preference keys, persistence, and confirmation
  dialogs. Do not silently change HTTP/network behavior.

## Validation gates
1. Compare Settings state declarations, callbacks, and dialogs before/after.
2. Verify each inventory item remains reachable and wired to its original action.
3. Run Android unit tests and `:app:assembleDebug`.
4. Test remote focus/navigation and screen scrolling on TV-sized layout.
5. Only then publish a candidate APK. Do not merge into `main` until reviewed.
