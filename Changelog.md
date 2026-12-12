# Changelog

## 1.1.5

- Fixed the Archipelago.MultiClient.Net assembly file name casing on Linux (@MineKing9534)

### Is this version compatible with older multiworld slots and save files?
Yes, back to 1.1.0

## 1.1.4

- Fixed the `2hapezipelago.connectpassword` command printing the help text instead of connecting
- Fixed the `2hapezipelago.help` text being oudated

### Is this version compatible with older multiworld slots and save files?
Yes, back to 1.1.0

## 1.1.2

- Fixed goals being sent too early because of outdated option names
- Fixed the Operator levels goal triggering at the amount of operator lines

### Is this version compatible with older multiworld slots and save files?
Yes, back to 1.1.0

## 1.1.1

- Updated item and location names to match the official 1.2.0 names
- Fixed `Fluid Miner + Extension` not being unlocked upon receiving
- Fixed UI-related crashes during item receiving
- Fixed crashes after reconnecting if new items were received while offline
- Split the `connect` command into a variant with a password (`connectpassword`) and without a password (`connect`)
- Tweaked `connect` command processing to allow more special characters

### Is this version compatible with older multiworld slots and save files?
No

## 1.0.3

- Fixed platform points not being received from other players
- Fixed various points received from other players being reapplied if dis- and reconnecting without closing the game
- Fixed repeated use of the connect and reconnect command leading to multiple connections at the same time
- Fixed information in the help command

### Is this version compatible with older multiworld slots?
Yes

## 1.0.2

- Fixed crashes upon receiving a non-points item
- Fixed the potential of writing an incorrect received items count to the save file
- Fixed error when manually disconnecting

### Is this version compatible with older multiworld slots?
Yes

## 1.0.1

- Fixed leftover debug messages after connecting in the debug console
- Fixed task locations being checked with shifted numbers (e.g. Task #2-3 accidentally checked Task #1-2)
- Fixed crashes upon receiving any message when outside of the debug console

## 1.0.0

- First version
