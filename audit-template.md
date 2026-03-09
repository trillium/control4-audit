# Control4 System Audit

Fill in each section. If you don't know an answer, write "unknown" — that's still useful information.

---

## 1. Controller

Your Control4 controller is the brain of the system. We need to know what it is.

- **Controller model:** (e.g., EA-1, EA-3, EA-5, CA-10, HC-250, HC-800)
- **OS version:** (check in the Control4 app under System Info, or on the controller's web interface at its IP address)
- **Controller IP address:** (check your router's DHCP client list, or the Control4 app)
- **Secondary controllers?** (some systems have multiple — list them all)

### How to find this

1. Open the Control4 app on your phone
2. Go to Settings → System Info
3. The controller model and OS version should be listed
4. Alternatively, log into your router and look for a device named "Control4" or similar

---

## 2. Network

- **Router model:**
- **Are there VLANs or separate networks?** (e.g., IoT on a separate subnet)
- **Is there a dedicated network switch for the Control4 system?**
- **WiFi access points:** (brand/model — some Control4 installs use Araknis or Pakedge)
- **Does the Control4 system have cloud/remote access enabled?** (4Sight subscription)

---

## 3. Device Inventory

This is the most important section. List every device controlled by Control4.

### Lighting

For each group of lights/switches/dimmers:

| Location | Device Description | Brand/Model | Protocol | Quantity |
|----------|-------------------|-------------|----------|----------|
| Example: Kitchen | Dimmer switch | Control4 ALD | ZigBee | 3 |
| Example: Living Room | Smart switch | Lutron Caseta | Lutron | 2 |
| | | | | |

**Common lighting brands in Control4 systems:**
- Control4 (ALD, ALM, APD series) — proprietary ZigBee
- Lutron (Caseta, RadioRA 2/3, HomeWorks) — Lutron protocol
- Philips Hue — ZigBee (standard)
- Generic Z-Wave switches

### How to identify your switches

1. Remove the faceplate from a switch
2. Look for a label with brand/model number
3. Control4 switches typically say "Control4" and have a model like "C4-APD120"
4. Take a photo of the label — model numbers help a lot

### Climate / HVAC

| Location | Device | Brand/Model | Connection Type |
|----------|--------|-------------|-----------------|
| Example: Main Floor | Thermostat | Aprilaire 8476W | WiFi |
| | | | |

**Common thermostats:**
- Aprilaire (integrated via serial or IP)
- Honeywell
- Ecobee
- Control4 wireless thermostat

### Door Locks

| Location | Device | Brand/Model | Protocol |
|----------|--------|-------------|----------|
| Example: Front Door | Deadbolt | Yale YRD256 | Z-Wave |
| | | | |

### Garage Doors

| Location | Device | Brand/Model | Connection Type |
|----------|--------|-------------|-----------------|
| | | | |

### Window Shades / Blinds

| Location | Device | Brand/Model | Protocol |
|----------|--------|-------------|----------|
| | | | |

**Common shade brands:**
- Lutron Serena/Sivoia
- Hunter Douglas PowerView
- Somfy

### Security / Cameras

| Location | Device | Brand/Model | Connection Type |
|----------|--------|-------------|-----------------|
| | | | |

**Common setups:**
- IP cameras (Luma, Hikvision, Dahua, UniFi Protect)
- Security panels (2GIG, DSC, Elk)

### Audio / Video

| Location | Device | Brand/Model | Connection Type |
|----------|--------|-------------|-----------------|
| Example: Living Room | AV Receiver | Denon AVR-X3700H | IP/HDMI |
| Example: Whole House | Audio Matrix | Control4 EA-3 | Built-in |
| | | | |

**Things to note:**
- Is there a separate audio matrix/amp? (Triad, Episode, Control4 multi-room audio)
- What sources exist? (Apple TV, Roku, cable box, Sonos, etc.)
- How are TVs controlled? (IP, IR, HDMI-CEC)

### Sensors / Other

| Location | Device | Brand/Model | Protocol |
|----------|--------|-------------|----------|
| Example: Front Porch | Motion sensor | Control4 | ZigBee |
| | | | |

**Other things to look for:**
- Motion sensors
- Contact sensors (doors/windows)
- Water leak sensors
- Doorbell / intercom (Control4 Chime, Ring, etc.)
- Irrigation controllers
- Pool/spa controllers
- Fireplace controllers

---

## 4. Control Interfaces

What does the household currently use to interact with the system?

| Interface | Location/Details | Model |
|-----------|-----------------|-------|
| Touchscreen | Example: Kitchen wall | Control4 T4 10" |
| Remote | Example: Living Room | Control4 Halo |
| Mobile App | | Control4 OS3 App |
| Keypads | Example: Bedroom entry | Control4 C4-KC |
| Voice | | Alexa / Google |
| | | |

---

## 5. Automations / Scenes

List any automations or "scenes" the dealer programmed. Be as specific as you can.

Examples:
- "Good Morning" — turns on kitchen lights at 6am, sets thermostat to 72
- "Movie Time" — dims living room, lowers shades, turns on projector
- "Away" — locks doors, sets thermostat to eco, arms security
- Motion-triggered: porch light on when motion detected after sunset

| Scene/Automation Name | What It Does |
|-----------------------|-------------|
| | |
| | |
| | |

---

## 6. Dealer Information

- **Dealer name:**
- **Do you have Composer HE (homeowner) access?** (yes/no/unknown)
- **Do you have dealer login credentials for the controller?** (yes/no)
- **Is there an active 4Sight subscription?** (remote access)
- **When was the system last updated/serviced?**
- **Is there a service contract?**

### Why this matters

If you have Composer HE, you can export some device and project information yourself. If you have dealer-level access, even better — you can see the full programming. If you have neither, the audit above becomes even more important since it may be your only way to document the system before migrating.

---

## 7. Pain Points

What specifically frustrates you about the current system? This helps prioritize the migration.

- [ ] Can't make changes without calling the dealer
- [ ] Dealer is slow to respond or expensive
- [ ] System is unreliable / devices drop off
- [ ] Can't add new devices (dealer won't support them)
- [ ] Mobile app is limited
- [ ] No good voice assistant integration
- [ ] Want local control (no cloud dependency)
- [ ] Other: _______________

---

## 8. Photos

Take photos of:
- [ ] The controller / equipment rack
- [ ] Inside of a representative light switch (label visible)
- [ ] Any networking equipment
- [ ] Touchscreens and remotes
- [ ] Any device labels you can find

Upload them to this repo in a `photos/` folder, or share them separately.
