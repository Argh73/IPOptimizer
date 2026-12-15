# IPOptimizer

[![GitHub Actions](https://github.com/Argh94/IPOptimizer/workflows/IPOptimizer/badge.svg)](https://github.com/Argh94/IPOptimizer/actions)
[![PHP Version](https://img.shields.io/badge/PHP-8.0-blue)](https://www.php.net)
[![Update Frequency](https://img.shields.io/badge/Updates-Every%205%20Hours-green)](https://github.com/Argh94/IPOptimizer)
[![License](https://img.shields.io/badge/License-MIT-yellow)](https://opensource.org/licenses/MIT)
[![Issues](https://img.shields.io/github/issues/Argh94/IPOptimizer)](https://github.com/Argh94/IPOptimizer/issues)

## 🚀 Network Optimization with Top IPs

**IPOptimizer** fetches a list of optimized IPs (IPv4 and IPv6) with the lowest latency from [Hostmonit](https://hostmonit.com/) every 5 hours. These IPs are ideal for configuring proxies, VPNs, or improving network performance.

**Last Updated:** 2026-12-15 18:31:27 +0330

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
| 198.41.209.64 | 80, 443, 8080 | 69 |
| 162.159.46.120 | 80, 443, 8080 | 69 |
| 198.41.209.64 | 80, 443, 8080 | 69 |
| 104.18.24.33 | 80, 443, 8080 | 142 |
| 104.19.153.208 | 80, 443, 8080 | 144 |
| 104.16.103.208 | 80, 443, 8080 | 144 |
| 162.159.160.127 | 80, 443, 8080 | 146 |
| 162.159.160.127 | 80, 443, 8080 | 146 |
| 104.18.12.154 | 80, 443, 8080 | 149 |
| 198.41.208.250 | 80, 443, 8080 | 156 |
| 198.41.208.250 | 80, 443, 8080 | 156 |
| 198.41.209.237 | 80, 443, 8080 | 158 |
| 198.41.209.237 | 80, 443, 8080 | 158 |
| 162.159.152.228 | 80, 443, 8080 | 165 |
| 162.159.152.228 | 80, 443, 8080 | 165 |

### IPv6
| IP | Suggested Ports | Latency (ms) |
|:---:|:---------------:|:------------:|
| [2606:4700:135:12d0:c918:7c40:e07f:4c91] | 80, 443, 8080 | 3 |
| [2606:4700:9a9c:5c52:1ae9:f50e:3019:fbb1] | 80, 443, 8080 | 3 |
| [2606:4700:135:e041:1860:4626:d453:5be0] | 80, 443, 8080 | 3 |
| [2606:4700:135:12d0:c918:7c40:e07f:4c91] | 80, 443, 8080 | 3 |
| [2606:4700:9a9c:5c52:1ae9:f50e:3019:fbb1] | 80, 443, 8080 | 3 |
| [2606:4700:135:e041:1860:4626:d453:5be0] | 80, 443, 8080 | 3 |
| [2606:4700:135:12d0:c918:7c40:e07f:4c91] | 80, 443, 8080 | 3 |
| [2606:4700:9a9c:5c52:1ae9:f50e:3019:fbb1] | 80, 443, 8080 | 3 |
| [2606:4700:135:e041:1860:4626:d453:5be0] | 80, 443, 8080 | 3 |
| [2606:4700:83b4:3a7e:1f71:5d38:2cf8:d1dd] | 80, 443, 8080 | 157 |
| [2606:4700:83b4:3a7e:1f71:5d38:2cf8:d1dd] | 80, 443, 8080 | 157 |
| [2606:4700:83b4:3a7e:1f71:5d38:2cf8:d1dd] | 80, 443, 8080 | 157 |
| [2606:4700:83b4:c75:e40a:8534:ac3d:b8af] | 80, 443, 8080 | 169 |
| [2606:4700:83b4:c75:e40a:8534:ac3d:b8af] | 80, 443, 8080 | 169 |
| [2606:4700:83b4:c75:e40a:8534:ac3d:b8af] | 80, 443, 8080 | 169 |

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
