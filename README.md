# IPOptimizer

[![GitHub Actions](https://github.com/Argh94/IPOptimizer/workflows/IPOptimizer/badge.svg)](https://github.com/Argh94/IPOptimizer/actions)
[![PHP Version](https://img.shields.io/badge/PHP-8.0-blue)](https://www.php.net)
[![Update Frequency](https://img.shields.io/badge/Updates-Every%205%20Hours-green)](https://github.com/Argh94/IPOptimizer)
[![License](https://img.shields.io/badge/License-MIT-yellow)](https://opensource.org/licenses/MIT)
[![Issues](https://img.shields.io/github/issues/Argh94/IPOptimizer)](https://github.com/Argh94/IPOptimizer/issues)

## 🚀 Network Optimization with Top IPs

**IPOptimizer** fetches a list of optimized IPs (IPv4 and IPv6) with the lowest latency from [Hostmonit](https://hostmonit.com/) every 5 hours. These IPs are ideal for configuring proxies, VPNs, or improving network performance.

**Last Updated:** 2026-12-25 04:00:58 +0330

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
| 198.41.209.183 | 80, 443, 8080 | 50 |
| 198.41.209.183 | 80, 443, 8080 | 50 |
| 198.41.208.129 | 80, 443, 8080 | 52 |
| 198.41.208.129 | 80, 443, 8080 | 52 |
| 198.41.208.109 | 80, 443, 8080 | 55 |
| 198.41.208.109 | 80, 443, 8080 | 55 |
| 198.41.208.249 | 80, 443, 8080 | 81 |
| 198.41.208.249 | 80, 443, 8080 | 81 |
| 162.159.246.51 | 80, 443, 8080 | 144 |
| 104.19.186.234 | 80, 443, 8080 | 144 |
| 104.16.227.6 | 80, 443, 8080 | 148 |
| 104.16.0.196 | 80, 443, 8080 | 149 |
| 104.21.232.252 | 80, 443, 8080 | 150 |
| 162.159.135.107 | 80, 443, 8080 | 163 |
| 162.159.135.107 | 80, 443, 8080 | 163 |

### IPv6
| IP | Suggested Ports | Latency (ms) |
|:---:|:---------------:|:------------:|
| [2606:4700:90d4:55a5:b1ce:5b99:c6fa:176c] | 80, 443, 8080 | 3 |
| [2606:4700:8deb:da0f:90a4:4564:5195:511f] | 80, 443, 8080 | 3 |
| [2606:4700:8deb:2b27:c6f7:e39f:ad0b:2b31] | 80, 443, 8080 | 3 |
| [2606:4700:90d4:55a5:b1ce:5b99:c6fa:176c] | 80, 443, 8080 | 3 |
| [2606:4700:8deb:da0f:90a4:4564:5195:511f] | 80, 443, 8080 | 3 |
| [2606:4700:8deb:2b27:c6f7:e39f:ad0b:2b31] | 80, 443, 8080 | 3 |
| [2606:4700:90d4:55a5:b1ce:5b99:c6fa:176c] | 80, 443, 8080 | 3 |
| [2606:4700:8deb:da0f:90a4:4564:5195:511f] | 80, 443, 8080 | 3 |
| [2606:4700:8deb:2b27:c6f7:e39f:ad0b:2b31] | 80, 443, 8080 | 3 |
| [2606:4700:d1:f3f3:73b9:33e4:f2e4:ea6c] | 80, 443, 8080 | 13 |
| [2606:4700:d1:9d9c:2873:2977:46c9:43e8] | 80, 443, 8080 | 13 |
| [2606:4700:d1:f3f3:73b9:33e4:f2e4:ea6c] | 80, 443, 8080 | 13 |
| [2606:4700:d1:9d9c:2873:2977:46c9:43e8] | 80, 443, 8080 | 13 |
| [2606:4700:d1:f3f3:73b9:33e4:f2e4:ea6c] | 80, 443, 8080 | 13 |
| [2606:4700:d1:9d9c:2873:2977:46c9:43e8] | 80, 443, 8080 | 13 |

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
