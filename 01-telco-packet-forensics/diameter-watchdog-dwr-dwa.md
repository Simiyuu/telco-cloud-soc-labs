# Diameter Device-Watchdog Analysis (`Gx-Normal-512-256.pcap`)

## 1. Plain-English Analogy (Non-Tech Overview)
Before two massive telecom servers handle any customer calls, SMS, or internet sessions, they act like two security guards in separate watchtowers taking each other's pulse over a radio wire: *"Are you awake?"* $\rightarrow$ *"Loud and clear."* 

This heartbeat carries zero customer data or billing info. It exists solely so the core network detects a severed link or crashed server immediately.

## 2. Capture & Frame Breakdown (Frames 1–6)
- **Source Capture:** `Gx-Normal-512-256.pcap` (4,619 total packets)
- **Protocol / Port:** Diameter over TCP Port `3868`
- **Command Code:** `280` (`Device-Watchdog-Request` / `Device-Watchdog-Answer`)
- **Hardware Identified (Layer 2 MACs):** Ericsson (`Ericsson_2b:26:a8`) communicating with an Extreme Networks enterprise switch (`ExtremeNetwo_35:a9:9e`)
- **Origin-Host Clue (ASCII Payload):** `SITCSAPC01.sapc.taiwanmobile.com` (Ericsson Service-Aware Policy Controller / PCRF)

| Frame | Time (s) | Direction | Message | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `0.000000` | `192.168.11.1` $\rightarrow$ `192.168.11.6` | `DWR` (158 B) | Keep-alive query ("Are you alive?") |
| 2 | `0.000295` | `192.168.11.6` $\rightarrow$ `192.168.11.1` | `DWA` (186 B) | Sub-millisecond heartbeat confirmation |
| 3 | `0.090259` | `192.168.11.1` $\rightarrow$ `192.168.11.6` | `TCP [ACK]` | Transport-layer delivery acknowledgment |
| 4–6 | `1.419903` | `192.168.11.6` $\rightarrow$ `192.168.11.1` | `DWR` / `DWA` / `ACK` | Reverse-path health check |

## 3. Why It Matters in Production
If `DWA` responses stop arriving within the watchdog timer threshold, the peer tears down the signaling session and fails over to a backup node before subscriber traffic stalls.