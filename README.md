# IPOptimizer

[![GitHub Actions](https://github.com/Argh94/IPOptimizer/workflows/IPOptimizer/badge.svg)](https://github.com/Argh94/IPOptimizer/actions)
[![PHP Version](https://img.shields.io/badge/PHP-8.0-blue)](https://www.php.net)
[![Update Frequency](https://img.shields.io/badge/Updates-Every%205%20Hours-green)](https://github.com/Argh94/IPOptimizer)
[![License](https://img.shields.io/badge/License-MIT-yellow)](https://opensource.org/licenses/MIT)
[![Issues](https://img.shields.io/github/issues/Argh94/IPOptimizer)](https://github.com/Argh94/IPOptimizer/issues)

## 🚀 Network Optimization with Top IPs

**IPOptimizer** fetches a list of optimized IPs (IPv4 and IPv6) with the lowest latency from [Hostmonit](https://hostmonit.com/) every 5 hours. These IPs are ideal for configuring proxies, VPNs, or improving network performance.

**Last Updated:** 2026-12-10 12:27:13 +0330

**JSON Files**: The `ipv4.json`, `ipv6.json`, and `export.json` files are available in the [Releases section](https://github.com/Argh94/IPOptimizer/releases).

## ✨ Features
- 📡 **Low-Latency IPs**: Sorted by lowest latency.
- 🔍 **Suggested Ports**: Open ports (80, 443, 8080) are automatically checked.
- ⏰ **Regular Updates**: Every 5 hours via GitHub Actions.
- 📄 **JSON Outputs**: Data is stored in the Releases section (`ipv4.json`, `ipv6.json`, `export.json`).

## 📋 Optimized IPs

**Note:** The displayed ports have been checked by the server, but they may vary depending on your network. For verification, use [YouGetSignal](https://www.yougetsignal.com/tools/open-ports/) (IPv4) or [Nmap](https://nmap.org/) (IPv6).

### IPv4
| IP | Suggested Ports | Latency (ms) |
|:---:|:---------------:|:------------:|
| 104.19.117.46 | 80, 443, 8080 | 143 |
| 162.159.245.55 | 80, 443, 8080 | 153 |
| 162.159.160.235 | 80, 443, 8080 | 154 |
| 162.159.160.235 | 80, 443, 8080 | 154 |
| 104.21.67.12 | 80, 443, 8080 | 155 |
| 172.67.89.251 | 80, 443, 8080 | 156 |
| 104.27.38.27 | 80, 443, 8080 | 157 |
| 162.159.128.34 | 80, 443, 8080 | 161 |
| 162.159.128.113 | 80, 443, 8080 | 161 |
| 162.159.128.34 | 80, 443, 8080 | 161 |
| 162.159.128.113 | 80, 443, 8080 | 161 |
| 162.159.128.41 | 80, 443, 8080 | 162 |
| 162.159.128.90 | 80, 443, 8080 | 162 |
| 162.159.128.41 | 80, 443, 8080 | 162 |
| 162.159.128.90 | 80, 443, 8080 | 162 |

### IPv6
| IP | Suggested Ports | Latency (ms) |
|:---:|:---------------:|:------------:|
| [2606:4700:9b0f:a299:1ca3:cd7:617d:cf9f] | 80, 443, 8080 | 3 |
| [2606:4700:8d72:af39:4559:a126:b8f5:1e13] | 80, 443, 8080 | 3 |
| [2606:4700:9b0f:7eee:d723:eaf9:eb:90ed] | 80, 443, 8080 | 3 |
| [2606:4700:964e:8ea5:94db:8146:1189:6b91] | 80, 443, 8080 | 3 |
| [2606:4700:13f:a8dc:3ef:c342:7fc8:fbe3] | 80, 443, 8080 | 3 |
| [2606:4700:9b0f:a299:1ca3:cd7:617d:cf9f] | 80, 443, 8080 | 3 |
| [2606:4700:8d72:af39:4559:a126:b8f5:1e13] | 80, 443, 8080 | 3 |
| [2606:4700:9b0f:7eee:d723:eaf9:eb:90ed] | 80, 443, 8080 | 3 |
| [2606:4700:964e:8ea5:94db:8146:1189:6b91] | 80, 443, 8080 | 3 |
| [2606:4700:13f:a8dc:3ef:c342:7fc8:fbe3] | 80, 443, 8080 | 3 |
| [2606:4700:9b0f:a299:1ca3:cd7:617d:cf9f] | 80, 443, 8080 | 3 |
| [2606:4700:8d72:af39:4559:a126:b8f5:1e13] | 80, 443, 8080 | 3 |
| [2606:4700:9b0f:7eee:d723:eaf9:eb:90ed] | 80, 443, 8080 | 3 |
| [2606:4700:964e:8ea5:94db:8146:1189:6b91] | 80, 443, 8080 | 3 |
| [2606:4700:13f:a8dc:3ef:c342:7fc8:fbe3] | 80, 443, 8080 | 3 |

## 🛠️ Installation and Usage
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/Argh94/IPOptimizer.git
   ```
2. **PHP Setup**:
   - Install PHP 8.0 or higher.
   - Set the Hostmonit API key in the `HOSTMONIT_API_KEY` environment variable:
     ```bash
     export HOSTMONIT_API_KEY="your-api-key"
     ```
3. **Run the Script**:
   ```bash
   php scripts/fetch_ips.php
   ```
4. **Check Output**:
   - JSON files are available in the [Releases section](https://github.com/Argh94/IPOptimizer/releases).
   - IP list in `README.md`.

## 📬 Support
- 🐛 **Report Issues**: [Issues](https://github.com/Argh94/IPOptimizer/issues)
- 📧 **Contact**: [ircfspace@gmail.com](mailto:ircfspace@gmail.com)

## 📄 License
This project is licensed under the [MIT License](https://github.com/Argh94/HandWave/blob/main/LICENCE).
