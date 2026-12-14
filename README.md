# IPOptimizer

[![GitHub Actions](https://github.com/Argh94/IPOptimizer/workflows/IPOptimizer/badge.svg)](https://github.com/Argh94/IPOptimizer/actions)
[![PHP Version](https://img.shields.io/badge/PHP-8.0-blue)](https://www.php.net)
[![Update Frequency](https://img.shields.io/badge/Updates-Every%205%20Hours-green)](https://github.com/Argh94/IPOptimizer)
[![License](https://img.shields.io/badge/License-MIT-yellow)](https://opensource.org/licenses/MIT)
[![Issues](https://img.shields.io/github/issues/Argh94/IPOptimizer)](https://github.com/Argh94/IPOptimizer/issues)

## 🚀 Network Optimization with Top IPs

**IPOptimizer** fetches a list of optimized IPs (IPv4 and IPv6) with the lowest latency from [Hostmonit](https://hostmonit.com/) every 5 hours. These IPs are ideal for configuring proxies, VPNs, or improving network performance.

**Last Updated:** 2026-12-14 12:33:19 +0330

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
| 198.41.209.38 | 80, 443, 8080 | 67 |
| 198.41.209.38 | 80, 443, 8080 | 67 |
| 198.41.209.13 | 80, 443, 8080 | 82 |
| 198.41.209.13 | 80, 443, 8080 | 82 |
| 198.41.209.126 | 80, 443, 8080 | 85 |
| 198.41.209.126 | 80, 443, 8080 | 85 |
| 104.16.118.6 | 80, 443, 8080 | 135 |
| 198.41.208.198 | 80, 443, 8080 | 140 |
| 104.18.23.19 | 80, 443, 8080 | 140 |
| 198.41.208.198 | 80, 443, 8080 | 140 |
| 104.16.81.13 | 80, 443, 8080 | 142 |
| 104.17.185.159 | 80, 443, 8080 | 142 |
| 104.17.205.119 | 80, 443, 8080 | 144 |
| 162.159.128.206 | 80, 443, 8080 | 176 |
| 162.159.128.206 | 80, 443, 8080 | 176 |

### IPv6
| IP | Suggested Ports | Latency (ms) |
|:---:|:---------------:|:------------:|
| [2606:4700:9a68:afff:ee08:f3e6:25cf:62ed] | 80, 443, 8080 | 3 |
| [2606:4700:1f:8716:d993:6588:b52c:b4c8] | 80, 443, 8080 | 3 |
| [2606:4700:9a68:afff:ee08:f3e6:25cf:62ed] | 80, 443, 8080 | 3 |
| [2606:4700:1f:8716:d993:6588:b52c:b4c8] | 80, 443, 8080 | 3 |
| [2606:4700:9a68:afff:ee08:f3e6:25cf:62ed] | 80, 443, 8080 | 3 |
| [2606:4700:1f:8716:d993:6588:b52c:b4c8] | 80, 443, 8080 | 3 |
| [2606:4700:d0:6953:1c32:327b:800c:8ebd] | 80, 443, 8080 | 4 |
| [2606:4700:d0:6953:1c32:327b:800c:8ebd] | 80, 443, 8080 | 4 |
| [2606:4700:d0:6953:1c32:327b:800c:8ebd] | 80, 443, 8080 | 4 |
| [2606:4700:83b8:82c6:a485:cc7f:2e19:50a3] | 80, 443, 8080 | 184 |
| [2606:4700:83b8:82c6:a485:cc7f:2e19:50a3] | 80, 443, 8080 | 184 |
| [2606:4700:83b8:82c6:a485:cc7f:2e19:50a3] | 80, 443, 8080 | 184 |
| [2606:4700:83b8:9b91:8187:2b72:c8af:8f1d] | 80, 443, 8080 | 185 |
| [2606:4700:83b8:9b91:8187:2b72:c8af:8f1d] | 80, 443, 8080 | 185 |
| [2606:4700:83b8:9b91:8187:2b72:c8af:8f1d] | 80, 443, 8080 | 185 |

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
