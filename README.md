# Sights from the Wired
### A real-time network traffic social simulation inspired by _Serial Experiments Lain_

> Note: Source code is included in the Releases tab.

|  |  |
|--|--|
| <img src="https://github.com/user-attachments/assets/b0aa9ee2-346b-43d0-b2d0-9614855bb108" width="500px"/> | <img src="https://github.com/user-attachments/assets/1f7de6f3-2fee-42ca-84c1-5a6a84f0f5f5" width="500px"/> |
| <img src="https://github.com/user-attachments/assets/a5c0a0b3-75a7-4dab-a0cb-1767f9242968" width="500px"/> | <img src="https://github.com/user-attachments/assets/a3e7f18d-cf52-445f-96e3-66a07105126e" width="500px"/> |

## Overview

Sights from the Wired translates real-time network traffic into an agent-based social simulation for generating emergent storylines, transforming each unique IP address into autonomous characters navigating an alternate cyberdimension of St. Giles churchyard. Inspired directly by _Serial Experiments Lain_, we designed this zero-player simulation around the premise that the digital entities representing us through our networked devices may lead more autonomous existences than we realise — when not engaged in active protocols, these IP characters pursue independent social interactions and can experience certain crises 
of faith or other narrative arcs which affect their overall constitution and statistical balance of personality traits. 

For example, an IP character can become more susceptible to the cybercult recruitment taking place near St. Giles Cathedral if they repeatedly fail a sequence of TCP handshakes, thus causing them to socially withdraw from further interaction. This approach transforms the concept of network consciousness into an evolving social ecosystem, revealing how these pervasive hidden architectures can be questioned and interrogated through emergent simulations.

## Technical Description

We capture live network packets via TShark (a terminal-based WireShark) and send data as JSON to Unreal Engine’s Remote Control API. A C++ actor script parses each payload to identify IP addresses, protocols and flags, then spawns and updates AI controller agents with randomized initial stats. Packet-driven interactions and proximity interactions result in changes in an agent's faith, trust and influence via iterative update rules loosely inspired by opinion-dynamics models. Agents use navigation meshes and animation blueprints for smooth movement. A custom post-process shader is used to achieve vertex jitter, pixelation and color quantization to emulate a retro PS1 aesthetic.

## How to Run

1. **Download**
   - From the [Releases](https://github.com/angel5wing/sights-from-the-wired/releases) page, download:
     - `PacketStream.zip`
     - `send_packets.sh`

2. **Set up Unreal Project**
   - Unzip `PacketStream.zip` into your Unreal Projects directory (e.g., `Documents/Unreal Projects`).
   - Open the `.uproject` file in Unreal Engine.
   - **Mac users:** If blocked, go to **System Settings > Privacy & Security** and click **Allow/Open Anyway**.

3. **Install Prerequisites**
   - Install [Wireshark](https://www.wireshark.org/) (includes tshark).

4. **Run Packet Script**
   ```bash
   chmod +x send_packets.sh
   cd /path/to/script
   ./send_packets.sh
   ```
   - This streams live packet data into Unreal Engine.

> **Note:** Blueprints for agent definitions are in `Content/Cube`.  
> C++ scripts are in `C++ Classes/PacketStream/Public`.

## Authors

Created by Portia Summers & Samir Rajesh! :D
