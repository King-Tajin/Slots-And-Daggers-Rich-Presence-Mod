# Changelog

## 0.6.1

- Prepared for Thunderstore release.

## 0.6.2

- Changed mod logo.
- Created a build script for Thunderstore releases.

## 0.6.3

### Changed
- Pinned the DiscordRichPresence dependency to version 1.6.1.70
- Config descriptions are clearer, and numeric settings now have valid ranges

### Fixed
- Repeated errors are now logged once each instead of only the first one

## 0.6.4

### Fixed
- The Thunderstore package now only includes DiscordPresence.dll, DiscordRPC.dll and Newtonsoft.Json.dll instead of every DLL in the build output.
