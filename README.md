# Smart Home

I built and maintain my smart home using [Home Assistant](https://www.home-assistant.io/), and it runs on my home server. It handles our lights, climate, TVs, music, 3D printer and my truck, and I use it to keep an eye on the server too.

| | |
|---|---|
| **Automations** | About 140 |
| **Entities** | 1,100+ |
| **Rooms and areas** | 16 |
| **Connected through** | Matter, Z-Wave, MQTT, ESPHome, Bluetooth LE and cloud APIs |

## Room controls that follow me

<img src="images/active-room.png" width="420" alt="Active Room panel with the office TV remote">

I have small Bluetooth sensors around the house that work out which room my phone is in. The dashboard then shows the lights, TV remote and music for that room, so I don't have to go looking for them.

Getting it to be reliable took the most work. At first the detected room was changing thousands of times over a few days. I went through the history and found two causes: some sensors were scanning in the wrong mode, and one phone was transmitting too weakly. After I fixed those, I also added:

- a fallback that keeps the last known room when the signal drops for a short time
- a prompt that sometimes asks if it has the right room, so I have real answers to tune it with
- a nightly job that makes small calibration changes and undoes any that make it worse

## Lights and scenes

<img src="images/lights-scenes.png" width="420" alt="Office lights with brightness sliders and scene buttons">

Each room has its own light controls, and the office has scenes I can switch between for things like gaming, movies or Christmas.

## Rooms

<p>
  <img src="images/rooms.png" width="48%" alt="First floor rooms with temperatures and lights">
  <img src="images/rooms-upstairs.png" width="48%" alt="Second floor rooms with temperatures and lights">
</p>

Each tile shows the temperature or how many lights are on, and tapping it opens the controls for that room. I made separate layouts for our phones and the wall tablet, and kept the same look on both so it's easy to use.

## Climate

<p>
  <img src="images/climate.png" width="60%" alt="Thermostat controls with temperature and humidity">
  <img src="images/climate-history.png" width="34.5%" alt="Temperature and humidity by room over 24 hours">
</p>

One of our rooms runs warmer than the rest of the floor. I set up an automation that compares the two temperatures and runs just the fan to even them out. If a sensor drops out, it doesn't do anything until the reading is back. I also keep a 24-hour history of temperature and humidity for each area.

## Truck

<img src="images/truck.png" width="340" alt="F-150 dashboard with fuel, oil life and buttons for start, doors, honk and sync">

I connected my F-150 through FordPass, so I can start it, lock or unlock it and honk the horn from the same dashboard. It also shows things like fuel, oil life and tire pressure, and it locks itself if I forget.

Commands to the truck can be slow, and one of them took 35 seconds to come back. The dashboard would lose its connection while waiting and say a remote start had failed when it had actually worked. I moved the commands into the background, so the button responds right away and shows it's working until the truck confirms.

I also set up the updates so they don't drain the truck's battery. Most of them use the last status Ford has saved, and it only wakes the truck a few times a day when the battery is strong enough.

## 3D printer

<p>
  <img src="images/printer.png" width="48%" alt="3D printer status card">
  <img src="images/filament.png" width="48%" alt="Filament loaded in the printer with temperature and humidity">
</p>

I can check print progress, temperatures and which filament is loaded from the same dashboard.

## Server monitoring

<img src="images/server-health.png" width="420" alt="Server CPU, memory and disk usage over 24 hours">

My home server runs virtual machines and containers for Home Assistant and my other projects. The dashboard shows how it's doing, and I get an alert when a device goes offline.

The first version of that alert was wrong about 97% of the time, because some devices look offline when they're just idle. I measured which devices were causing it and rewrote the rules around them.

## What I learned

- Looking at a few days of history tells me a lot more than checking something once.
- Sensors drop out, so every automation needs to know what to do when there's no reading.
- Documenting how each part works makes it much easier to go back and improve it later.
