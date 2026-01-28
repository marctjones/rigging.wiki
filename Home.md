# Rigging Wiki

Rigging is a **Servo embedding library** - a fork of servoshell's core embedding code with browser chrome removed and pluggable networking added.

## What is Rigging?

| Rigging IS | Rigging IS NOT |
|------------|----------------|
| A fork of servoshell's core | A wrapper around Servo |
| Embedding code only | A browser with UI |
| Pluggable networking (Connector trait) | Hardcoded to TCP or UDS |
| Shared by Harbor and Compass | Specific to one application |

## Current Status (January 2026)

**Phase 1: ✅ COMPLETE**
- All 9 Servo patches apply cleanly to current Servo main (commit c0583492d60)
- ServoBuilder::with_connector() API implemented
- Patched Servo compiles successfully
- See [PATCHES_STATUS.md](https://github.com/marctjones/rigging/blob/main/PATCHES_STATUS.md)

**Phase 2: 🚧 IN PROGRESS**
- Servoshell embedding code imported
- Imports updated to use libservo::
- Connector injection foundation laid
- Next: ComposedConnector integration

## Quick Links

- [[Architecture]] - How Rigging works
- [[Connector-Trait]] - Pluggable networking abstraction
- [[WebView-API]] - The public embedding API
- [[Transport-URLs]] - URL format with transport information

## Applications Using Rigging

| Application | Purpose | Connector |
|-------------|---------|-----------|
| [Harbor](https://github.com/marctjones/harbor) | Desktop app framework | UdsConnector |
| [Compass](https://github.com/marctjones/compass) | Privacy browser | TcpConnector, TorConnector |

## Related Projects

- [Servo](https://github.com/servo/servo) - The browser engine
- [servoshell](https://github.com/servo/servo/tree/main/ports/servoshell) - Servo's reference shell (we forked from this)
- [Corsair](https://github.com/marctjones/corsair) - Tor daemon (for Compass)

## Issue Tracker

See [GitHub Issues](https://github.com/marctjones/rigging/issues) for bugs and features.
