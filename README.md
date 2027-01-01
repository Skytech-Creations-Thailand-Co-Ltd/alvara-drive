# Alvara Drive

[繁體中文](README.zh-Hant.md) · **Engineering prototype** · Status as of 1 January 2027

Alvara Drive is a 4G vehicle monitor that sends timestamped readings to **TavinConnects**. Once set up, it can report while your phone is away from the car. You can check when the vehicle last connected, review available GPS records and see readings from compatible Bluetooth accessories.

[![Watch the 48-second introduction](media/Cover-en.jpg)](https://raw.githubusercontent.com/Skytech-Creations-Thailand-Co-Ltd/alvara-drive/be0a4ef1becb22a884e9bdebbe70360f050d9993/media/Alvara-Drive-en.mp4)

**[Watch the 48-second introduction ↗](https://raw.githubusercontent.com/Skytech-Creations-Thailand-Co-Ltd/alvara-drive/be0a4ef1becb22a884e9bdebbe70360f050d9993/media/Alvara-Drive-en.mp4)** · MP4 · 1080p

**Development status** — A physical prototype has uploaded data over 4G, and authorised AI assistants have retrieved stored readings. The companion app is in beta. We are holding further road tests while we investigate intermittent USB disconnects on a test unit. The current hardware has yet to pass unattended power recovery tests.

## Why did Truck 07’s fuel bill rise from $500 to $580?

In this example, an authorised AI agent requests GPS and engine records from TavinDevices. The fleet supplies odometer readings and fuel receipts. Together they explain the $80 increase. Extra distance accounts for $50, higher fuel prices for $20 and five extra litres at April’s price for $10. Longer recorded idle time gives the dispatcher a reason to check loading delays. It does not establish driver fault.

[![Watch the fleet case study in English](https://raw.githubusercontent.com/Skytech-Creations-Thailand-Co-Ltd/alvara-drive/be0a4ef1becb22a884e9bdebbe70360f050d9993/media/Fleet-en.jpg)](https://raw.githubusercontent.com/Skytech-Creations-Thailand-Co-Ltd/alvara-drive/be0a4ef1becb22a884e9bdebbe70360f050d9993/media/Alvara-Drive-Fleet-en.mp4)

**[Watch the fleet case study in English ↗](https://raw.githubusercontent.com/Skytech-Creations-Thailand-Co-Ltd/alvara-drive/be0a4ef1becb22a884e9bdebbe70360f050d9993/media/Alvara-Drive-Fleet-en.mp4)** · 1:04 · 1080p

## What you can check

| Question | How Alvara Drive helps | Current limits |
| --- | --- | --- |
| Did the car check in today? | Select the vehicle in TavinConnects and compare the last contact time with each reading’s timestamp. | A new check-in can arrive alongside older readings. |
| Where was the car last seen? | Review recorded GPS positions and their timestamps. | A valid fix is required. Gaps can occur indoors or during loss of power or coverage. |
| What did the engine report? | Pair a compatible Bluetooth Low Energy (BLE) OBD2 adapter to collect supported readings such as engine speed. | Available readings vary by vehicle and adapter. |
| When did each tyre last report? | Assign compatible BLE tyre pressure sensors (TPMS) to their wheel positions and check the latest readings. | Sensors may sleep. Confirm wheel positions by sensor ID or individual activation. |
| Can an assistant check for me? | Grant a supported assistant access to a selected vehicle. Ask “When did my car last check in, and how old is the tyre data?” | Answers depend on the permissions granted and data already uploaded. Access can be revoked. |
| Can I request a photo? | Camera-equipped prototypes support individual still-image requests. | Capture reliability is still under test. This feature does not provide a continuous video feed. |

## How far along are we?

- **Demonstrated on hardware** — A prototype uploaded device health records over 4G. In one bench run, 11 consecutive records had sample times 60 seconds apart. Cloud arrival can be delayed. This observation does not establish a guaranteed refresh rate.
- **Tested with assistants** — In a read-only check, Muse and Codex returned the same stored device timestamp and uptime. Other clients and permission combinations still need individual testing.
- **In field validation** — GPS quality, OBD2 compatibility, four-wheel TPMS pairing and still-image capture need further testing across vehicles and operating conditions.
- **On the bench** — We measured power consumption at different simulated battery voltages. Battery estimates, low-voltage protection and firmware updates over BLE through TavinConnects have passed software tests. End-to-end hardware verification is pending.

## What you need

The prototype requires vehicle power, an active mobile data service, compatible 4G coverage and a TavinConnects account for remote access. Setup uses a nearby Bluetooth-enabled phone. Engine and tyre data require compatible accessories. Factory-installed sensors may use unsupported protocols.

## Next checks before road testing resumes

1. Isolate the USB disconnects and verify automatic start after power returns.
2. Measure low-battery behaviour and recovery with the updated power controls.
3. Test an app-initiated Bluetooth update, interruption and recovery on a physical device.
4. Confirm that new readings reach TavinConnects and that an authorised assistant can distinguish fresh records from older ones.

This repository contains public product documentation only. Firmware source code and installable images remain private.
