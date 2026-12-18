# Diameter Credit-Control Analysis (`Gx-Normal-512-256.pcap`)

## 1. Plain-English Overview
- **Interface (`Gx`):** The control-plane link connecting the network gateway (**PCEF**) to the policy/billing controller (**PCRF / Ericsson SAPC**).
- **Capture Name (`512-256`):** Normal signaling traffic negotiating a subscriber bandwidth profile (**512 kbps downlink / 256 kbps uplink**).
- **Filter Used:** `diameter.cmd.code == 272` isolates **36 Credit-Control packets (0.8%)** out of 4,619 total frames, stripping out background `Device-Watchdog` (`280`) heartbeats.

## 2. Observed Transaction Pair (Frames 64 & 67)
| Frame | Time (s) | Direction | Message | Size | Key Observation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **64** | `27.879747` | `192.168.11.6` $\rightarrow$ `192.168.11.1` | `CCR` (Request) | 702 B | PCEF requests policy/quota authorization |
| **67** | `27.958879` | `192.168.11.1` $\rightarrow$ `192.168.11.6` | `CCA` (Answer) | 494 B | PCRF responds in **~79 ms** (`Delta: 0.079132s`) |

- **Origin-Host (ASCII):** `SITCSAPC01.sapc.taiwanmobile.com`
- **Session-Id (ASCII):** `Mptsd-5.module-1.TPEPTS01.taiwanmobile.com;1411018761;0;192.168.202.29`

## 3. Core AVPs & Security Relevance
| Message | Field / AVP | Role in Session Control |
| :--- | :--- | :--- |
| **CCR** (Request) | `Session-Id` | Uniquely tracks the subscriber's active data session |
| **CCR** (Request) | `CC-Request-Type` | Lifecycle stage (`1` = Initial, `2` = Update, `3` = Terminate) |
| **CCA** (Answer) | `Result-Code` | Authorization outcome (e.g., `2001` = `DIAMETER_SUCCESS`) |

Monitoring `CCR`/`CCA` messages lets a telco detect anomalous quota-bypass attempts, spoofed `Initial` requests, or abnormal termination spikes that indicate signaling-plane abuse.