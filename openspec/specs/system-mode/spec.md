# system-mode Specification

## Purpose

Defines the SystemMode Thunder plugin, which holds the device's current system mode state, accepts requests to change it, and propagates the state to registered client plugins.

## Overview
The SystemMode plugin (`org.rdk.SystemMode`) holds the device's current system mode state, accepts requests to change it, and propagates the state to registered client plugins. The only supported system mode is `DEVICE_OPTIMIZE`, with the states `video` and `game`.

## Description
The plugin is a Thunder module that exposes the `ISystemMode` interface over JSON-RPC and COM-RPC. Other plugins that implement `IDeviceOptimizeStateActivator` act as clients: they are registered either explicitly through `clientActivated` or automatically when they activate, and they receive a request carrying the new state whenever `requestState` succeeds. The current state and the registered client callsigns are persisted so that they survive a plugin restart. This spec was derived from the plugin source, the L2 tests and the generated `SystemMode.md` API reference.

## Requirements

### Requirement: Plugin identity and availability
The plugin SHALL be exposed as `org.rdk.SystemMode` with API version 1.0.0, SHALL require the `Platform` precondition, and SHALL NOT start automatically unless autostart is enabled by build configuration.

#### Scenario: Default activation
- **WHEN** the plugin is built with default configuration
- **THEN** it is registered under the callsign `org.rdk.SystemMode` and is not autostarted

#### Scenario: Implementation fails to load
- **WHEN** the plugin implementation cannot be instantiated within the activation timeout
- **THEN** activation fails with the message "SystemMode plugin could not be initialised" and no JSON-RPC methods remain registered

### Requirement: Supported system modes and states
The plugin SHALL support the system mode `DEVICE_OPTIMIZE` with the states `video` and `game`. The interface SHALL accept `systemMode` values in upper case as in `DEVICE_OPTIMIZE`.

#### Scenario: Valid system mode and state
- **WHEN** a request uses `systemMode` `DEVICE_OPTIMIZE` and `state` `video` or `game`
- **THEN** the request is processed as valid

#### Scenario: Casing differs from the API reference
- **WHEN** `SystemMode.md` shows `device_optimize` as an example `systemMode` value
- **THEN** the contract remains `DEVICE_OPTIMIZE`, and the API reference is treated as inconsistent with it

### Requirement: Default state
The plugin SHALL report `video` as the state of `DEVICE_OPTIMIZE` when no state has been requested since the persisted state store was created.

#### Scenario: First start
- **WHEN** the plugin starts and no persisted state exists
- **THEN** `getState` for `DEVICE_OPTIMIZE` returns `video`

#### Scenario: Persisted store has no state
- **WHEN** the plugin starts and the persisted store exists but holds no current state
- **THEN** the current state is set to `video`

### Requirement: Request a state
`requestState` SHALL change the current state of the given system mode to the requested state, notify every registered client of the new state, and return success.

#### Scenario: Successful request
- **WHEN** `requestState` is called with `DEVICE_OPTIMIZE` and `game`
- **THEN** the call returns success, every registered client receives a request with the state `GAME`, and `getState` returns `game`

#### Scenario: State transitions
- **WHEN** `requestState` is called with `video`, then `game`, then `video`
- **THEN** `getState` returns `video`, `game`, `video` after each call respectively

#### Scenario: Invalid state
- **WHEN** `requestState` is called with a state that is not `video` or `game`
- **THEN** the call fails with a general error and the current state is unchanged

#### Scenario: Invalid system mode
- **WHEN** `requestState` is called with a `systemMode` other than `DEVICE_OPTIMIZE`
- **THEN** the call fails with a general error and the current state is unchanged

#### Scenario: No clients registered
- **WHEN** `requestState` is called while no client is registered
- **THEN** the call returns success and the state is updated

### Requirement: Query the current state
`getState` SHALL return the current state of the given system mode.

#### Scenario: State after request
- **WHEN** `requestState` succeeded with `DEVICE_OPTIMIZE` and `game` and `getState` is then called with `DEVICE_OPTIMIZE`
- **THEN** the result contains `state` equal to `game`

#### Scenario: Invalid system mode
- **WHEN** `getState` is called with a `systemMode` other than `DEVICE_OPTIMIZE`
- **THEN** the call fails with a general error

### Requirement: State persistence
The plugin SHALL persist the current state and the list of registered client callsigns across plugin restarts in `/tmp/SystemMode.txt`.

#### Scenario: State survives plugin restart
- **WHEN** the plugin is deactivated and reactivated without the persisted store being removed
- **THEN** `getState` returns the state that was current before deactivation

#### Scenario: Persisted clients restored
- **WHEN** the plugin starts and the persisted store lists client callsigns for `DEVICE_OPTIMIZE`
- **THEN** each listed client is registered again as if `clientActivated` had been called for it

