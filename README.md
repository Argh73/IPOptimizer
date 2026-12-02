# IPOptimizer

[![GitHub Actions](https://github.com/Argh94/IPOptimizer/workflows/IPOptimizer/badge.svg)](https://github.com/Argh94/IPOptimizer/actions)
[![PHP Version](https://img.shields.io/badge/PHP-8.0-blue)](https://www.php.net)
[![Update Frequency](https://img.shields.io/badge/Updates-Every%205%20Hours-green)](https://github.com/Argh94/IPOptimizer)
[![License](https://img.shields.io/badge/License-MIT-yellow)](https://opensource.org/licenses/MIT)
[![Issues](https://img.shields.io/github/issues/Argh94/IPOptimizer)](https://github.com/Argh94/IPOptimizer/issues)

## 🚀 Network Optimization with Top IPs

**IPOptimizer** fetches a list of optimized IPs (IPv4 and IPv6) with the lowest latency from [Hostmonit](https://hostmonit.com/) every 5 hours. These IPs are ideal for configuring proxies, VPNs, or improving network performance.

**Last Updated:** 2026-12-02 19:48:19 +0330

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
| 104.16.19.45 | 80, 443, 8080 | 141 |
| 104.18.3.166 | 80, 443, 8080 | 142 |
| 104.19.22.111 | 80, 443, 8080 | 142 |
| 104.19.68.182 | 80, 443, 8080 | 142 |
| 104.16.1.111 | 80, 443, 8080 | 144 |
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
| [2606:4700:4405:45d5:928a:8a3b:b129:481] | 80, 443, 8080 | 3 |
| [2606:4700:4405:45d5:928a:8a3b:b129:481] | 80, 443, 8080 | 3 |
| [2606:4700:4405:45d5:928a:8a3b:b129:481] | 80, 443, 8080 | 3 |
| [2606:4700:3108:35bf:39ed:602f:295e:a8b4] | 80, 443, 8080 | 13 |
| [2606:4700:5c:e5c5:91e7:8763:c7df:444e] | 80, 443, 8080 | 13 |
| [2606:4700:4405:bbe9:4f:f8e:3b34:19d5] | 80, 443, 8080 | 13 |
| [2606:4700:135:5491:fe1d:62ba:c273:4cfc] | 80, 443, 8080 | 13 |
| [2606:4700:3108:35bf:39ed:602f:295e:a8b4] | 80, 443, 8080 | 13 |
| [2606:4700:5c:e5c5:91e7:8763:c7df:444e] | 80, 443, 8080 | 13 |
| [2606:4700:4405:bbe9:4f:f8e:3b34:19d5] | 80, 443, 8080 | 13 |
| [2606:4700:135:5491:fe1d:62ba:c273:4cfc] | 80, 443, 8080 | 13 |
| [2606:4700:3108:35bf:39ed:602f:295e:a8b4] | 80, 443, 8080 | 13 |
| [2606:4700:5c:e5c5:91e7:8763:c7df:444e] | 80, 443, 8080 | 13 |
| [2606:4700:4405:bbe9:4f:f8e:3b34:19d5] | 80, 443, 8080 | 13 |
| [2606:4700:135:5491:fe1d:62ba:c273:4cfc] | 80, 443, 8080 | 13 |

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
