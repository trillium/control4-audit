# Device Protocol Identification Guide

Knowing what protocol each device speaks determines whether it can talk to Home Assistant directly, needs an adapter, or needs to be replaced.

## Protocol Cheat Sheet

| Protocol | HA Compatible? | Notes |
|----------|---------------|-------|
| Z-Wave | Yes | Standard protocol. Use a Z-Wave USB stick (Zooz ZST39, Aeotec Z-Stick). Devices can be excluded from C4 and included in HA. |
| ZigBee (standard) | Yes | Use a ZigBee coordinator (SONOFF Zigbee 3.0, Conbee II). Hue bulbs, Sengled, IKEA, etc. |
| ZigBee (Control4) | No | C4 uses a proprietary ZigBee profile. Their switches/dimmers/keypads won't pair with standard coordinators. These need replacing. |
| Lutron (Caseta) | Yes | Use the Lutron Smart Bridge. Native HA integration, very reliable. |
| Lutron (RadioRA 2/3) | Yes | Use the Lutron main repeater. Native HA integration. |
| Lutron (HomeWorks) | Partial | Integration exists but more complex. |
| WiFi / IP | Usually Yes | Most IP-controllable devices (receivers, TVs, smart plugs) have HA integrations. Check the HA integrations page. |
| IR (infrared) | Yes with adapter | Use a Broadlink RM4 or similar IR blaster. Can learn and replay IR codes. |
| Serial (RS-232) | Yes with adapter | Use a serial-to-IP adapter (Global Caché, USR-TCP232). Some AV gear uses this. |
| Proprietary (C4) | No | Control4 touchscreens, Halo remotes, C4 keypads — locked to the ecosystem. |

## How To Identify Protocol By Device Type

### Light Switches & Dimmers

**Look at the switch itself:**
- Model starts with `C4-` → Control4 proprietary ZigBee (NOT compatible)
- Says "Lutron" → Check if Caseta (PD-series) or RadioRA (RR-series)
- Says "Leviton" or "GE/Jasco" → Likely Z-Wave (compatible)
- Has a Z-Wave logo (circle with a Z) → Z-Wave (compatible)

### Thermostats

Most thermostats in C4 systems connect via IP or WiFi and have their own app/cloud. Check if the thermostat works independently of Control4.

### Door Locks

Most smart locks in C4 systems are Z-Wave (Yale, Schlage, Kwikset). These are fully compatible — exclude from C4, include in HA.

### Audio/Video

- **Receivers** (Denon, Marantz, Yamaha, Sony) → usually IP-controlled, HA has native integrations
- **TVs** → IP (LG, Samsung, Sony have HA integrations) or IR
- **Cable/Satellite boxes** → usually IR only
- **Streaming devices** (Apple TV, Roku, Fire TV) → IP, HA has integrations
- **Sonos** → native HA integration, works independently of C4
- **Control4 multi-room audio** → proprietary, would need to be replaced (Sonos, Arylic, etc.)

### Cameras

- **UniFi Protect** → excellent HA integration
- **Hikvision/Dahua** → HA integration via ONVIF or brand-specific
- **Luma** (Snap One brand) → ONVIF compatible, should work
- **Ring** → HA integration (cloud-dependent)

### Shades

- **Lutron Serena/Sivoia** → works through Lutron bridge in HA
- **Hunter Douglas PowerView** → native HA integration
- **Somfy** → depends on model, some have HA integrations

## The Key Question For Each Device

For every device in the audit, the question is:

> **Can this device operate independently of the Control4 controller?**

- If yes → it probably has its own bridge/hub/app and can be integrated into HA directly
- If no → check the protocol. If it's standard Z-Wave or ZigBee, it can be re-paired. If it's proprietary C4, it needs replacing.
