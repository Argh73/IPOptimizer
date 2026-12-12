# IPOptimizer

[![GitHub Actions](https://github.com/Argh94/IPOptimizer/workflows/IPOptimizer/badge.svg)](https://github.com/Argh94/IPOptimizer/actions)
[![PHP Version](https://img.shields.io/badge/PHP-8.0-blue)](https://www.php.net)
[![Update Frequency](https://img.shields.io/badge/Updates-Every%205%20Hours-green)](https://github.com/Argh94/IPOptimizer)
[![License](https://img.shields.io/badge/License-MIT-yellow)](https://opensource.org/licenses/MIT)
[![Issues](https://img.shields.io/github/issues/Argh94/IPOptimizer)](https://github.com/Argh94/IPOptimizer/issues)

## 🚀 Network Optimization with Top IPs

**IPOptimizer** fetches a list of optimized IPs (IPv4 and IPv6) with the lowest latency from [Hostmonit](https://hostmonit.com/) every 5 hours. These IPs are ideal for configuring proxies, VPNs, or improving network performance.

**Last Updated:** 2026-12-13 02:05:26 +0330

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
| 162.159.46.100 | 80, 443, 8080 | 65 |
| 104.18.170.3 | 80, 443, 8080 | 138 |
| 104.17.143.249 | 80, 443, 8080 | 138 |
| 104.16.143.86 | 80, 443, 8080 | 139 |
| 104.19.6.189 | 80, 443, 8080 | 139 |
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
| [2606:4700:90cf:fa8:6d5c:dd51:689:559d] | 80, 443, 8080 | 3 |
| [2606:4700:90cf:32e5:5c63:3226:3621:981] | 80, 443, 8080 | 3 |
| [2606:4700:440c:9652:7aa4:b7ef:f55f:19c8] | 80, 443, 8080 | 3 |
| [2606:4700:976f:f42b:72c:3759:b166:6a9e] | 80, 443, 8080 | 3 |
| [2606:4700:90cf:fa8:6d5c:dd51:689:559d] | 80, 443, 8080 | 3 |
| [2606:4700:90cf:32e5:5c63:3226:3621:981] | 80, 443, 8080 | 3 |
| [2606:4700:440c:9652:7aa4:b7ef:f55f:19c8] | 80, 443, 8080 | 3 |
| [2606:4700:976f:f42b:72c:3759:b166:6a9e] | 80, 443, 8080 | 3 |
| [2606:4700:90cf:fa8:6d5c:dd51:689:559d] | 80, 443, 8080 | 3 |
| [2606:4700:90cf:32e5:5c63:3226:3621:981] | 80, 443, 8080 | 3 |
| [2606:4700:440c:9652:7aa4:b7ef:f55f:19c8] | 80, 443, 8080 | 3 |
| [2606:4700:976f:f42b:72c:3759:b166:6a9e] | 80, 443, 8080 | 3 |
| [2606:4700:1f:a70:869f:a368:49ca:746f] | 80, 443, 8080 | 13 |
| [2606:4700:1f:a70:869f:a368:49ca:746f] | 80, 443, 8080 | 13 |
| [2606:4700:1f:a70:869f:a368:49ca:746f] | 80, 443, 8080 | 13 |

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
