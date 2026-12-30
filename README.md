# Ketek

A keychain with a round touchscreen for car fans. It shows the owner's car in 3D, takes it apart on screen, and revs its engine through a tiny speaker. It is on sale at [ketekiq.com](https://ketekiq.com), with a partner who runs the brand.

![The Ketek keychain and six of its screens](docs/ketek.jpg)

This page shows what the product does and how it is built. The full source is private because the product is on sale. The engine sound is its own open repo: [RevSynth](https://github.com/2xDeveloper/revsynth).

## What it does

- Shows a clock over the owner's car, with the battery as a fuel gauge around the edge
- Spins the car with a finger, zooms in, and plays an animation that pulls it apart
- Revs a V8, V10, V12 or twin-turbo six with a gas pedal, a live rev gauge and gears
- Has small games and a mechanic character that talks
- Pairs with an iPhone app to pick 3 of 65 cars, change settings, find the keychain and install updates

![The iPhone app: home, garage, car picker and software update](docs/app.jpg)

## How it works

```mermaid
flowchart LR
  K["Keychain<br/>ESP32-S3, C, LVGL"] <-->|Bluetooth LE| A["iPhone app<br/>Swift, SwiftUI"]
  C["Car packs and updates<br/>Cloudflare"] --> A
  W["Online store<br/>Cloudflare Workers"] <--> P["Stripe"]
```

- **3D on a chip with no graphics card.** Each car is drawn ahead of time as 36 turning frames and 24 frames of coming apart. Two background workers unpack the frames so the screen never waits, and the firmware resizes them in strips that follow the round glass, so it never works on a pixel nobody can see.
- **Engine sound made live.** The sound is calculated on the chip from the engine's firing order and speed, not played from a recording, so it follows the pedal.
- **Bluetooth file transfer.** The phone sends cars and firmware in small numbered pieces and waits for the keychain to confirm as it goes. The keychain checks the whole file at the end. The first bytes of a car are written last, so a download that stops halfway is never mistaken for a car.
- **Updates that can fail safely.** New firmware goes to a spare slot. If it does not start, the keychain goes back to the old version.
- **A store that cannot pay twice.** The server checks that each payment message really came from Stripe, and splits the profit with the partner by itself. A repeated message or a retry never sends a second transfer.

## Built with

C, ESP-IDF, LVGL, Swift, SwiftUI, Core Bluetooth, Cloudflare Workers, Stripe, 3D printing.

## Status

On sale, December 2026.
