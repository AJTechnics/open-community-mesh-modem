# Architecture Overview

## Project Goal

Create a community-owned, private, and resilient mesh network using LoRa-inspired home "modems". Each device acts as both a network client and a relay, enabling decentralized, local communication without dependence on traditional ISPs.

---

## System Components

### 1. Mesh Modem Device
- Microcontroller (e.g., ESP32)
- LoRa transceiver module (e.g., SX1276, RFM95)
- Power supply (USB/wall adapter)
- Optional: Ethernet/Wi-Fi for device management

### 2. Mesh Network
- Each device communicates with neighbors using long-range radio
- Mesh routing protocol (e.g., BATMAN, OLSR, or custom lightweight variant)
- Packet forwarding to enable town-wide coverage

### 3. Local Services
- Peer-to-peer messaging
- Local web dashboard
- Bulletin board/community forum
- File sharing (small files)

### 4. Optional Internet Gateways
- Some nodes can bridge the local mesh to the global internet (optional, privacy-respecting)

---

## Key Principles

- **Privacy-first:** No user authentication, no centralized tracking
- **Resilience:** Decentralized, continues functioning even if internet is down
- **Simplicity:** Plug-and-play setup for users, minimal configuration
- **Open Source:** Hardware designs, firmware, and software are all open

---

## High-Level Diagram

```plaintext
[ Home Device ] <---> [ Home Device ] <---> [ Home Device ]
      |                      |                      |
      v                      v                      v
[ Home Device ] <---> [ Home Device ] <---> [ Home Device ]
         (Each device connects to multiple neighbors, forming a mesh)
```

---

## Next Steps

- Build hardware prototypes and flash basic mesh firmware
- Evaluate mesh routing protocols
- Develop local services (messaging, dashboard)
- Pilot in a small community and iterate