### Requirement: Register a client
`clientActivated` SHALL register the plugin identified by `callsign` as a client of the given system mode, so that it receives state requests. Registration SHALL be idempotent per callsign.

#### Scenario: Client registered
- **WHEN** `clientActivated` is called with a callsign of an active plugin that implements the device-optimize state activator interface and `systemMode` `DEVICE_OPTIMIZE`
- **THEN** the call returns success and the client receives later state requests

#### Scenario: Repeated registration
- **WHEN** `clientActivated` is called twice for the same callsign and system mode
- **THEN** both calls return success and the client is registered once

#### Scenario: Plugin lacks the interface or is unreachable
- **WHEN** `clientActivated` is called for a callsign that cannot be reached or does not implement the interface
- **THEN** the call returns success and no client is registered

#### Scenario: Empty callsign
- **WHEN** `clientActivated` is called with an empty callsign
- **THEN** the call returns success and no client is registered

#### Scenario: Unknown system mode
- **WHEN** `clientActivated` is called with a `systemMode` other than `DEVICE_OPTIMIZE`
- **THEN** the call returns success and no client is registered

### Requirement: Replay state to late-joining clients
After a state has been requested since the plugin started, a client that registers SHALL immediately receive a request carrying the current state.

#### Scenario: Registration after a request
- **WHEN** `requestState` succeeded with `game` and a client is then registered via `clientActivated`
- **THEN** the client receives a request with the state `GAME`

#### Scenario: Registration before any request
- **WHEN** a client is registered and no state has been requested since the plugin started
- **THEN** the client receives no state request on registration

### Requirement: Deregister a client
`clientDeactivated` SHALL remove the client identified by `callsign` for the given system mode so that it no longer receives state requests.

#### Scenario: Client removed
- **WHEN** `clientDeactivated` is called for a registered callsign
- **THEN** the call returns success and the client receives no later state requests

#### Scenario: Client not registered
- **WHEN** `clientDeactivated` is called for a callsign that was never registered
- **THEN** the call returns success and nothing changes

#### Scenario: Unknown system mode
- **WHEN** `clientDeactivated` is called with a `systemMode` other than `DEVICE_OPTIMIZE`
- **THEN** the call returns success and nothing changes

### Requirement: Automatic client discovery
While active, the plugin SHALL observe the activation and deactivation of other plugins and SHALL register or deregister each plugin that implements the device-optimize state activator interface as a `DEVICE_OPTIMIZE` client.

#### Scenario: Compatible plugin activates
- **WHEN** another plugin that implements the device-optimize state activator interface becomes active
- **THEN** it is registered as a `DEVICE_OPTIMIZE` client without an explicit `clientActivated` call

#### Scenario: Incompatible plugin activates
- **WHEN** a plugin that does not implement the interface becomes active
- **THEN** it is ignored

#### Scenario: Registered plugin deactivates
- **WHEN** a registered plugin is deactivated
- **THEN** it is deregistered as a `DEVICE_OPTIMIZE` client

#### Scenario: SystemMode deactivates
- **WHEN** the SystemMode plugin is deactivated
- **THEN** it stops observing other plugins and unregisters its JSON-RPC methods

## Architecture / Design
High-level architecture: the plugin is made of two components (modules) in two layers, plus a notification sink and a helper library.

- **Plugin layer (component 1)**: `SystemMode` in `plugin/SystemMode.h` and `plugin/SystemMode.cpp`. It is the in-process plugin. It implements `PluginHost::IPlugin` and `PluginHost::JSONRPC`, registers the JSON-RPC methods, and watches plugin activation and deactivation through the nested `PluginStateNotification` sink.
- **Implementation layer (component 2)**: `SystemModeImplementation` in `plugin/SystemModeImplementation.h` and `plugin/SystemModeImplementation.cpp`. It implements `Exchange::ISystemMode` and is created through the Thunder root mechanism. It owns the registered client map, the persisted state store and a COM-RPC communicator client used to open client plugins.
- **Notification sink**: calls `clientActivated` and `clientDeactivated` on the implementation with `DEVICE_OPTIMIZE` when a plugin implementing `IDeviceOptimizeStateActivator` activates or deactivates.
- **Transport**: JSON-RPC and COM-RPC calls reach the plugin layer; the implementation reaches clients over a COM-RPC transport on the Thunder communicator socket.
- **Helper library**: the persisted store is read and written through the shared `UtilsString` helper functions (`Utils::String::updateSystemModeFile`, `Utils::String::getSystemModePropertyValue`), which are outside this repository.
- **Module declaration**: `plugin/Module.h` and `plugin/Module.cpp` define the Thunder module name `Plugin_SystemMode`.
- The client map is protected by an admin lock, and client calls and releases are made outside the lock.

Component diagram:

