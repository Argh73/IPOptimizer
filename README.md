# IPOptimizer

[![GitHub Actions](https://github.com/Argh94/IPOptimizer/workflows/IPOptimizer/badge.svg)](https://github.com/Argh94/IPOptimizer/actions)
[![PHP Version](https://img.shields.io/badge/PHP-8.0-blue)](https://www.php.net)
[![Update Frequency](https://img.shields.io/badge/Updates-Every%205%20Hours-green)](https://github.com/Argh94/IPOptimizer)
[![License](https://img.shields.io/badge/License-MIT-yellow)](https://opensource.org/licenses/MIT)
[![Issues](https://img.shields.io/github/issues/Argh94/IPOptimizer)](https://github.com/Argh94/IPOptimizer/issues)

## 🚀 Network Optimization with Top IPs

**IPOptimizer** fetches a list of optimized IPs (IPv4 and IPv6) with the lowest latency from [Hostmonit](https://hostmonit.com/) every 5 hours. These IPs are ideal for configuring proxies, VPNs, or improving network performance.

**Last Updated:** 2026-12-20 16:14:45 +0330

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
| 198.41.208.155 | 80, 443, 8080 | 50 |
| 198.41.208.155 | 80, 443, 8080 | 50 |
| 198.41.208.1 | 80, 443, 8080 | 54 |
| 198.41.208.1 | 80, 443, 8080 | 54 |
| 198.41.209.7 | 80, 443, 8080 | 86 |
| 198.41.209.7 | 80, 443, 8080 | 86 |
| 198.41.209.161 | 80, 443, 8080 | 98 |
| 198.41.209.161 | 80, 443, 8080 | 98 |
| 104.16.208.35 | 80, 443, 8080 | 135 |
| 104.19.140.210 | 80, 443, 8080 | 143 |
| 104.16.136.146 | 80, 443, 8080 | 143 |
| 104.18.3.170 | 80, 443, 8080 | 145 |
| 162.159.160.241 | 80, 443, 8080 | 149 |
| 104.25.63.142 | 80, 443, 8080 | 149 |
| 162.159.160.241 | 80, 443, 8080 | 149 |

### IPv6
| IP | Suggested Ports | Latency (ms) |
|:---:|:---------------:|:------------:|
| [2606:4700:8ddf:b359:3f8d:217f:1241:6b44] | 80, 443, 8080 | 3 |
| [2606:4700:8ddf:6536:2cce:331c:4c58:6f72] | 80, 443, 8080 | 3 |
| [2606:4700:9644:210a:2e07:96f7:21e4:78e4] | 80, 443, 8080 | 3 |
| [2606:4700:9644:b07c:87d5:b2d:88b9:5430] | 80, 443, 8080 | 3 |
| [2606:4700:11:8583:1d0b:837d:2820:cffa] | 80, 443, 8080 | 3 |
| [2606:4700:8ddf:b359:3f8d:217f:1241:6b44] | 80, 443, 8080 | 3 |
| [2606:4700:8ddf:6536:2cce:331c:4c58:6f72] | 80, 443, 8080 | 3 |
| [2606:4700:9644:210a:2e07:96f7:21e4:78e4] | 80, 443, 8080 | 3 |
| [2606:4700:9644:b07c:87d5:b2d:88b9:5430] | 80, 443, 8080 | 3 |
| [2606:4700:11:8583:1d0b:837d:2820:cffa] | 80, 443, 8080 | 3 |
| [2606:4700:8ddf:b359:3f8d:217f:1241:6b44] | 80, 443, 8080 | 3 |
| [2606:4700:8ddf:6536:2cce:331c:4c58:6f72] | 80, 443, 8080 | 3 |
| [2606:4700:9644:210a:2e07:96f7:21e4:78e4] | 80, 443, 8080 | 3 |
| [2606:4700:9644:b07c:87d5:b2d:88b9:5430] | 80, 443, 8080 | 3 |
| [2606:4700:11:8583:1d0b:837d:2820:cffa] | 80, 443, 8080 | 3 |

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
