---
layout: post
title: "ESP32 and ESP-NOW Smoker Thermometer with Local and Web Telemetry"
date: 2026-08-01
---

### Why Long Smoker Sessions Need Better Telemetry

Smoking meat is an exercise in patience, but keeping a pit at a stable temperature usually means being chained to the backyard. Walking away to work at your computer or run a quick errand means risking a sudden flare-up or a dying fire without knowing it until it is too late. Relying on commercial smart thermometers often means fighting clunky cloud apps or flaky Bluetooth connections.

I wanted a self-hosted, resilient monitoring setup that provides both instant local readouts and remote telemetry without depending on external cloud services. I also want to be notified when my meats burn down the garage and the neighbors shed. Hopefully one day I could even implement a pid controller onto my system directly so I never have to touch it.

### The Initial Solution

This system splits monitoring into two parts: an edge sensor node right at the smoker, and a separate gateway node inside the house.

- **The Sensor Node:** Uses a microcontroller wired to a thermocouple to continuously poll internal temperatures. It updates a local display immediately and broadcasts the telemetry data wirelessly.

- **The Gateway Node:** Listens for the wireless transmission, logs the historical data, and hosts an embedded HTTP server so you can check current and past temperatures from any device on your local network.

### Hardware & Architecture

![System architecture diagram](/images/Gemini_Generated_Image_yn2cgqyn2cgqyn2c.png)

- **Sensing:** A K-type thermocouple paired with a MAX31855 digital converter handles high-temperature ranges accurately via an SPI interface.

- **Local Readout:** A physical seven-segment display is connected directly to the sensor node so you can glance at the current pit temperature instantly without needing to unlock a phone or load a webpage.

- **Wireless Transport (ESP-NOW):** Instead of forcing the sensor node to handle heavy Wi-Fi connection states—which drains power and adds latency—it uses ESP-NOW. This connectionless protocol allows the sensor node to instantly beam packets peer-to-peer over 2.4GHz straight to a second ESP32 acting as a dedicated gateway.

- **The Dashboard:** The gateway ESP32 picks up the telemetry stream, records historical data trends, and serves a lightweight web page over HTTP for local network monitoring.

### Now to Ship the Silicon

One of the main goals of this project is to go from a literal tangled mess of breadboard wiring to something a bit more professional.

![The breadboard prototype](/images/abomination.jpg){: width="600"}

The hardware is the most intriguing part of the build, but to hit any sort of timeline, it is essential to prototype everything on breadboards and dev kits first. Sure, it ends up looking like a complete mess, but it is my mess, so it feels special.

The software side is still a work in progress. Right now, viewing current and past temperatures is functional, but ultimately a bit boring. What I really want is for the system to scream at me when the smoker goes out of range and alert everyone in the house. Down the road, I want software that helps me actually improve: deeper logging to track every smoke, eventually turning into step-by-step instructions so simple a four-year-old could pull off perfect baby back ribs.

Honestly, though, it is just a glorified thermometer, and nobody actually cares that much. But if we can actually add a PID controller—a massive if—that might actually turn it into something genuinely interesting.
