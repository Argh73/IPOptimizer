# IPOptimizer

[![GitHub Actions](https://github.com/Argh94/IPOptimizer/workflows/IPOptimizer/badge.svg)](https://github.com/Argh94/IPOptimizer/actions)
[![PHP Version](https://img.shields.io/badge/PHP-8.0-blue)](https://www.php.net)
[![Update Frequency](https://img.shields.io/badge/Updates-Every%205%20Hours-green)](https://github.com/Argh94/IPOptimizer)
[![License](https://img.shields.io/badge/License-MIT-yellow)](https://opensource.org/licenses/MIT)
[![Issues](https://img.shields.io/github/issues/Argh94/IPOptimizer)](https://github.com/Argh94/IPOptimizer/issues)

## 🚀 Network Optimization with Top IPs

**IPOptimizer** fetches a list of optimized IPs (IPv4 and IPv6) with the lowest latency from [Hostmonit](https://hostmonit.com/) every 5 hours. These IPs are ideal for configuring proxies, VPNs, or improving network performance.

**Last Updated:** 2026-12-16 12:46:05 +0330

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
| 198.41.209.47 | 80, 443, 8080 | 49 |
| 198.41.209.47 | 80, 443, 8080 | 49 |
| 198.41.209.20 | 80, 443, 8080 | 52 |
| 198.41.209.20 | 80, 443, 8080 | 52 |
| 198.41.208.46 | 80, 443, 8080 | 54 |
| 198.41.208.46 | 80, 443, 8080 | 54 |
| 198.41.209.15 | 80, 443, 8080 | 64 |
| 198.41.209.15 | 80, 443, 8080 | 64 |
| 198.41.209.179 | 80, 443, 8080 | 67 |
| 198.41.209.179 | 80, 443, 8080 | 67 |
| 104.18.193.23 | 80, 443, 8080 | 135 |
| 104.19.17.123 | 80, 443, 8080 | 141 |
| 104.19.188.83 | 80, 443, 8080 | 141 |
| 104.16.152.79 | 80, 443, 8080 | 143 |
| 104.16.101.220 | 80, 443, 8080 | 150 |

### IPv6
| IP | Suggested Ports | Latency (ms) |
|:---:|:---------------:|:------------:|
| [2606:4700:8390:2c7b:d8b5:e3c4:4191:fb8c] | 80, 443, 8080 | 3 |
| [2606:4700:8395:1f69:c783:4989:1d4:f8fc] | 80, 443, 8080 | 3 |
| [2606:4700:8390:62d2:a786:f95c:d241:64f4] | 80, 443, 8080 | 3 |
| [2606:4700:9b0b:e690:3f8b:a248:e056:86e3] | 80, 443, 8080 | 3 |
| [2606:4700:130:6cb:4faf:b376:1c97:4409] | 80, 443, 8080 | 3 |
| [2606:4700:8390:2c7b:d8b5:e3c4:4191:fb8c] | 80, 443, 8080 | 3 |
| [2606:4700:8395:1f69:c783:4989:1d4:f8fc] | 80, 443, 8080 | 3 |
| [2606:4700:8390:62d2:a786:f95c:d241:64f4] | 80, 443, 8080 | 3 |
| [2606:4700:9b0b:e690:3f8b:a248:e056:86e3] | 80, 443, 8080 | 3 |
| [2606:4700:130:6cb:4faf:b376:1c97:4409] | 80, 443, 8080 | 3 |
| [2606:4700:8390:2c7b:d8b5:e3c4:4191:fb8c] | 80, 443, 8080 | 3 |
| [2606:4700:8395:1f69:c783:4989:1d4:f8fc] | 80, 443, 8080 | 3 |
| [2606:4700:8390:62d2:a786:f95c:d241:64f4] | 80, 443, 8080 | 3 |
| [2606:4700:9b0b:e690:3f8b:a248:e056:86e3] | 80, 443, 8080 | 3 |
| [2606:4700:130:6cb:4faf:b376:1c97:4409] | 80, 443, 8080 | 3 |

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
