# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.6.0] - 2026-12-31

### Changed
- Root and dummy `Gemfile` pins move `recording_studio` from `~> 7.8` at tag `v7.8.0` to `~> 7.17` at tag `v7.17.0`, and `flat_pack` from `~> 0.2` at tag `v0.2.0` to `~> 0.5` at tag `v0.5.42`. These are development and dummy dependencies. The gemspec still requires `recording_studio` `>= 7.0` and `< 8.0`. Runtime gemspec constraints are unchanged.
- Security: lockfile-only dependency updates (`action_text-trix` 2.1.21, `bcrypt` 3.1.22, `bootsnap` 1.27.1, `brakeman` 8.1.1, `crass` 1.0.10, `devise` 5.0.4, `image_processing` 2.3.4, `kamal` 2.13.0, `msgpack` 1.8.8, `net-ssh` 7.3.11, `nokogiri` 1.20.0, `puma` 8.2.1, `rack` 3.2.9, `rdoc` 8.2.0, `simplecov` 1.3.3, `websocket-driver` 0.9.2, `websocket-extensions` 0.3.0). Dummy `image_processing` pin moves from `~> 1.2` to `~> 2.0` because `~> 1.2` cannot reach the patched 2.x line.
- Ruby 3.3.14 (.ruby-version) for CVE-2026-132825.

### Upgrade notes
- Hosts already on `recording_studio` `>= 7.0` and `< 8.0` do not need a gemspec change.
- Development checkouts that follow these pins need Recording Studio `v7.17.0` and FlatPack `v0.5.42`.
- Dummy Tailwind scans the FlatPack 0.5.42 checkout.

## [0.5.0] - 2026-11-19

### Changed
- Root and dummy `Gemfile` pins move `recording_studio` to `~> 7.8` at tag `v7.8.0` and `flat_pack` to `~> 0.2` at tag `v0.2.0`. The gemspec still requires `recording_studio` `>= 7.0` and `< 8.0`.
- Dummy sign-in card uses `background:` and sidebar items use `text:`, which FlatPack 0.2 requires.

### Upgrade notes
- Hosts MUST run the Recording Studio 7.4, 7.5 and 7.7 migrations if they have not.
- flat_pack 0.2.0 is supported; hosts moving to 0.2 must remove the manual `flat_pack/heroicons` importmap pin and any `flat-pack--icon` controller registration.
- Development checkouts that follow these pins need Recording Studio `v7.8.0` and FlatPack `v0.2.0`.

## [0.4.2] - 2026-11-18

### Changed
- Root and dummy `Gemfile` pins move `recording_studio` to tag `v7.7.1` and `flat_pack` to tag `v0.1.378`. The gemspec still requires `recording_studio` `>= 7.0` and `< 8.0`. No host changes needed.

### Upgrade notes
- Development checkouts that follow these pins need Recording Studio `v7.7.1` and FlatPack `v0.1.378`. Hosts already on `recording_studio` `>= 7.0` and `< 8.0` do not need a gemspec change.

## [0.4.1] - 2026-11-17

### Changed
- Root and dummy `Gemfile` pins move `recording_studio` to tag `v7.4.0`. No host changes needed.

## [0.4.0] - 2026-11-16

Removes the unused per-gem hook registry. Icon registration is unchanged. The gemspec still requires `recording_studio` `>= 7.0` and `< 8.0`.

### Removed
- `RecordingStudioIcons::Hooks`, `RecordingStudioIcons.configuration.hooks`, and the `hooks_registered` key in `Configuration#to_h`.
- Engine initializers `recording_studio_icons.before_initialize` and `recording_studio_icons.after_initialize`. `load_config` still merges host config. It no longer runs an `on_configuration` hook.
- `docs/gem_template/HOOKS.md`.

### Upgrade notes
- `RecordingStudioIcons::Hooks`, `configuration.hooks`, and the `hooks_registered` key in `configuration.to_h` are removed.
- Hosts with boot-time code should use a normal Rails initializer.
- Service hooks live in `RecordingStudio.configuration.hooks` (core >= 7.1).

## [0.3.0] - 2026-11-15

Requires Recording Studio 7.0 or newer, and below 8.0. The icon registry API is unchanged.

### Changed
- Gemspec dependency is `recording_studio` `>= 7.0`, `< 8.0`. `rails` stays `>= 8.1.0`.
- Root and dummy `Gemfile` pins move `recording_studio` to tag `v7.0.0`. `flat_pack` stays tag `v0.1.366`. Lockfiles were regenerated.
- Dummy copies Recording Studio's `root_recording_id` events migration so event rows match core 6.9 and later.

### Upgrade notes
- Hosts need Recording Studio 7.0.0 or newer, and below 8.0.
- This gem does not create roots. Host code that created a root with `RecordingStudio.root_recording_for` now only finds one. Create it with `RecordingStudio.create_root_recording!`.

## [0.2.1] - 2026-11-05

Lockfiles pick up Rails 8.1.4.1 and the matching sanitizer/SSH floors.

### Changed
- Root and dummy `Gemfile.lock` files resolve Rails `8.1.4.1`. Dummy also locks `net-ssh` `7.3.8`.

## [0.2.0] - 2026-11-04

Engine screens use Recording Studio's default layout. The gem now depends on
`recording_studio` `>= 6.3.0`.

