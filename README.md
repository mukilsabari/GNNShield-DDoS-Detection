# GNNShield — Real-Time DDoS Attack Detection & Network Classification



This project implements a real-time Distributed Denial of Service (DDoS) detection and network traffic classification system using Graph Neural Networks (GNNs). Instead of analyzing packets in isolation, it models network relationships as a graph to catch coordinated attacks, paired with live monitoring, PCAP analysis, alerting, and automated firewall mitigation.



## 🚀 Key Features



- **Real-Time DDoS Detection:** Continuously monitors network traffic and classifies malicious anomalies using a GNN model.

- **Automated Firewall Mitigation:** Manages firewall rules automatically to block detected malicious source IPs.

- **Monitoring Dashboard:** Displays live detection status, alerts, and network activity in one place.

- **Alerting & Logging:** Tracks security events and triggers alerts when an attack is detected.

- **PCAP Analysis:** Inspects recorded `.pcap` capture files for offline traffic analysis.

- **Traffic & Attack Simulators:** Includes built-in simulators to generate DDoS and enhanced attack scenarios for safe testing.



## 🏗️ Architecture



The system follows an end-to-end **Monitor → Detect → Mitigate** workflow:



- **Traffic Ingestion:** Captures live network activity or loads recorded `.pcap` files for offline inspection.

- **GNN Model & Classification:** Uses a Graph Neural Network to identify abnormal, coordinated traffic patterns and flag DDoS attacks.

- **Alerting & Logging:** Records detection events and sends alerts when suspicious activity crosses configured thresholds.

- **Automated Mitigation:** Applies firewall rules (with administrator privileges) to block offending sources while updating the dashboard.



## 📁 Project Structure



- `gnnshield_detector.py` — Core real-time DDoS detection engine.

- `gnnshield_model.py` — Graph Neural Network architecture.

- `gnnshield_trainer.py` — Model training script.

- `gnnshield_dashboard.py` — Monitoring dashboard for live network activity.

- `gnnshield_firewall.py` — Automated firewall rule management.

- `gnnshield_alerting.py` — Alert notification module.

- `gnnshield_pcap_analyzer.py` — Offline `.pcap` packet analyzer.

- `gnnshield_ddos_traffic_simulator.py` — DDoS traffic simulator for testing.

- `gnnshield_enhanced_attack_simulator.py` — Enhanced attack scenario simulator.

- `gnnshield_config.py` — Centralized configuration settings.

- `gnnshield_logger.py` — Event and error logging utility.

- `gnnshield_check_dependencies.py` — Environment and package checker.

- `requirements.txt` — Python package dependencies.

- `install.bat` — Windows dependency installation script.

- `run_gnnshield.bat` — Standard launch script.

- `start_gnnshield_admin.bat` — Administrator launch script (required for firewall blocking).



## 🛠️ Installation



### Prerequisites

- Python 3.8+

- Windows (for the `.bat` setup/launch scripts and automated firewall rules)



### Quick Setup (Windows)

Run `install.bat` to install the required dependencies, or install them manually with:

```bash

pip install -r requirements.txt

```



Verify that your environment is ready:

```bash

python gnnshield_check_dependencies.py

```



## 🖥️ Usage



### 1. Training the Model

To train the GNN model:

```bash

python gnnshield_trainer.py

```



### 2. Running GNNShield

- Run `run_gnnshield.bat` for standard monitoring.

- Run `start_gnnshield_admin.bat` to launch with administrator privileges (required for `gnnshield_firewall.py` to block malicious IPs).



### 3. Testing with Simulated Traffic (Optional)

Run either simulator to test detection and alerting on a controlled network:

```bash

python gnnshield_ddos_traffic_simulator.py

```

or

```bash

python gnnshield_enhanced_attack_simulator.py

```



## 📊 Why GNN for DDoS?



Traditional machine learning methods often inspect individual packets or flows in isolation. Because DDoS attacks are distributed across multiple sources, a GNN looks at the bigger picture:



- Spots coordinated traffic coming from multiple source IPs at once.

- Detects sudden surges converging on a single target.

- Separates malicious attack patterns from normal background noise.



## 📜 License



This project is developed for educational and research purposes in cybersecurity and graph machine learning. Only run the traffic simulators and firewall tools on networks you own or have explicit permission to test.
