# IPOptimizer

[![GitHub Actions](https://github.com/Argh94/IPOptimizer/workflows/IPOptimizer/badge.svg)](https://github.com/Argh94/IPOptimizer/actions)
[![PHP Version](https://img.shields.io/badge/PHP-8.0-blue)](https://www.php.net)
[![Update Frequency](https://img.shields.io/badge/Updates-Every%205%20Hours-green)](https://github.com/Argh94/IPOptimizer)
[![License](https://img.shields.io/badge/License-MIT-yellow)](https://opensource.org/licenses/MIT)
[![Issues](https://img.shields.io/github/issues/Argh94/IPOptimizer)](https://github.com/Argh94/IPOptimizer/issues)

## 🚀 Network Optimization with Top IPs

**IPOptimizer** fetches a list of optimized IPs (IPv4 and IPv6) with the lowest latency from [Hostmonit](https://hostmonit.com/) every 5 hours. These IPs are ideal for configuring proxies, VPNs, or improving network performance.

**Last Updated:** 2026-12-01 12:58:16 +0330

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
| 198.41.211.83 | 80, 443, 8080 | 64 |
| 104.16.156.216 | 80, 443, 8080 | 139 |
| 104.16.170.6 | 80, 443, 8080 | 141 |
| 104.18.137.126 | 80, 443, 8080 | 142 |
| 104.17.206.86 | 80, 443, 8080 | 143 |
| 162.159.160.235 | 80, 443, 8080 | 154 |
| 162.159.160.235 | 80, 443, 8080 | 154 |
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
| [2606:4700:9c6b:c95d:101c:902c:1280:cddf] | 80, 443, 8080 | 3 |
| [2606:4700:99e9:9391:766c:d84e:37fe:eb3] | 80, 443, 8080 | 3 |
| [2606:4700:9c6b:ea94:70f:4e70:353e:a14a] | 80, 443, 8080 | 3 |
| [2606:4700:2:138d:b7b3:44a4:3e9c:9454] | 80, 443, 8080 | 3 |
| [2606:4700:9c6b:c95d:101c:902c:1280:cddf] | 80, 443, 8080 | 3 |
| [2606:4700:99e9:9391:766c:d84e:37fe:eb3] | 80, 443, 8080 | 3 |
| [2606:4700:9c6b:ea94:70f:4e70:353e:a14a] | 80, 443, 8080 | 3 |
| [2606:4700:2:138d:b7b3:44a4:3e9c:9454] | 80, 443, 8080 | 3 |
| [2606:4700:9c6b:c95d:101c:902c:1280:cddf] | 80, 443, 8080 | 3 |
| [2606:4700:99e9:9391:766c:d84e:37fe:eb3] | 80, 443, 8080 | 3 |
| [2606:4700:9c6b:ea94:70f:4e70:353e:a14a] | 80, 443, 8080 | 3 |
| [2606:4700:2:138d:b7b3:44a4:3e9c:9454] | 80, 443, 8080 | 3 |
| [2606:4700:99e9:2db4:ffca:6176:7917:a427] | 80, 443, 8080 | 4 |
| [2606:4700:99e9:2db4:ffca:6176:7917:a427] | 80, 443, 8080 | 4 |
| [2606:4700:99e9:2db4:ffca:6176:7917:a427] | 80, 443, 8080 | 4 |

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
