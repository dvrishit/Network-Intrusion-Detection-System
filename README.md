# Network Intrusion Detection System (NIDS) in C++  
A complete C++ based Network Intrusion Detection System that performs both **signature-based** and **anomaly-based** detection using **libpcap**.  
Supports **offline PCAP analysis** and **real-time packet sniffing** on live interfaces.

## 🚀 Features
- **Signature Detection Engine**
  - Matches packets against known malicious patterns.
  - Patterns loaded from `config/signatures.txt`.

- **Anomaly Detection Engine**
  - Detects abnormal traffic patterns using thresholds.

- **PCAP File Reader**
  - Offline analysis of `.pcap` files.

- **Live Packet Sniffer**
  - Monitors real-time traffic using libpcap.

- **Logging**
  - Alerts saved in `logs/alerts.log`
  - Traffic summaries in `logs/traffic.log`

---

## 📁 Project Structure
```
NIDS/
├── src/
│ ├── main.cpp
│ ├── processor.cpp
│ ├── anomaly_detection.cpp
│ ├── signature_detection.cpp
│ ├── pcap_reader.cpp
│ ├── live_sniffer.cpp
│ └── utils.cpp
├── include/
│ ├── processor.h
│ ├── anomaly_detection.h
│ ├── signature_detection.h
│ ├── pcap_reader.h
│ ├── live_sniffer.h
│ └── utils.h
├── config/
│ ├── signatures.txt
│ └── rules/
├── logs/
│ ├── alerts.log
│ └── traffic.log
└── README.md
```

---

## 🔧 Build Instructions (WSL/Linux)

### Install dependencies:

```
sudo apt update
sudo apt install g++ make libpcap-dev
```

### Compile:
```
g++ -std=c++17 src/*.cpp -I include -lpcap -o nids
```
---

## ▶️ Usage

### 1. Live Sniffing
```
sudo ./nids --live eth0
```

### 2. Analyze PCAP File
./nids --pcap sample.pcap


Logs will be stored in:
- `logs/alerts.log`
- `logs/traffic.log`

---

## 📌 Notes
- `generate_sqli.cpp` is moved to `tools/` (not part of main build).
- No PCAP files are included in the repo.
- This project was built and tested in WSL2 (Ubuntu) + libpcap.

---

## 💡 Author  
Rishit Dangeti  

