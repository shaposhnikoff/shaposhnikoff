<h1 align="center">Hi, I'm Max Shaposhnikov 👋</h1>

<p align="center">
  <b>Senior / Principal DevOps &amp; Platform Engineer</b> · Kyiv, Ukraine · Amateur radio <b>UT3UDX</b>
</p>

<p align="center">
  <a href="https://shaposhnikoff.dev"><img src="https://img.shields.io/badge/shaposhnikoff.dev-blog%20%26%20notes-222?style=flat-square" alt="Website: shaposhnikoff.dev"></a>
  <a href="https://www.linkedin.com/in/shaposhnikovmaksym"><img src="https://img.shields.io/badge/LinkedIn-connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://shaposhnikoff.dev/contact/"><img src="https://img.shields.io/badge/contact-email-555?style=flat-square" alt="Contact"></a>
  <img src="https://img.shields.io/badge/callsign-UT3UDX%20·%20KN88-c51a4a?style=flat-square" alt="Callsign UT3UDX, grid KN88">
</p>

---

I've spent **20+ years** building, automating and running infrastructure, from
bare-metal sysadmin work to multi-account cloud platforms. Today I work at
**SoftServe** on platform engineering for enterprise clients on **AWS** and
**Azure**.

Outside work I write open-source tools for amateur radio, home solar and
energy monitoring, and ESP32 displays, and I use them every day at home.

## 🧭 What I do

- 🏗️ **Platform engineering**: internal developer platforms, golden paths,
  reusable CI/CD and IaC building blocks
- ☁️ **Cloud**: AWS multi-account and Azure multi-subscription landing zones,
  networking, identity, isolation
- 📜 **Infrastructure as Code**: Terraform / Terragrunt modules, policy and
  drift control
- ☸️ **Kubernetes & GitOps**: AKS, Helm, ArgoCD
- 🔄 **CI/CD and source-control migrations**: large-scale, zero-data-loss
  moves of repositories, pipelines and permissions
- 🔐 **Supply-chain security**: repository hardening, code/secret/dependency
  scanning pipelines ([see my hardening kit](https://github.com/shaposhnikoff/template))
- 📡 **Observability**: metrics, logs, APM, SLOs and alerting that people
  actually act on
- 💸 **FinOps**: tagging, rightsizing, cost reporting

## 🚀 Featured projects

### 📻 Amateur radio

| Project | What it is | Stack |
| --- | --- | --- |
| [**gospot-radio**](https://github.com/shaposhnikoff/gospot-radio) | Digital-voice hotspot dashboard and radio stack for the Raspberry Pi. Pi-Star compatible on disk, PHP-free in operation, shipped as `.deb` from its own apt repo | Go · Debian packaging · GitHub Actions |
| [**gospot-hostfiles**](https://github.com/shaposhnikoff/gospot-hostfiles) | Host files and ID databases for GoSpot hotspots, rebuilt from primary sources every 6 hours and served from GitHub Pages | Python stdlib · GitHub Pages |
| [**wsprbeacon**](https://github.com/shaposhnikoff/wsprbeacon) | Console WSPR beacon: encodes the message, sends 4-FSK audio to the rig's USB sound card and drives frequency/PTT via hamlib `rigctld` | Go · miniaudio · hamlib |
| [**cw-trainer**](https://github.com/shaposhnikoff/cw-trainer) | Morse code trainers for iambic paddles: real-time decoding, Koch mode, group drills | Go · evdev · ALSA |
| [**Raspberry_Ham_Keypad**](https://github.com/shaposhnikoff/Raspberry_Ham_Keypad) | Userspace daemon that turns any USB keypad into radio-control macros, with a web UI | Python · evdev |

### ⚡ Home energy & IoT

| Project | What it is | Stack |
| --- | --- | --- |
| [**esp32-deye-hmi**](https://github.com/shaposhnikoff/esp32-deye-hmi) | 7" touchscreen monitor for a Deye hybrid inverter, with an outage-schedule dial for the Kyiv region | ESP32-S3 · LVGL · C |
| [**deye-6-modbus-management**](https://github.com/shaposhnikoff/deye-6-modbus-management) | Read-only Modbus RTU monitoring for a Deye inverter on a Raspberry Pi; no write paths by design | Python · Modbus · Prometheus |
| [**solarman-deye-prometheus-grafana-**](https://github.com/shaposhnikoff/solarman-deye-prometheus-grafana-) | Prometheus exporter for Deye inverters with a Solarman V5 logger | Python · Docker · Grafana |
| [**esp32-ukraine-alert-map**](https://github.com/shaposhnikoff/esp32-ukraine-alert-map) | Air-raid alert map for Kyiv and Kyiv Oblast on an ESP32-S3 display, with ready-to-flash firmware | C++ · ESP32-S3 |
| [**esp32-weather-station**](https://github.com/shaposhnikoff/esp32-weather-station) | Touch weather station on a 1024×600 display using Open-Meteo, with a desktop preview of the same UI | C · LVGL |

### 🛠️ DevOps tooling

| Project | What it is | Stack |
| --- | --- | --- |
| [**kvpass**](https://github.com/shaposhnikoff/kvpass) | `pass`-like CLI password manager that stores secrets in Azure Key Vault | Python · Azure |
| [**template**](https://github.com/shaposhnikoff/template) | Every GitHub special file with examples, plus a repository hardening kit: rulesets, scanning pipelines, `gh` script and Terraform | GitHub Actions · Bash · Terraform |
| [**mikrotik-wg-flask**](https://github.com/shaposhnikoff/mikrotik-wg-flask) | WireGuard server/client config generator for MikroTik RouterOS, with QR codes | Python · Flask · HTMX |
| [**telegram_console**](https://github.com/shaposhnikoff/telegram_console) | Terminal Telegram client for a personal account | Go · MTProto · Bubble Tea |

## 🛠️ Tech stack

**Cloud & infrastructure**<br>
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Terragrunt](https://img.shields.io/badge/Terragrunt-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Packer](https://img.shields.io/badge/Packer-02A8EF?style=flat-square&logo=packer&logoColor=white)

**CI/CD & source control**<br>
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)

**Observability**<br>
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Dynatrace](https://img.shields.io/badge/Dynatrace-1496FF?style=flat-square&logo=dynatrace&logoColor=white)
![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white)

**Languages & automation**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![C/C++](https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)

**Data**<br>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

**Homelab & hardware**<br>
![MikroTik](https://img.shields.io/badge/MikroTik-293239?style=flat-square&logo=mikrotik&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Home Assistant](https://img.shields.io/badge/Home_Assistant-18BCF2?style=flat-square&logo=homeassistant&logoColor=white)

## 📻 Beyond the terminal

- Licensed radio amateur **UT3UDX** (KN88): Yaesu FTDX10 and FT-891; FT8/FT4,
  WSPR, SSB, learning CW on a paddle; DMR and C4FM through my own hotspot
- Home solar: a Deye hybrid inverter, Shelly and Tasmota devices, all
  monitored in Prometheus and Grafana
- Writing long-form notes on networking, homelab and radio at
  [shaposhnikoff.dev](https://shaposhnikoff.dev)

## 📈 Activity

<p align="center">
  <img src="github-metrics.svg" alt="GitHub activity metrics for shaposhnikoff, updated daily">
</p>

---

<p align="center"><i>Infrastructure is code. Code is craft. Craft takes time.</i></p>
