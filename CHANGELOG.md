# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog][keep-changelog]
and this project adheres to [Semantic Versioning][semver].

## [Unreleased]

## [1.3.6] - 2026-12-18

### Fixed

- Allow composer/installers ^2.4. Versions below 2.4.0 are affected by a security advisory (GHSA-cq4x-wmwc-7frq), so Composer refuses to install them.

## [1.3.5] - 2026-02-22

- TMS-1244: Add a translation

## [1.3.4] - 2025-04-23

- TMS-1095: Add disable pagination & layout fields for combined-events-list template

## [1.3.3] - 2025-02-24

- Add a check for event dates

## [1.3.2] - 2024-10-28

- TMS-1075: Redipress 2 query fix

## [1.3.1] - 2024-04-18

- TMS-1024: Add text after recurring manual event dates

## [1.3.0] - 2024-03-26

- TMS-968:
    - Add recurring event fields to manual events
    - Add recurring event logic to events component, combined event search & combined event listing

## [1.2.0] - 2024-02-01

- TMS-977: Add combined events search page-template.

## [1.1.0] - 2023-11-21

- TMS-974: Add recurring events to lists as single item.

## [1.0.5] - 2023-10-09

- TMS-978: Remove automatic line breaks from event description

## [1.0.4] - 2023-10-04

- TMS-976: Fix manual events query for combined-events-list page template

## [1.0.3] - 2023-10-04

- TMS-978: Add classes to single manual-event description

## [1.0.2] - 2023-08-30

- TMS-964: Use new Eventz api.

## [1.0.1] - 2023-06-22

- Remove assets and webpack config from the plugin.

## [1.0.0] - 2023-06-21

- First stable version.


[keep-changelog]: http://keepachangelog.com/en/1.0.0/
[semver]: http://semver.org/spec/v2.0.0.html
