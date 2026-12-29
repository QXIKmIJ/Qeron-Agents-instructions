# Qeron Agents Instructions changelog

## Unreleased

- QGENT integrates knowledge setup and updates tools without touching user data.

- Added English translations of the four R-2.2.5 profiles under `en/` and grouped the Russian editions under `ru/`. The existing stable release and legacy root paths are unchanged.

## R-2.2.5

- QGENT and Qmed check for available skills before medium and large tasks and use relevant skills without being asked. In Qchat this is optional and applies only to large tasks. Qshort behavior is unchanged.

## R-2.2.4

- Profile and stack update checks stay silent when there is no newer version and briefly report an unsuccessful check.
- QGENT checks the installed Qeron Stack for updates at the end of tasks. Setup applies updates in update mode without expanding permissions or adding MCP servers.
- Synchronized the Russian profile versions. Preserved the user's wording for profile auto-updates.

## R-2.2.3

- Added an end-of-task profile update check. The stable release includes four Russian profiles.
