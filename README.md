# Smart Home Showcase

A high-level look at the smart home I designed, built and maintain with [Home Assistant](https://www.home-assistant.io/), hosted on my own home server.

This is a write-up, not a config dump. Addresses, credentials, device identifiers and security details are left out on purpose.

| | |
|---|---|
| **Automations** | About 140 |
| **Entities** | Over 1,100 |
| **Rooms and areas** | 16 |
| **Connected through** | Matter, Z-Wave, MQTT, ESPHome, Bluetooth LE and cloud APIs |

## A dashboard that follows you

<img src="images/active-room.png" width="420" alt="Active Room panel showing the office and its TV remote">

**Problem:** most smart home apps make you dig through menus to find the room you're already standing in.

**What I built:** small Bluetooth sensors around the house estimate which room a phone is in, and the dashboard brings up that room's lights, TV remote and music.

**The hard part was reliability.** Early on, the detected room changed thousands of times over a few days. I used the recorded history to trace it to two separate causes: sensors scanning in the wrong mode, and a phone transmitting too weakly. After fixing both, I added:

- a fallback that holds the last known room through short signal drops
- occasional "is this the right room?" prompts, which collect real answers to tune against
- a nightly job that makes small calibration changes and undoes any that make things worse

## Every room at a glance

<img src="images/rooms.png" width="420" alt="Grid of rooms with temperature and number of lights on">

Each tile shows live status and opens that room's controls. I built the dashboards around one shared visual style, with separate layouts for phones and a wall-mounted tablet.

## Climate that cooperates

<img src="images/climate.png" width="420" alt="Thermostat controls with temperature and humidity">

One room ran warmer than the rest of its floor. Rather than fight the thermostat's schedule, an automation compares the two temperatures and runs only the fan to even them out. If a sensor drops out, it does nothing instead of acting on bad data.

## 3D printer monitoring

<img src="images/printer.png" width="420" alt="3D printer status card">

Print progress, temperatures and loaded filament, in the same place as everything else.

## Keeping it all running

<img src="images/server-health.png" width="420" alt="Server CPU, memory and disk usage with a 24-hour chart">

The home server runs virtual machines and containers for Home Assistant and my other projects. Its health feeds back into the dashboard, and I get an alert when a device really is offline.

My first version of that alert was about 97% false alarms, because some devices look offline when they're only idle. I measured which ones caused the noise and rewrote the rules around them.

## What I took from it

- **Measure before tuning.** A snapshot looked fine; several days of history showed the real problem.
- **Plan for missing data.** Sensors drop out, so every automation needs a safe default.
- **Write it down.** I keep private documentation covering how each part works and why it's built that way.
