# IPOptimizer

[![GitHub Actions](https://github.com/Argh94/IPOptimizer/workflows/IPOptimizer/badge.svg)](https://github.com/Argh94/IPOptimizer/actions)
[![PHP Version](https://img.shields.io/badge/PHP-8.0-blue)](https://www.php.net)
[![Update Frequency](https://img.shields.io/badge/Updates-Every%205%20Hours-green)](https://github.com/Argh94/IPOptimizer)
[![License](https://img.shields.io/badge/License-MIT-yellow)](https://opensource.org/licenses/MIT)
[![Issues](https://img.shields.io/github/issues/Argh94/IPOptimizer)](https://github.com/Argh94/IPOptimizer/issues)

## 🚀 Network Optimization with Top IPs

**IPOptimizer** fetches a list of optimized IPs (IPv4 and IPv6) with the lowest latency from [Hostmonit](https://hostmonit.com/) every 5 hours. These IPs are ideal for configuring proxies, VPNs, or improving network performance.

**Last Updated:** 2026-12-19 16:08:50 +0330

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
| 198.41.208.114 | 80, 443, 8080 | 58 |
| 198.41.208.114 | 80, 443, 8080 | 58 |
| 198.41.208.75 | 80, 443, 8080 | 69 |
| 198.41.208.75 | 80, 443, 8080 | 69 |
| 198.41.208.19 | 80, 443, 8080 | 108 |
| 198.41.208.19 | 80, 443, 8080 | 108 |
| 198.41.208.105 | 80, 443, 8080 | 115 |
| 198.41.208.105 | 80, 443, 8080 | 115 |
| 104.18.145.183 | 80, 443, 8080 | 143 |
| 104.17.53.132 | 80, 443, 8080 | 143 |
| 104.19.77.34 | 80, 443, 8080 | 144 |
| 162.159.160.173 | 80, 443, 8080 | 145 |
| 104.17.70.224 | 80, 443, 8080 | 145 |
| 162.159.160.173 | 80, 443, 8080 | 145 |
| 104.16.232.118 | 80, 443, 8080 | 148 |

### IPv6
| IP | Suggested Ports | Latency (ms) |
|:---:|:---------------:|:------------:|
| [2606:4700:8de1:8c70:100f:c8ab:7ccc:13f2] | 80, 443, 8080 | 3 |
| [2606:4700:3002:3741:b540:c981:e219:8126] | 80, 443, 8080 | 3 |
| [2606:4700:8de1:329f:a694:900e:bc25:6bc1] | 80, 443, 8080 | 3 |
| [2606:4700:99e9:f0b4:b6b0:14ae:922a:f9f9] | 80, 443, 8080 | 3 |
| [2606:4700:8de1:8c70:100f:c8ab:7ccc:13f2] | 80, 443, 8080 | 3 |
| [2606:4700:3002:3741:b540:c981:e219:8126] | 80, 443, 8080 | 3 |
| [2606:4700:8de1:329f:a694:900e:bc25:6bc1] | 80, 443, 8080 | 3 |
| [2606:4700:99e9:f0b4:b6b0:14ae:922a:f9f9] | 80, 443, 8080 | 3 |
| [2606:4700:8de1:8c70:100f:c8ab:7ccc:13f2] | 80, 443, 8080 | 3 |
| [2606:4700:3002:3741:b540:c981:e219:8126] | 80, 443, 8080 | 3 |
| [2606:4700:8de1:329f:a694:900e:bc25:6bc1] | 80, 443, 8080 | 3 |
| [2606:4700:99e9:f0b4:b6b0:14ae:922a:f9f9] | 80, 443, 8080 | 3 |
| [2606:4700:3002:4f8:5bf1:d106:d0d4:c193] | 80, 443, 8080 | 15 |
| [2606:4700:3002:4f8:5bf1:d106:d0d4:c193] | 80, 443, 8080 | 15 |
| [2606:4700:3002:4f8:5bf1:d106:d0d4:c193] | 80, 443, 8080 | 15 |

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
