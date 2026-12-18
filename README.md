# IPOptimizer

[![GitHub Actions](https://github.com/Argh94/IPOptimizer/workflows/IPOptimizer/badge.svg)](https://github.com/Argh94/IPOptimizer/actions)
[![PHP Version](https://img.shields.io/badge/PHP-8.0-blue)](https://www.php.net)
[![Update Frequency](https://img.shields.io/badge/Updates-Every%205%20Hours-green)](https://github.com/Argh94/IPOptimizer)
[![License](https://img.shields.io/badge/License-MIT-yellow)](https://opensource.org/licenses/MIT)
[![Issues](https://img.shields.io/github/issues/Argh94/IPOptimizer)](https://github.com/Argh94/IPOptimizer/issues)

## 🚀 Network Optimization with Top IPs

**IPOptimizer** fetches a list of optimized IPs (IPv4 and IPv6) with the lowest latency from [Hostmonit](https://hostmonit.com/) every 5 hours. These IPs are ideal for configuring proxies, VPNs, or improving network performance.

**Last Updated:** 2026-12-19 03:18:14 +0330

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
| 198.41.208.131 | 80, 443, 8080 | 47 |
| 198.41.208.131 | 80, 443, 8080 | 47 |
| 198.41.209.19 | 80, 443, 8080 | 49 |
| 198.41.209.19 | 80, 443, 8080 | 49 |
| 198.41.209.222 | 80, 443, 8080 | 52 |
| 198.41.209.222 | 80, 443, 8080 | 52 |
| 198.41.209.144 | 80, 443, 8080 | 55 |
| 198.41.209.144 | 80, 443, 8080 | 55 |
| 104.19.247.218 | 80, 443, 8080 | 132 |
| 104.17.105.71 | 80, 443, 8080 | 132 |
| 141.101.114.220 | 80, 443, 8080 | 138 |
| 104.18.233.165 | 80, 443, 8080 | 139 |
| 104.17.53.146 | 80, 443, 8080 | 139 |
| 162.159.152.141 | 80, 443, 8080 | 160 |
| 162.159.152.141 | 80, 443, 8080 | 160 |

### IPv6
| IP | Suggested Ports | Latency (ms) |
|:---:|:---------------:|:------------:|
| [2606:4700:964f:de84:4a64:5306:256d:dbdf] | 80, 443, 8080 | 3 |
| [2606:4700:964f:4e2a:bbee:bc8c:340c:efd9] | 80, 443, 8080 | 3 |
| [2606:4700:99e8:9254:3ec8:8861:b39b:d30b] | 80, 443, 8080 | 3 |
| [2606:4700:964f:de84:4a64:5306:256d:dbdf] | 80, 443, 8080 | 3 |
| [2606:4700:964f:4e2a:bbee:bc8c:340c:efd9] | 80, 443, 8080 | 3 |
| [2606:4700:99e8:9254:3ec8:8861:b39b:d30b] | 80, 443, 8080 | 3 |
| [2606:4700:964f:de84:4a64:5306:256d:dbdf] | 80, 443, 8080 | 3 |
| [2606:4700:964f:4e2a:bbee:bc8c:340c:efd9] | 80, 443, 8080 | 3 |
| [2606:4700:99e8:9254:3ec8:8861:b39b:d30b] | 80, 443, 8080 | 3 |
| [2606:4700:134:beb1:f2c5:98b3:54d3:f458] | 80, 443, 8080 | 16 |
| [2606:4700:134:beb1:f2c5:98b3:54d3:f458] | 80, 443, 8080 | 16 |
| [2606:4700:134:beb1:f2c5:98b3:54d3:f458] | 80, 443, 8080 | 16 |
| [2606:4700:83b3:2f8a:7ef1:de94:3e77:c76b] | 80, 443, 8080 | 151 |
| [2606:4700:83b3:2f8a:7ef1:de94:3e77:c76b] | 80, 443, 8080 | 151 |
| [2606:4700:83b3:2f8a:7ef1:de94:3e77:c76b] | 80, 443, 8080 | 151 |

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
