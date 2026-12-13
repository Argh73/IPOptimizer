# IPOptimizer

[![GitHub Actions](https://github.com/Argh94/IPOptimizer/workflows/IPOptimizer/badge.svg)](https://github.com/Argh94/IPOptimizer/actions)
[![PHP Version](https://img.shields.io/badge/PHP-8.0-blue)](https://www.php.net)
[![Update Frequency](https://img.shields.io/badge/Updates-Every%205%20Hours-green)](https://github.com/Argh94/IPOptimizer)
[![License](https://img.shields.io/badge/License-MIT-yellow)](https://opensource.org/licenses/MIT)
[![Issues](https://img.shields.io/github/issues/Argh94/IPOptimizer)](https://github.com/Argh94/IPOptimizer/issues)

## 🚀 Network Optimization with Top IPs

**IPOptimizer** fetches a list of optimized IPs (IPv4 and IPv6) with the lowest latency from [Hostmonit](https://hostmonit.com/) every 5 hours. These IPs are ideal for configuring proxies, VPNs, or improving network performance.

**Last Updated:** 2026-12-14 01:34:33 +0330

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
| 104.17.19.206 | 80, 443, 8080 | 131 |
| 104.19.249.246 | 80, 443, 8080 | 132 |
| 104.18.138.186 | 80, 443, 8080 | 138 |
| 104.16.117.147 | 80, 443, 8080 | 139 |
| 104.19.22.236 | 80, 443, 8080 | 139 |
| 162.159.160.163 | 80, 443, 8080 | 149 |
| 162.159.160.163 | 80, 443, 8080 | 149 |
| 162.159.160.235 | 80, 443, 8080 | 154 |
| 162.159.160.235 | 80, 443, 8080 | 154 |
| 162.159.160.18 | 80, 443, 8080 | 157 |
| 162.159.160.18 | 80, 443, 8080 | 157 |
| 162.159.136.175 | 80, 443, 8080 | 162 |
| 162.159.136.175 | 80, 443, 8080 | 162 |
| 162.159.138.20 | 80, 443, 8080 | 163 |
| 162.159.138.20 | 80, 443, 8080 | 163 |

### IPv6
| IP | Suggested Ports | Latency (ms) |
|:---:|:---------------:|:------------:|
| [2606:4700:99ed:f211:fbcf:bfca:65c5:91e2] | 80, 443, 8080 | 3 |
| [2606:4700:8d7e:7f4e:bde2:e57d:6e6c:3fa5] | 80, 443, 8080 | 3 |
| [2606:4700:8d7e:1aa4:17e0:22d4:1c0:8150] | 80, 443, 8080 | 3 |
| [2606:4700:3019:d421:d07b:e7c3:3575:d72a] | 80, 443, 8080 | 3 |
| [2606:4700:3019:6fb2:369d:26eb:4afd:2b3c] | 80, 443, 8080 | 3 |
| [2606:4700:99ed:f211:fbcf:bfca:65c5:91e2] | 80, 443, 8080 | 3 |
| [2606:4700:8d7e:7f4e:bde2:e57d:6e6c:3fa5] | 80, 443, 8080 | 3 |
| [2606:4700:8d7e:1aa4:17e0:22d4:1c0:8150] | 80, 443, 8080 | 3 |
| [2606:4700:3019:d421:d07b:e7c3:3575:d72a] | 80, 443, 8080 | 3 |
| [2606:4700:3019:6fb2:369d:26eb:4afd:2b3c] | 80, 443, 8080 | 3 |
| [2606:4700:99ed:f211:fbcf:bfca:65c5:91e2] | 80, 443, 8080 | 3 |
| [2606:4700:8d7e:7f4e:bde2:e57d:6e6c:3fa5] | 80, 443, 8080 | 3 |
| [2606:4700:8d7e:1aa4:17e0:22d4:1c0:8150] | 80, 443, 8080 | 3 |
| [2606:4700:3019:d421:d07b:e7c3:3575:d72a] | 80, 443, 8080 | 3 |
| [2606:4700:3019:6fb2:369d:26eb:4afd:2b3c] | 80, 443, 8080 | 3 |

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
