# SolarEdge Web Client

Per-optimizer SolarEdge data for Home Assistant, read from the SolarEdge
monitoring portal with your normal portal username and password. No API key,
and nothing to configure before the V1 API retires.

## Development branch

This fork incorporates selected changes from [upstream PR 7](https://github.com/pmichael/solaredge-ha-web-client/pull/7) at `ec1143c`, including background imports, a 60-second history fetch timeout and diagnostics. It preserves the site name, existing connectivity sensor and full history request window. Both repositories use the same integration domain. Install only one copy.

### Daily optimizer readings

In Settings → Devices & services, open an optimizer and enable **Energy today**. The next coordinator refresh requests measured Wh for all optimizers in a single call, only if at least one of these entities is enabled. The site timezone determines the calendar day. A missing reading is unknown. A reported zero remains zero. After midnight allow one refresh for the new day.

### History checks

SolarEdge Web 0.5.2 uses per-serial playback for hourly history. This corrects the module-to-optimizer mapping described in issue 17. Older data outside the rolling import window is not backfilled. If optimizer positions have identical hourly profiles with at least 12 positive hours across two or more days, the integration logs a warning identifying the positions. It leaves the imported values unchanged. Confirm suspicious matches against the portal before using them for comparisons. See [library issue 17](https://github.com/Solarlibs/solaredge-web/issues/17).

## What it provides

- Power and today's peak temperature for every optimizer
- Module and optimizer voltage, current and last-measurement time as diagnostics
- Site alerts, the legacy Connectivity sensor and a separate Running sensor
- Per-module, per-string and per-inverter energy history as long-term statistics

## What it does not provide

Site energy for the Energy Dashboard. Use a local Modbus integration for that —
it is faster, needs no cloud, and cannot be rate limited. The optional optimizer readings omit the state class. Adding optimizer totals to inverter production would count the same energy twice.

## Installation

Add this repository to HACS as a custom integration repository, install it, then
add the integration from **Settings → Devices & Services** and enter your
SolarEdge portal username, password and site ID.

## Status

Read-only. Built on the [`solaredge-web`](https://github.com/Solarlibs/solaredge-web)
client, which talks to SolarEdge's undocumented portal API. That API is not
guaranteed stable.
