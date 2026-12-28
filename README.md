# IPOptimizer

[![GitHub Actions](https://github.com/Argh94/IPOptimizer/workflows/IPOptimizer/badge.svg)](https://github.com/Argh94/IPOptimizer/actions)
[![PHP Version](https://img.shields.io/badge/PHP-8.0-blue)](https://www.php.net)
[![Update Frequency](https://img.shields.io/badge/Updates-Every%205%20Hours-green)](https://github.com/Argh94/IPOptimizer)
[![License](https://img.shields.io/badge/License-MIT-yellow)](https://opensource.org/licenses/MIT)
[![Issues](https://img.shields.io/github/issues/Argh94/IPOptimizer)](https://github.com/Argh94/IPOptimizer/issues)

## 🚀 Network Optimization with Top IPs

**IPOptimizer** fetches a list of optimized IPs (IPv4 and IPv6) with the lowest latency from [Hostmonit](https://hostmonit.com/) every 5 hours. These IPs are ideal for configuring proxies, VPNs, or improving network performance.

**Last Updated:** 2026-12-28 03:36:49 +0330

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
| 198.41.208.170 | 80, 443, 8080 | 49 |
| 198.41.208.170 | 80, 443, 8080 | 49 |
| 198.41.208.249 | 80, 443, 8080 | 50 |
| 198.41.208.249 | 80, 443, 8080 | 50 |
| 198.41.208.5 | 80, 443, 8080 | 51 |
| 198.41.208.5 | 80, 443, 8080 | 51 |
| 198.41.209.201 | 80, 443, 8080 | 52 |
| 198.41.209.201 | 80, 443, 8080 | 52 |
| 198.41.209.150 | 80, 443, 8080 | 53 |
| 198.41.209.150 | 80, 443, 8080 | 53 |
| 104.19.145.192 | 80, 443, 8080 | 131 |
| 104.17.97.109 | 80, 443, 8080 | 131 |
| 104.19.61.59 | 80, 443, 8080 | 132 |
| 104.18.74.125 | 80, 443, 8080 | 139 |
| 104.18.15.153 | 80, 443, 8080 | 139 |

### IPv6
| IP | Suggested Ports | Latency (ms) |
|:---:|:---------------:|:------------:|
| [2606:4700:9760:43d0:9e71:5d01:5557:5b4] | 80, 443, 8080 | 3 |
| [2606:4700:0:eb3c:45b2:9294:cf5f:660a] | 80, 443, 8080 | 3 |
| [2606:4700:9760:43d0:9e71:5d01:5557:5b4] | 80, 443, 8080 | 3 |
| [2606:4700:0:eb3c:45b2:9294:cf5f:660a] | 80, 443, 8080 | 3 |
| [2606:4700:9760:43d0:9e71:5d01:5557:5b4] | 80, 443, 8080 | 3 |
| [2606:4700:0:eb3c:45b2:9294:cf5f:660a] | 80, 443, 8080 | 3 |
| [2606:4700:90d9:1faa:cc53:42e1:8177:ac64] | 80, 443, 8080 | 4 |
| [2606:4700:9760:2624:20b2:c81:6bb1:bb33] | 80, 443, 8080 | 4 |
| [2606:4700:90d9:1faa:cc53:42e1:8177:ac64] | 80, 443, 8080 | 4 |
| [2606:4700:9760:2624:20b2:c81:6bb1:bb33] | 80, 443, 8080 | 4 |
| [2606:4700:90d9:1faa:cc53:42e1:8177:ac64] | 80, 443, 8080 | 4 |
| [2606:4700:9760:2624:20b2:c81:6bb1:bb33] | 80, 443, 8080 | 4 |
| [2606:4700:0:3a6c:a1e6:3d10:9392:a472] | 80, 443, 8080 | 13 |
| [2606:4700:0:3a6c:a1e6:3d10:9392:a472] | 80, 443, 8080 | 13 |
| [2606:4700:0:3a6c:a1e6:3d10:9392:a472] | 80, 443, 8080 | 13 |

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
