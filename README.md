# IPOptimizer

[![GitHub Actions](https://github.com/Argh94/IPOptimizer/workflows/IPOptimizer/badge.svg)](https://github.com/Argh94/IPOptimizer/actions)
[![PHP Version](https://img.shields.io/badge/PHP-8.0-blue)](https://www.php.net)
[![Update Frequency](https://img.shields.io/badge/Updates-Every%205%20Hours-green)](https://github.com/Argh94/IPOptimizer)
[![License](https://img.shields.io/badge/License-MIT-yellow)](https://opensource.org/licenses/MIT)
[![Issues](https://img.shields.io/github/issues/Argh94/IPOptimizer)](https://github.com/Argh94/IPOptimizer/issues)

## 🚀 Network Optimization with Top IPs

**IPOptimizer** fetches a list of optimized IPs (IPv4 and IPv6) with the lowest latency from [Hostmonit](https://hostmonit.com/) every 5 hours. These IPs are ideal for configuring proxies, VPNs, or improving network performance.

**Last Updated:** 2026-12-25 17:41:18 +0330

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
| 198.41.209.133 | 80, 443, 8080 | 53 |
| 162.159.236.194 | 80, 443, 8080 | 54 |
| 141.101.113.10 | 80, 443, 8080 | 55 |
| 172.64.67.117 | 80, 443, 8080 | 57 |
| 172.64.83.52 | 80, 443, 8080 | 57 |
| 104.19.73.50 | 80, 443, 8080 | 142 |
| 104.18.17.245 | 80, 443, 8080 | 142 |
| 104.16.178.86 | 80, 443, 8080 | 142 |
| 104.19.90.158 | 80, 443, 8080 | 143 |
| 104.19.9.191 | 80, 443, 8080 | 143 |
| 172.67.251.117 | 80, 443, 8080 | 145 |
| 198.41.208.187 | 80, 443, 8080 | 148 |
| 162.159.160.136 | 80, 443, 8080 | 156 |
| 162.159.130.157 | 80, 443, 8080 | 174 |
| 162.159.128.243 | 80, 443, 8080 | 175 |

### IPv6
| IP | Suggested Ports | Latency (ms) |
|:---:|:---------------:|:------------:|
| [2606:4700:4400:7d63:528c:a370:2442:d1bb] | 80, 443, 8080 | 3 |
| [2606:4700:91bd:2389:3572:7e41:3968:946f] | 80, 443, 8080 | 3 |
| [2606:4700:91b2:3120:9e6a:4335:829f:235f] | 80, 443, 8080 | 3 |
| [2606:4700:3028:1ae0:7d3b:eca2:65c7:cc1a] | 80, 443, 8080 | 3 |
| [2606:4700:4400:7d63:528c:a370:2442:d1bb] | 80, 443, 8080 | 3 |
| [2606:4700:91bd:2389:3572:7e41:3968:946f] | 80, 443, 8080 | 3 |
| [2606:4700:91b2:3120:9e6a:4335:829f:235f] | 80, 443, 8080 | 3 |
| [2606:4700:3028:1ae0:7d3b:eca2:65c7:cc1a] | 80, 443, 8080 | 3 |
| [2606:4700:4400:7d63:528c:a370:2442:d1bb] | 80, 443, 8080 | 3 |
| [2606:4700:91bd:2389:3572:7e41:3968:946f] | 80, 443, 8080 | 3 |
| [2606:4700:91b2:3120:9e6a:4335:829f:235f] | 80, 443, 8080 | 3 |
| [2606:4700:3028:1ae0:7d3b:eca2:65c7:cc1a] | 80, 443, 8080 | 3 |
| [2606:4700:4400:e27c:4da8:37f2:c4:f361] | 80, 443, 8080 | 13 |
| [2606:4700:4400:e27c:4da8:37f2:c4:f361] | 80, 443, 8080 | 13 |
| [2606:4700:4400:e27c:4da8:37f2:c4:f361] | 80, 443, 8080 | 13 |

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
