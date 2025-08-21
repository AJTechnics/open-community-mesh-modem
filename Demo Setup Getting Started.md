# Demo Setup: Getting Started with Your First Mesh Node

## Purpose

Build and power up your first mesh modem prototype using off-the-shelf parts and open-source firmware.

---

## Step 1: Gather Parts

See [hardware/parts-list.md](../hardware/parts-list.md) for the list of recommended components.

---

## Step 2: Assemble Prototype

1. Connect the LoRa module to your ESP32 dev board using jumper wires.
2. Attach the antenna to the LoRa module.
3. (Optional) Connect LEDs or a display for status feedback.

---

## Step 3: Flash Firmware

1. Download or clone the firmware from [firmware/](../firmware/).
2. Use the Arduino IDE or PlatformIO to upload firmware to the ESP32.
3. Configure device settings (frequency, device ID if needed).

---

## Step 4: Power Up and Test

1. Connect the device to power (USB or battery).
2. Open the serial console to monitor status.
3. Send a test message; if you have two devices, try communicating between them!

---

## Step 5: Expand Your Mesh

- Add more devices to increase coverage.
- Test basic mesh routing and message relaying.
- Experiment with range and placement.

---

*Refer to the firmware and docs for troubleshooting and advanced configuration.*