```
  JSON-RPC / COM-RPC caller
            |
            v
   SystemMode (IPlugin, JSONRPC)  <--- plugin Activated / Deactivated
            |
            v
   SystemModeImplementation (ISystemMode)
       |                    |
       v                    v
  /tmp/SystemMode.txt   IDeviceOptimizeStateActivator clients
```

## External Interfaces
- Callsign `org.rdk.SystemMode`, versioned callsign `org.rdk.SystemMode.1` in JSON-RPC calls.
- `requestState`: params `systemMode` (`DEVICE_OPTIMIZE`) and `state` (`video` or `game`); result is null.
- `getState`: param `systemMode`; result object with `state` (`video` or `game`).
- `clientActivated`: params `callsign` and `systemMode`; result is null.
- `clientDeactivated`: params `callsign` and `systemMode`; result is null.
- No events are triggered by any method.
- Clients are called through `IDeviceOptimizeStateActivator::Request` with the state string `VIDEO` or `GAME`.
- Persisted store: `/tmp/SystemMode.txt`.\n\nExample request and response (from `SystemMode.md`, with the `systemMode` casing used by the code):\n\n```json\n{\"jsonrpc\": \"2.0\", \"id\": 3, \"method\": \"org.rdk.SystemMode.requestState\", \"params\": {\"systemMode\": \"DEVICE_OPTIMIZE\", \"state\": \"video\"}}\n{\"jsonrpc\": \"2.0\", \"id\": 3, \"result\": null}\n```\n

## Performance
No throughput or latency targets are defined for this plugin. The timing limits below are taken from the code and tests.

- Activation: `Initialize` waits up to 5000 ms for the implementation to be created.
- Client connection: `clientActivated` waits up to 3000 ms to open a connection to the client plugin.
- State change: `requestState` returns after the clients are called and the state is stored. Clients adjust asynchronously, so a caller cannot assume a completed transition on return.
- Locking: client calls and releases are made outside the admin lock so that a slow client does not block other callers.
- Test measure: the L2 tests poll `getState` every 100 ms for up to 3000 ms (`WaitForState`, `WaitForStateJsonRpc`) and fail if the expected state is not seen in that time.
- Measured results: no benchmark or profiling results are recorded for this plugin.

## Security
- Access control: the plugin performs no authentication or authorization of its own. JSON-RPC callers must be authorized by the Thunder framework's security configuration (for example access tokens), which is outside this plugin.
- Threat: any caller allowed to invoke the methods can change the system mode state, or register and deregister clients. The callsign supplied to `clientActivated` is used to open a connection to that plugin.
- Threat: the persisted store `/tmp/SystemMode.txt` is read at startup, and its callsigns are re-registered. A local user who can write the file can add callsigns that the plugin then connects to.
- Input handling: `systemMode` and `state` must match the supported values, otherwise the request is rejected or ignored as described in the requirements. The `callsign` is not validated beyond being non-empty.
- Mitigation in place: a client is registered only if the callsign opens and implements `IDeviceOptimizeStateActivator`.
- Validation: the L2 tests send invalid system modes, invalid states and empty callsigns; the repository includes a Coverity build script (`cov_build.sh`). No dedicated security tests exist.

## Versioning & Compatibility
- Versioning scheme: semantic versioning with major, minor and patch numbers, defined by `API_VERSION_NUMBER_MAJOR`, `API_VERSION_NUMBER_MINOR` and `API_VERSION_NUMBER_PATCH` in `plugin/SystemMode.cpp`. The current version is 1.0.0.
- JSON-RPC calls use the versioned callsign `org.rdk.SystemMode.1`.
- Compatibility: the only compatibility rule is the major version in the callsign. No backward or forward compatibility guarantees beyond that are defined.
- Migration: no migration or upgrade path is defined. The persisted store has no format version, so a format change would need a migration step.
- Changes are recorded in `CHANGELOG.md` and `plugin/CHANGELOG.md`.

## Conformance Testing & Validation
- Automated test suite: the L2 tests in `Tests/L2Tests/tests/SystemMode_L2Test.cpp` run in CI through `.github/workflows/L2-tests.yml`. They cover COM-RPC and JSON-RPC calls: state requests, state transitions, `getState`, client registration and deregistration, idempotent registration, invalid system modes and states, empty callsigns, and the default state when the persisted store has no current state.
- Requirement coverage: the L2 tests exercise the state request, state query, client registration, client deregistration, late-joiner replay and default state requirements. No L2 test checks the plugin identity requirement, state restoration after a restart, or automatic client discovery directly.
- L1 tests: `.github/workflows/L1-tests.yml` exists, but `RDK_SERVICES_L1_TEST` is `OFF` and `Tests/L1Tests` contains only a `CMakeLists.txt`, so no L1 tests run.
- How to run: `Tests/README.md` describes running the L1 and L2 tests locally with `act` and `.github/workflows/tests-trigger.yml`.
- Results: the L2 workflow writes the GoogleTest results as JSON with and without Valgrind (`rdkL2TestResultsWithoutValgrind.json`, `rdkL2TestResultsWithValgrind.json`) and uploads them with the Valgrind log as CI artifacts.

