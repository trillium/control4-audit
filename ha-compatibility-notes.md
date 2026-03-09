# Home Assistant Compatibility Quick Reference

## What Typically Migrates Easily

These devices usually "just work" with Home Assistant:

- **Z-Wave locks, sensors, switches** — re-pair with a Z-Wave stick
- **Lutron Caseta / RadioRA** — use Lutron's own bridge, HA integrates natively
- **WiFi thermostats** (Ecobee, Honeywell, Nest) — cloud or local integrations
- **IP-controlled AV** (Denon, Marantz, LG/Samsung/Sony TVs) — native integrations
- **Sonos** — completely independent of C4, native HA integration
- **Philips Hue** — use Hue Bridge, native HA integration
- **Hunter Douglas shades** — native integration via PowerView hub
- **UniFi cameras** — native integration
- **Ring/Doorbird doorbells** — native integrations

## What Needs Adapters or Workarounds

- **IR-controlled devices** (cable boxes, some projectors) — Broadlink RM4 or similar
- **Serial-controlled devices** (older AV gear, some HVAC) — serial-to-IP adapter
- **Proprietary security panels** (2GIG, DSC, Elk) — varies; some have HA integrations, some need Envisalink or AlarmDecoder adapter

## What Needs Replacing

- **Control4 light switches/dimmers** (C4-APD, C4-ALD, C4-ALM, C4-KPC series) — proprietary ZigBee, won't pair with anything else. Replace with:
  - Lutron Caseta (most reliable)
  - Inovelli Z-Wave or Zigbee (power user favorite)
  - Zooz Z-Wave (good value)
- **Control4 keypads** — replace with Lutron Pico remotes, smart buttons (Aqara), or tablet-based dashboards
- **Control4 touchscreens** — replace with wall-mounted tablets running HA dashboard
- **Control4 remotes (Halo, SR-260)** — replace with smart remotes (SofaBaton), or use phone/tablet
- **Control4 multi-room audio** — replace with Sonos, or DIY with Arylic/Dayton Audio + HA

## Home Assistant Hardware Needed

For the HA server itself:

| Option | Cost | Best For |
|--------|------|----------|
| Home Assistant Green | ~$100 | Simple setups, beginners |
| Home Assistant Yellow | ~$150 | Built-in Zigbee, more storage |
| Intel NUC / Mini PC | ~$200-400 | Larger systems, cameras, lots of devices |
| Raspberry Pi 5 | ~$100 | Budget option, adequate for most setups |

**Additional hardware you'll likely need:**
- Z-Wave USB stick (~$30-40) if you have Z-Wave devices
- ZigBee coordinator (~$25-35) if you have standard ZigBee devices (NOT for C4 ZigBee)
- Lutron Smart Bridge Pro (~$80) if you have or plan to use Caseta

## Migration Strategy (General)

1. **Audit first** — fill out the audit template completely
2. **Set up HA alongside C4** — don't rip anything out yet
3. **Integrate IP devices first** — receivers, TVs, thermostats, cameras. Zero risk, instant wins.
4. **Add independent hubs** — Lutron bridge, Hue bridge, etc.
5. **Migrate Z-Wave devices** — exclude from C4, include in HA one at a time
6. **Replace C4-proprietary hardware last** — switches and keypads, room by room
7. **Decommission C4 controller** — only after everything else is migrated

## Resources

- [Home Assistant Integrations Directory](https://www.home-assistant.io/integrations/)
- [HACS (Community Integrations)](https://hacs.xyz/)
- [Home Assistant Community Forum](https://community.home-assistant.io/)
- [r/homeassistant](https://www.reddit.com/r/homeassistant/)
