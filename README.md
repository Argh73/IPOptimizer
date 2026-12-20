# IPOptimizer

[![GitHub Actions](https://github.com/Argh94/IPOptimizer/workflows/IPOptimizer/badge.svg)](https://github.com/Argh94/IPOptimizer/actions)
[![PHP Version](https://img.shields.io/badge/PHP-8.0-blue)](https://www.php.net)
[![Update Frequency](https://img.shields.io/badge/Updates-Every%205%20Hours-green)](https://github.com/Argh94/IPOptimizer)
[![License](https://img.shields.io/badge/License-MIT-yellow)](https://opensource.org/licenses/MIT)
[![Issues](https://img.shields.io/github/issues/Argh94/IPOptimizer)](https://github.com/Argh94/IPOptimizer/issues)

## 🚀 Network Optimization with Top IPs

**IPOptimizer** fetches a list of optimized IPs (IPv4 and IPv6) with the lowest latency from [Hostmonit](https://hostmonit.com/) every 5 hours. These IPs are ideal for configuring proxies, VPNs, or improving network performance.

**Last Updated:** 2026-12-21 03:15:14 +0330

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
| 198.41.208.167 | 80, 443, 8080 | 48 |
| 198.41.208.167 | 80, 443, 8080 | 48 |
| 198.41.208.123 | 80, 443, 8080 | 50 |
| 198.41.208.123 | 80, 443, 8080 | 50 |
| 198.41.208.203 | 80, 443, 8080 | 51 |
| 198.41.208.203 | 80, 443, 8080 | 51 |
| 198.41.208.87 | 80, 443, 8080 | 52 |
| 198.41.208.147 | 80, 443, 8080 | 52 |
| 198.41.208.87 | 80, 443, 8080 | 52 |
| 198.41.208.147 | 80, 443, 8080 | 52 |
| 104.18.20.105 | 80, 443, 8080 | 130 |
| 104.16.88.173 | 80, 443, 8080 | 138 |
| 104.19.139.108 | 80, 443, 8080 | 139 |
| 104.16.207.194 | 80, 443, 8080 | 139 |
| 141.101.121.172 | 80, 443, 8080 | 139 |

### IPv6
| IP | Suggested Ports | Latency (ms) |
|:---:|:---------------:|:------------:|
| [2606:4700:25:b72:dc8b:5ccc:c82b:896c] | 80, 443, 8080 | 3 |
| [2606:4700:9b02:48c7:14f7:2b3e:f74d:a9cf] | 80, 443, 8080 | 3 |
| [2606:4700:9c67:87d5:1ece:a93c:32be:7298] | 80, 443, 8080 | 3 |
| [2606:4700:3002:431e:b2b4:d166:3f67:4031] | 80, 443, 8080 | 3 |
| [2606:4700:90dd:60c5:68d0:fd0c:b789:a457] | 80, 443, 8080 | 3 |
| [2606:4700:25:b72:dc8b:5ccc:c82b:896c] | 80, 443, 8080 | 3 |
| [2606:4700:9b02:48c7:14f7:2b3e:f74d:a9cf] | 80, 443, 8080 | 3 |
| [2606:4700:9c67:87d5:1ece:a93c:32be:7298] | 80, 443, 8080 | 3 |
| [2606:4700:3002:431e:b2b4:d166:3f67:4031] | 80, 443, 8080 | 3 |
| [2606:4700:90dd:60c5:68d0:fd0c:b789:a457] | 80, 443, 8080 | 3 |
| [2606:4700:25:b72:dc8b:5ccc:c82b:896c] | 80, 443, 8080 | 3 |
| [2606:4700:9b02:48c7:14f7:2b3e:f74d:a9cf] | 80, 443, 8080 | 3 |
| [2606:4700:9c67:87d5:1ece:a93c:32be:7298] | 80, 443, 8080 | 3 |
| [2606:4700:3002:431e:b2b4:d166:3f67:4031] | 80, 443, 8080 | 3 |
| [2606:4700:90dd:60c5:68d0:fd0c:b789:a457] | 80, 443, 8080 | 3 |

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
