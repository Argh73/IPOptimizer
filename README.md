# IPOptimizer

[![GitHub Actions](https://github.com/Argh94/IPOptimizer/workflows/IPOptimizer/badge.svg)](https://github.com/Argh94/IPOptimizer/actions)
[![PHP Version](https://img.shields.io/badge/PHP-8.0-blue)](https://www.php.net)
[![Update Frequency](https://img.shields.io/badge/Updates-Every%205%20Hours-green)](https://github.com/Argh94/IPOptimizer)
[![License](https://img.shields.io/badge/License-MIT-yellow)](https://opensource.org/licenses/MIT)
[![Issues](https://img.shields.io/github/issues/Argh94/IPOptimizer)](https://github.com/Argh94/IPOptimizer/issues)

## 🚀 Network Optimization with Top IPs

**IPOptimizer** fetches a list of optimized IPs (IPv4 and IPv6) with the lowest latency from [Hostmonit](https://hostmonit.com/) every 5 hours. These IPs are ideal for configuring proxies, VPNs, or improving network performance.

**Last Updated:** 2026-12-15 05:56:54 +0330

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
| 198.41.209.105 | 80, 443, 8080 | 50 |
| 198.41.209.105 | 80, 443, 8080 | 50 |
| 198.41.208.3 | 80, 443, 8080 | 52 |
| 198.41.208.234 | 80, 443, 8080 | 52 |
| 198.41.208.3 | 80, 443, 8080 | 52 |
| 198.41.208.234 | 80, 443, 8080 | 52 |
| 198.41.209.145 | 80, 443, 8080 | 54 |
| 198.41.209.145 | 80, 443, 8080 | 54 |
| 198.41.208.251 | 80, 443, 8080 | 56 |
| 198.41.208.251 | 80, 443, 8080 | 56 |
| 162.159.46.17 | 80, 443, 8080 | 76 |
| 104.17.126.233 | 80, 443, 8080 | 143 |
| 104.17.51.205 | 80, 443, 8080 | 148 |
| 104.16.105.38 | 80, 443, 8080 | 148 |
| 104.17.209.6 | 80, 443, 8080 | 149 |

### IPv6
| IP | Suggested Ports | Latency (ms) |
|:---:|:---------------:|:------------:|
| [2606:4700:9c66:24ee:3b3f:7ff4:4b2e:50b3] | 80, 443, 8080 | 3 |
| [2606:4700:9a9d:1509:37b2:836b:cba3:5fe4] | 80, 443, 8080 | 3 |
| [2606:4700:9c66:bfd4:99d2:c986:7c29:686e] | 80, 443, 8080 | 3 |
| [2606:4700:9c66:24ee:3b3f:7ff4:4b2e:50b3] | 80, 443, 8080 | 3 |
| [2606:4700:9a9d:1509:37b2:836b:cba3:5fe4] | 80, 443, 8080 | 3 |
| [2606:4700:9c66:bfd4:99d2:c986:7c29:686e] | 80, 443, 8080 | 3 |
| [2606:4700:9c66:24ee:3b3f:7ff4:4b2e:50b3] | 80, 443, 8080 | 3 |
| [2606:4700:9a9d:1509:37b2:836b:cba3:5fe4] | 80, 443, 8080 | 3 |
| [2606:4700:9c66:bfd4:99d2:c986:7c29:686e] | 80, 443, 8080 | 3 |
| [2606:4700:83b7:c3c9:c0a6:cc3e:f2c2:a36d] | 80, 443, 8080 | 156 |
| [2606:4700:83b7:c3c9:c0a6:cc3e:f2c2:a36d] | 80, 443, 8080 | 156 |
| [2606:4700:83b7:c3c9:c0a6:cc3e:f2c2:a36d] | 80, 443, 8080 | 156 |
| [2606:4700:83b7:9050:f559:f267:ca97:9df1] | 80, 443, 8080 | 160 |
| [2606:4700:83b7:9050:f559:f267:ca97:9df1] | 80, 443, 8080 | 160 |
| [2606:4700:83b7:9050:f559:f267:ca97:9df1] | 80, 443, 8080 | 160 |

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
