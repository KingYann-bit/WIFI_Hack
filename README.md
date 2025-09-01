# WIFI_CRACK - Automated WiFi Handshake Capture & Crack Script

## 📌 Description
`WIFI_CRACK` is a Bash script that automates the process of:
- Scanning nearby WiFi networks
- Capturing WPA/WPA2 handshakes
- Performing deauthentication attacks
- Cracking captured handshakes using either **aircrack-ng** or **hashcat**

It provides a colorful interface with ASCII art using **lolcat**.

---

## ⚙️ Requirements
Make sure the following tools are installed on your system:
- aircrack-ng
- hashcat
- hcxtools
- ruby
- lolcat

Install them with:
```bash
sudo apt update
sudo apt install -y aircrack-ng hashcat hcxtools ruby
sudo gem install lolcat
