# IPOptimizer

[![GitHub Actions](https://github.com/Argh94/IPOptimizer/workflows/IPOptimizer/badge.svg)](https://github.com/Argh94/IPOptimizer/actions)
[![PHP Version](https://img.shields.io/badge/PHP-8.0-blue)](https://www.php.net)
[![Update Frequency](https://img.shields.io/badge/Updates-Every%205%20Hours-green)](https://github.com/Argh94/IPOptimizer)
[![License](https://img.shields.io/badge/License-MIT-yellow)](https://opensource.org/licenses/MIT)
[![Issues](https://img.shields.io/github/issues/Argh94/IPOptimizer)](https://github.com/Argh94/IPOptimizer/issues)

## 🚀 Network Optimization with Top IPs

**IPOptimizer** fetches a list of optimized IPs (IPv4 and IPv6) with the lowest latency from [Hostmonit](https://hostmonit.com/) every 5 hours. These IPs are ideal for configuring proxies, VPNs, or improving network performance.

**Last Updated:** 2026-12-22 17:58:46 +0330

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
| 198.41.209.80 | 80, 443, 8080 | 76 |
| 198.41.209.80 | 80, 443, 8080 | 76 |
| 198.41.209.232 | 80, 443, 8080 | 133 |
| 198.41.209.232 | 80, 443, 8080 | 133 |
| 104.16.239.185 | 80, 443, 8080 | 142 |
| 104.17.12.170 | 80, 443, 8080 | 142 |
| 104.19.237.58 | 80, 443, 8080 | 143 |
| 172.64.78.95 | 80, 443, 8080 | 143 |
| 104.16.69.91 | 80, 443, 8080 | 144 |
| 198.41.208.3 | 80, 443, 8080 | 145 |
| 198.41.208.3 | 80, 443, 8080 | 145 |
| 162.159.160.51 | 80, 443, 8080 | 157 |
| 162.159.160.51 | 80, 443, 8080 | 157 |
| 162.159.128.185 | 80, 443, 8080 | 165 |
| 162.159.128.185 | 80, 443, 8080 | 165 |

### IPv6
| IP | Suggested Ports | Latency (ms) |
|:---:|:---------------:|:------------:|
| [2606:4700:9ad5:53c8:e520:2baa:cddd:2d33] | 80, 443, 8080 | 3 |
| [2606:4700:91b5:ed:c403:6349:2c9d:63cc] | 80, 443, 8080 | 3 |
| [2606:4700:3001:347:e494:5a9d:88c1:4dd8] | 80, 443, 8080 | 3 |
| [2606:4700:9ad5:25ac:665b:1ae5:8ffd:6c17] | 80, 443, 8080 | 3 |
| [2606:4700:3001:e84b:2a7a:8e47:e127:df5a] | 80, 443, 8080 | 3 |
| [2606:4700:9ad5:53c8:e520:2baa:cddd:2d33] | 80, 443, 8080 | 3 |
| [2606:4700:91b5:ed:c403:6349:2c9d:63cc] | 80, 443, 8080 | 3 |
| [2606:4700:3001:347:e494:5a9d:88c1:4dd8] | 80, 443, 8080 | 3 |
| [2606:4700:9ad5:25ac:665b:1ae5:8ffd:6c17] | 80, 443, 8080 | 3 |
| [2606:4700:3001:e84b:2a7a:8e47:e127:df5a] | 80, 443, 8080 | 3 |
| [2606:4700:9ad5:53c8:e520:2baa:cddd:2d33] | 80, 443, 8080 | 3 |
| [2606:4700:91b5:ed:c403:6349:2c9d:63cc] | 80, 443, 8080 | 3 |
| [2606:4700:3001:347:e494:5a9d:88c1:4dd8] | 80, 443, 8080 | 3 |
| [2606:4700:9ad5:25ac:665b:1ae5:8ffd:6c17] | 80, 443, 8080 | 3 |
| [2606:4700:3001:e84b:2a7a:8e47:e127:df5a] | 80, 443, 8080 | 3 |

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