## Covered Code
- plugin/SystemMode.cpp:
    - SystemMode::SystemMode
    - SystemMode::~SystemMode
    - SystemMode::Initialize
    - SystemMode::Deinitialize
    - SystemMode::Information
    - SystemMode::Deactivated
    - SystemMode::PluginStateNotification::Activated
    - SystemMode::PluginStateNotification::Deactivated
    - SystemMode::PluginStateNotification::Unavailable
    - SystemMode::OnPluginActivated
    - SystemMode::OnPluginDeactivated
- plugin/SystemMode.h:
    - SystemMode
    - ~SystemMode
    - Deactivated
    - OnPluginActivated
    - OnPluginDeactivated
    - SystemMode::PluginStateNotification
    - _parent (member of PluginStateNotification that forwards plugin events to SystemMode, see Automatic client discovery)
- plugin/SystemModeImplementation.cpp:
    - SystemModeImplementation::SystemModeImplementation
    - SystemModeImplementation::~SystemModeImplementation
    - SystemModeImplementation::instance
    - SystemModeImplementation::RequestState
    - SystemModeImplementation::GetState
    - SystemModeImplementation::ClientActivated
    - SystemModeImplementation::ClientDeactivated
    - infile (local stream in the constructor that checks and reads the persisted store, see State persistence)
    - outfile (local stream in the constructor that creates the persisted store, see State persistence and Default state)
- plugin/SystemModeImplementation.h:
    - SystemModeImplementation
- plugin/SystemMode.config:
    - plugin configuration (autostart, startup order, root mode and locator)
- plugin/SystemMode.conf.in:
    - plugin configuration (callsign, precondition, root mode and locator)
- plugin/CMakeLists.txt:
    - SystemMode and SystemModeImplementation library targets
- plugin/Module.h:
    - MODULE_NAME definition
- plugin/Module.cpp:
    - MODULE_NAME_DECLARATION
- Tests/L2Tests/tests/SystemMode_L2Test.cpp:
    - SystemMode_L2test::SystemMode_L2test
    - SystemMode_L2test::~SystemMode_L2test
    - CreateSystemModeInterfaceObject
    - SetUp
    - TearDown
    - WaitForState
    - WaitForStateJsonRpc
    - removeFile
    - createFile
    - fileContentStream (local stream in createFile that writes the persisted store for the restart test)
    - jsonrpc (local JSON-RPC link used by the JSON-RPC tests)
    - SystemMode_L2test COM-RPC and JSON-RPC tests

---

## Open Queries
- `SystemMode.md` shows `systemMode` as `device_optimize`, while the code and L2 tests use `DEVICE_OPTIMIZE`. The generated API reference may need regenerating.
- `ISystemMode.h` is not in the workspace, so the interface definition and the JSON-RPC enum casing were not verified against it.
- `clientActivated` and `clientDeactivated` return success for an unknown system mode, an empty callsign or an unreachable plugin. Confirm this is intended and not a missing error return.
- `getState` returns success even when the persisted state value matches no known state. The resulting `state` value is not specified.
- Late-joiner replay depends on whether a state was requested since the plugin started, so a restart does not replay the persisted state. Confirm this is intended.
- The persisted store is in `/tmp`, so it does not survive a reboot. Confirm this is intended.
- `plugin/CMakeLists.txt` defines `PLUGIN_SYSTEMMODE_AUTOSTART`, but `SystemMode.config` and `SystemMode.conf.in` read `PLUGIN_USERSETTINGS_AUTOSTART`. Confirm which variable controls autostart.
- The requirement for the Thunder root mode of the implementation (in-process or out-of-process) is not specified.
- No L1 tests exist for this plugin.
- The callsign passed to `clientActivated` is not validated beyond being non-empty, and the persisted store in `/tmp` can be edited by local users. Decide whether callsigns should be validated or the store protected.
- No performance targets are defined. Decide whether state requests or client calls need a time limit.
- The persisted store has no format version.
- Missing L2 tests: plugin identity, state restoration after restart, and automatic client discovery.

## References
- `SystemMode.md` (generated API reference, one directory above the repository root)
- https://github.com/rdkcentral/entservices-apis/tree/main/apis/SystemMode/ISystemMode.h
- https://rdkcentral.github.io/Thunder/
- `openspec/changes/document-systemmode-plugin/proposal.md`

## Change History
- 2026-12-23 - openspec-templater - Restructured to match spec template.
- 2026-12-23 - openspec-coverage - Documented architecture, performance, security, versioning and conformance details from the code and tests; extended Covered Code.
