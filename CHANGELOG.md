# Changelog

All notable changes to FabBar will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- `FabBarAction(onHold:)` — a press-and-hold calls the host instead of presenting `menu`, for an app
  that offers the same choices in a view of its own. The menu's entries stay VoiceOver custom actions
- `.fabBar(isCovered:)` — the bar stands down for a screen pushed over the tab, while the tab's
  content keeps the room `.fabBarSafeAreaPadding()` reserves. With `isVisible` for that, a list
  scrolled to its end lost the room, was clamped back, and came out from under the pushed screen
  short of where it was left
- `FabBarAction(foregroundColor:)` — the FAB icon's colour, white by default. An app whose accent is
  light in dark mode passes a dynamic colour so the icon keeps its contrast against the tinted glass

### Changed
- **Breaking:** `.fabBar()` no longer hides itself at regular width. Where the bar belongs is the
  caller's decision, and the size class does not answer it: a foldable's inner display is a wide
  phone screen that wants the bar, and an iPad in Slide Over is a narrow one that does not. Callers
  relying on the old behavior pass `isVisible: horizontalSizeClass == .compact`.
- The bar is capped at 420pt wide and centred beyond that, so the tabs and the FAB stay within a
  thumb's reach on a screen wider than any phone

## [1.1.0] - 2026-02-24

### Changed
- Accent color now clips to the glass indicator position in real time, matching native tab bar behavior during drag

## [1.0.2] - 2026-02-24

### Changed
- Inject content views directly into segment subtrees for proper Liquid Glass magnification, replacing the overlay-based tab rendering
- Support dynamic tab changes (count, order, identity)
- Leading-align tabs with fixed segment width when fewer than 3 tabs, matching native tab bar behavior
- Improved alignment and font weight for more accurate reproduction of the native tab bar

## [1.0.1] - 2026-01-26

### Fixed
- Fix tab staying dimmed after sheet dismissal

## [1.0.0] - 2026-01-23

Initial release.
