# Aura AQ Zigbee

This repository is for the firmware that runs on the **optional USB Zigbee coordinator** inside [Aura AQ Hub](https://aura-aq.com/products/aura-hub). The Hub is in [prelaunch on MakerWorld](https://makerworld.com/en/crowdfunding/467-aura-aq-hub). There’s no coordinator firmware to download here yet.

My Aqara H1 wall switch had already joined the network. The Hub could read the switch’s on/off state. So why did the Hub keep telling me setup was incomplete?

When the coordinator asked the switch for its firmware build ID, the H1 replied `Unsupported Attribute`. That field is optional. I fixed the check in the coordinator firmware, ran setup again on the same switch and the Hub showed **Ready**.

That’s one of the reasons I keep asking for the exact model number when you tell me something doesn’t work :)

## Why is there another ESP32 in the Hub?

![The back of the Hub with the cover removed. The small Zigbee board is at the top right, next to the antenna cable.](assets/aura-aq-hub-inside.jpg)

*The coordinator is the little board at the top right. I used AI to edit the photo.*

The Hub already has an ESP32-C6 for Wi-Fi and Bluetooth. I left that one alone. The second C6 runs the Zigbee network and talks to the Hub over USB.

If I tap a light on the Hub, the Hub sends the command over USB and the coordinator passes it on to the light over Zigbee. A window sensor sends its state back the other way. That works locally, even if the internet is down. You don’t need Home Assistant or an Aura Link subscription.

### What if I already use Home Assistant?

If your devices are already paired with a coordinator in Home Assistant, leave them there. I’m testing a local integration that lets you choose which of those devices to show on the Hub. You can skip the extra board for that setup.

I’ve also tried it the other way around. I paired a SONOFF plug with the Hub, then switched it off and back on from Home Assistant over local MQTT. The plug stayed on the Hub’s Zigbee network.

## What I’ve tested on my bench

| Device | Exact model | What I checked |
| --- | --- | --- |
| SONOFF UK smart plug | **S60ZBTPG** | I switched it on and off from the Hub and from Home Assistant. After power cycling the plug and coordinator, I didn’t have to pair them again. |
| SONOFF door and window sensor | **SNZB-04P** | I checked that the Hub showed Closed and then Open as I moved the magnet. I also got a battery reading. |
| Aqara H1 wall switch | **WS-EUK01** | I ran setup again on the already paired switch, checked the relay state and confirmed that the Hub showed Ready. |

I use device definitions from [zigbee-herdsman-converters](https://github.com/Koenkk/zigbee-herdsman-converters), the project behind the [Zigbee2MQTT device catalog](https://www.zigbee2mqtt.io/supported-devices/). I can look up your plug in that catalog. I’d still like to plug it into the wall and see how it behaves with the Hub.

## Adding a device

In the setup flow I’m testing, open **Zigbee → Add device** on the Hub. Start the search and put your device in pairing mode. Once the Hub finds it, choose a name and icon, set up the controls, pick a room and check what the device reports.

![Example Zigbee screen with lights, plugs and sensors. The bedroom window is closed and the children’s room window is open.](assets/zigbee-devices.png)

*I used sample devices for these two screens so you can see what a full list looks like. The table above covers the three models I’ve tried on my bench.*

The Zigbee screen shows all the devices together. On the **Zones** screen I can see which window is open and what the CO₂ level is in that room.

![The Zones screen groups devices and air readings by room. The open window appears in the children’s room.](assets/zigbee-zones.png)

## Which board do I need?

I’m using the [Waveshare ESP32-C6-Zero-B](https://www.waveshare.com/esp32-c6-zero-b.htm?sku=34981), **SKU 34981**, without soldered headers. A flat USB-A to USB-C **data cable** connects it to the Hub. Mine is 30 cm long with a T5 angled plug. No soldering required.

The board has a built-in antenna. For the external 2.4 GHz antenna on my Hub, I use a **5–10 cm IPEX4 / MHF 4 to SMA female** cable. The longer IPEX3 cable goes to the Wi-Fi board. The two antennas look the same from the outside, so I use different cable lengths to tell them apart.

In coordinator firmware 0.5.20, the coordinator starts on its built-in antenna. With the external antenna connected, you can switch to it on the Hub under **Settings → Zigbee → Antenna → External**.

On my prototype, I can already update the coordinator from the Hub through Aura Link. That’s handy when the board is tucked behind the back cover.

## Can you try my device?

I can’t buy every Zigbee device in the world, so I’ll need your help here.

- [Request support for a device](https://github.com/21cncstudio/aura_aq_zigbee/issues/new?template=device-request.md). Send me the exact model from the label and tell me what you’d like to control or read. If it won’t pair at all, that’s enough to get started.
- [Report a bug](https://github.com/21cncstudio/aura_aq_zigbee/issues/new?template=bug-report.md). If the Hub says the plug is on, did the lamp actually light up?
- [Suggest an improvement](https://github.com/21cncstudio/aura_aq_zigbee/issues/new?template=feature-request.md). I’d also love to see any fixes or additions you’ve worked out.

### If the device shows up on the Hub

1. Use it for about a minute. For a remote, try each button. For a contact sensor, open and close the window.
2. Open the Hub’s local web dashboard. Under **Zigbee devices**, choose **Support report** next to that device, then **Download report**.
3. Review the JSON file before sharing it. It includes raw messages from the device. Remove anything private and leave out network keys, pairing codes and QR codes.

You can paste the relevant details into the issue or share the report on [Discord](https://aura-aq.com/discord) under **Hub → zigbee-device-requests**. One place is enough.

[Aura AQ Hub](https://aura-aq.com/products/aura-hub) · [MakerWorld story and preliminary parts list](https://makerworld.com/en/crowdfunding/467-aura-aq-hub)
