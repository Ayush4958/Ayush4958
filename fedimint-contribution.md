# My Contributions to the Fedimint Organization

Contributions span three repositories under the `fedimint` org: fedimint-sdk, fedimint-observer, and fedimint-sdk-ffi.

---

### Repo: `fedimint/fedimint-sdk`

#### Pull Requests

##### Merged
* [#545](https://github.com/fedimint/fedimint-sdk/pull/545) - Fixed Swift SDK merge queue build failure by declaring `Views` as an explicit source directory in the iOS demo project.
* [#524](https://github.com/fedimint/fedimint-sdk/pull/524) - Added single-ABI Nix derivation support and an opt-in `ANDROID_TARGETS=arm64` selector to accelerate local Android development iteration.
* [#523](https://github.com/fedimint/fedimint-sdk/pull/523) - Optimized CI merge queue by skipping Android test runs when changes do not affect Android code.
* [#503](https://github.com/fedimint/fedimint-sdk/pull/503) - Scoped CI change detection in `detect-changes` so full test runs only trigger on core pipeline modifications.
* [#501](https://github.com/fedimint/fedimint-sdk/pull/501) - Prepared `@fedimint/sdk-web` for npm release with automated packaging, tarball integrity verification, and release pipeline test suites.
* [#472](https://github.com/fedimint/fedimint-sdk/pull/472) - Exposed federation discovery APIs and default Nostr relays through UniFFI bindings for cross-language SDK consumers.
* [#471](https://github.com/fedimint/fedimint-sdk/pull/471) - Implemented a Nostr relay client enabling dynamic SDK federation discovery via Nostr events.
* [#470](https://github.com/fedimint/fedimint-sdk/pull/470) - Added Nostr NIP-87 discovery data types, JSON parsers, and local development fixtures for federation announcement handling.
* [#463](https://github.com/fedimint/fedimint-sdk/pull/463) - Removed the deprecated legacy `fedimint-client-uniffi` crate following the transition to the unified FFI architecture.
* [#435](https://github.com/fedimint/fedimint-sdk/pull/435) - Resolved federation state synchronization issues and improved invoice creation/handling UX in the `vite-core` example app.
* [#429](https://github.com/fedimint/fedimint-sdk/pull/429) - Added an error message shown when wallet status is checked before joining a federation.
* [#428](https://github.com/fedimint/fedimint-sdk/pull/428) - Replaced the generic guardian timeout with a dedicated wait timeout specifically for the scanner.
* [#395](https://github.com/fedimint/fedimint-sdk/pull/395) - Wired up devimint integration tests to run as part of the mapped CI workflow.
* [#389](https://github.com/fedimint/fedimint-sdk/pull/389) - Implemented storage for federation metadata along with a facade for consensus projection.
* [#357](https://github.com/fedimint/fedimint-sdk/pull/357) - Implemented a proper end-to-end onboarding flow for the SDK.
* [#328](https://github.com/fedimint/fedimint-sdk/pull/328) - Added a missing `blurred` CSS class so the mnemonic is properly hidden/obscured in the UI.
* [#327](https://github.com/fedimint/fedimint-sdk/pull/327) - Fixed errors from `MnemonicManager` that were being silently swallowed, mapping them to clear, user-friendly messages in the Vite demo.
* [#324](https://github.com/fedimint/fedimint-sdk/pull/324) - Fixed checksum verification in the Expo plugin by using a cross-platform crypto approach instead of a platform-specific one.
* [#321](https://github.com/fedimint/fedimint-sdk/pull/321) - Added SHA-256 checksum verification for binaries downloaded by the SDK, to ensure integrity/security.
* [#309](https://github.com/fedimint/fedimint-sdk/pull/309) - Updated CI so that React Native builds are triggered whenever the `core/types` package changes, fixing a gap where such changes weren't being tested.

##### In Review / Open
* [#555](https://github.com/fedimint/fedimint-sdk/pull/555) - Handled stored client state when `Sdk::forget_federation` quiesces a federation with no live client handle.
* [#525](https://github.com/fedimint/fedimint-sdk/pull/525) - Isolated AVD names, emulator ports, Appium instances, and screenshot artifacts across `v1` and `v2` Android E2E tests.

#### Issues Created
* [#380](https://github.com/fedimint/fedimint-sdk/issues/380) - T4 FFI Shape Spike.
* [#326](https://github.com/fedimint/fedimint-sdk/issues/326) - Reported that in the Vite example app, all SDK validation errors were swallowed and surfaced only as a generic "Operation failed".
* [#325](https://github.com/fedimint/fedimint-sdk/issues/325) - Reported a bug where the mnemonic eye (show/hide) button does not blur the text.
* [#322](https://github.com/fedimint/fedimint-sdk/issues/322) - Reported that checksum verification in the Expo plugin fails on Windows because it relies on Unix-only tools (`shasum` / `cut`).
* [#311](https://github.com/fedimint/fedimint-sdk/issues/311) - Proposed optimizing and consolidating PR workflows using dynamic path filtering.
* [#307](https://github.com/fedimint/fedimint-sdk/issues/307) - Reported that changes to the `packages/core` package weren't triggering React Native CI checks on PRs (later fixed via PR #309).

---

### Repo: `fedimint/fedimint-observer`

#### Pull Requests

##### Merged
* [#166](https://github.com/fedimint/fedimint-observer/pull/166) - Resolved non-canonical invite codes and direct Federation ID hex queries in home search.

#### Issues Created
* [#163](https://github.com/fedimint/fedimint-observer/issues/163) - Reported that federation search fails for valid invite codes and federation IDs.

---

### Repo: `fedimint/fedimint-sdk-ffi`

#### Pull Requests

##### Merged
* [#14](https://github.com/fedimint/fedimint-sdk-ffi/pull/14) - Fixed an issue with the SDK path during host compilation and added a new CI workflow (Nic).
* [#13](https://github.com/fedimint/fedimint-sdk-ffi/pull/13) - Fixed linker errors that were occurring in the CI build pipeline.
