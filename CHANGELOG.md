# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.5.2] - 2026-12-22

### Changed
- Bump `flutter_appauth` from 13.2.0 to 13.3.0.
- Bump `flutter_secure_storage` from 10.0.0 to 11.2.0.
- Bump `shared_preferences` from 2.5.5 to 2.5.6.

## [1.5.1] - 2026-09-14

### Added
- Add optional `loginHint` parameter to login method (#92). Thanks @FelipeQueFez for the PR.

### Changed
- Bump `flutter_appauth` from 11.0.0 to 12.0.0.
- Migrate example app to built-in Kotlin.
- Migrate example app to UIKit scene-based life cycle.

## [1.5.0] - 2026-02-26

### Added
- Add `externalUserAgent` parameter to `KeycloakConfig` for iOS/macOS authentication customization (#74).
- Support for `ExternalUserAgent` enum with three options:
  - `asWebAuthenticationSession` (default): Uses ASWebAuthenticationSession APIs.
  - `ephemeralAsWebAuthenticationSession`: Uses ephemeral sessions for enhanced privacy.
  - `sfSafariViewController`: Uses SFSafariViewController to avoid system prompts during logout.
- Add `docker-compose.yaml` file to run Keycloak container.

### Fixed
- Handle "token_failed" error by automatically logging the user out if the session is killed on the server (#57).
- Disallow multiple concurrent call operations (#72).

### Changed
- BREAKING: Configuration is now a required parameter to the `initialize` method. Refer to the example for the changes.
- The `getUserInfo` method will return the cached user information if the request fails or is offline (#41).

### Removed
- Deprecated `updateToken` method.
- All test files since users must log in via the webview which is untestable.