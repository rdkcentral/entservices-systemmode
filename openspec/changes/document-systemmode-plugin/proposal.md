# Proposal

## Why

The SystemMode Thunder plugin (`org.rdk.SystemMode`) has no OpenSpec contract. Its behavior is only described by the generated `SystemMode.md` API reference and the L2 tests, and the two disagree on enum casing. A single baseline spec gives the plugin a testable, reviewable contract.

## What Changes

- Add a baseline spec for the SystemMode plugin covering the four interface methods (`requestState`, `getState`, `clientActivated`, `clientDeactivated`).
- Capture behavior beyond the API reference: automatic registration of plugins that expose the device-optimize state activator interface, persistence of state and registered clients, the default `video` state, and replay of the current state to clients that register after a state has been requested.
- Record `DEVICE_OPTIMIZE` (upper case) as the `systemMode` contract and `video`/`game` as the `state` values, following the code and L2 tests rather than the lower-case `device_optimize` shown in `SystemMode.md`.
- No code changes.

## Capabilities

### New Capabilities
- `system-mode`: System mode state management for the SystemMode plugin, including state requests and queries, client registration, persistence, and automatic client discovery.

### Modified Capabilities

## Impact

- Affected specs: new `openspec/specs/system-mode/spec.md` after sync.
- Source reference: `plugin/SystemMode.cpp`, `plugin/SystemModeImplementation.cpp`, `Tests/L2Tests/tests/SystemMode_L2Test.cpp`, `SystemMode.md`.
- No runtime, API, or dependency impact.