### Added
- `recording_studio` `>= 6.3.0` in the gemspec. The root `Gemfile` pins Recording Studio tag `v6.3.0` and the same FlatPack tag the dummy already uses (`v0.1.341`) so Bundler can resolve `recording_studio`'s `flat_pack` requirement. Dummy pins are unchanged.
- `RecordingStudioIcons.configuration.layout`, default `nil`. `nil` uses `RecordingStudio.configuration.layout`, then `recording_studio/default_layout`. `false` skips a layout. A String is a layout name. A callable is invoked as `call(controller:)` and must return a String, `nil`, or `false`.

### Changed
- Engine `ApplicationController` calls `recording_studio_layout { RecordingStudioIcons.configuration.layout }` instead of `layout "application"`.
- The engine home view sets `content_for :title` and `content_for :subtitle` so the default layout renders one page title. The old in-page heading and description text is gone. The page is title and subtitle only.

### Upgrade notes
- Hosts need Recording Studio 6.3.0 or newer.
- Leave `layout` unset to keep the shared default. Set a layout name, `false`, or `->(controller:) { ... }` on this gem alone. `RecordingStudio.configure { |c| c.layout = ... }` still overrides every surface that did not set its own layout.
- Replace `layout "application"` or `layout "recording_studio/default_layout"` on a host controller that renders these screens with `recording_studio_layout`.

## [0.1.3] - 2026-11-04

Dummy app pins Recording Studio and FlatPack to current git tags so the lockfile
resolves Rails 8.1.4. The icon registry API is unchanged.

### Changed
- Dummy `Gemfile` pins `recording_studio` to tag `v6.3.0` and `flat_pack` to tag `v0.1.341`.
- Regenerated root and dummy `Gemfile.lock` files so Bundler resolves Rails 8.1.4.
- Dummy Recording Studio config matches 6.3.0 (`include_children` removed; `Workspace`, `Folder`, and `Page` declare `recording_studio_recordable`).
- Dummy Access demo row resolves the type name as a string because Access is no longer in core.
- Dummy demo table uses FlatPack Table `style: :plain` (inline CSS `style:` is no longer valid).

### Upgrade notes
- Hosts do not need to change. The public registry API is unchanged.
- Dummy-app development should `bundle install` in `test/dummy` after pulling this version so the tagged Recording Studio and FlatPack sources match the lockfile.

## [0.1.2] - 2026-11-02

Hygiene for the icon registry tests, dummy docs, and coverage artifacts. Icon resolution and rendering behavior are unchanged.

### Changed
- Updated the README to document the actual `recording_studio_icons:install` generator flow, generated initializer, engine helper integration, and hook lifecycle.
- Clarified that `docs/gem_template/` is archival template documentation and does not describe the current `RecordingStudioIcons` public API or setup.
- Replaced stale migration notes with a current repository-status summary.
- `IconReference` shares one private `blank?` helper for class and instance checks.
- Dummy README matches the demo (built-in `:heroicons` only).
- Root Gemfile comment names `recording_studio_icons.gemspec`.
- Registry isolation in tests now saves the original singleton in `test/test_helper.rb` and restores it on teardown.

### Removed
- Stopped tracking root and dummy coverage reports. `.gitignore` now covers `coverage/`.

### Upgrade notes
- Hosts do not need to change. The public registry API is unchanged.

## [0.1.1] - 2026-09-03

Cloud Agent Builds for this gem now match Billing 0.9.13. The icon registry,
renderers, and dummy demo are unchanged.

### Added
- `.cursor/fetch-skills.sh`, `.cursor/install.sh`, `.cursor/start.sh`, and
  `.cursor/environment.json` for Cloud Agent boot. Install skips apt,
  ruby-build, db:prepare, and tailwind when Ruby, bundle, and Postgres are
  already usable. A skippable provision failure does not fail the Build.
  Fetch-skills always runs last. Start only brings PostgreSQL up.

### Upgrade notes
- No host or schema changes. Rebuild the Cloud Agent environment with Draft
  off so Build loads the pack.

## [0.1.0] - 2025-12-04

### Added
- Initial release
- Configuration-driven icon registry for normalized type names
- Direct default and override icon registries with fallback resolution
- Structured `IconReference` and `ResolutionResult` value objects
- Built-in Heroicons renderer plus pluggable renderer registry support
- Rails engine integration with host-app config merge and view helper support
- Install generator for host applications and a dummy app demo
- Basic test suite with Minitest

[Unreleased]: https://github.com/bowerbird-app/recording_studio_icons/compare/v0.6.0...HEAD
[0.6.0]: https://github.com/bowerbird-app/recording_studio_icons/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/bowerbird-app/recording_studio_icons/compare/v0.4.2...v0.5.0
[0.4.2]: https://github.com/bowerbird-app/recording_studio_icons/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/bowerbird-app/recording_studio_icons/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/bowerbird-app/recording_studio_icons/compare/v0.3.0...v0.4.0
[0.2.0]: https://github.com/bowerbird-app/recording_studio_icons/compare/v0.1.3...v0.2.0
[0.1.3]: https://github.com/bowerbird-app/recording_studio_icons/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/bowerbird-app/recording_studio_icons/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/bowerbird-app/recording_studio_icons/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/bowerbird-app/recording_studio_icons/releases/tag/v0.1.0
