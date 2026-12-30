# Spec Delta

## Purpose

Defines the SystemMode Thunder plugin, which holds the device's current system mode state, accepts requests to change it, and propagates the state to registered client plugins.

## ADDED Requirements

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
