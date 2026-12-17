# IPOptimizer

[![GitHub Actions](https://github.com/Argh94/IPOptimizer/workflows/IPOptimizer/badge.svg)](https://github.com/Argh94/IPOptimizer/actions)
[![PHP Version](https://img.shields.io/badge/PHP-8.0-blue)](https://www.php.net)
[![Update Frequency](https://img.shields.io/badge/Updates-Every%205%20Hours-green)](https://github.com/Argh94/IPOptimizer)
[![License](https://img.shields.io/badge/License-MIT-yellow)](https://opensource.org/licenses/MIT)
[![Issues](https://img.shields.io/github/issues/Argh94/IPOptimizer)](https://github.com/Argh94/IPOptimizer/issues)

## 🚀 Network Optimization with Top IPs

**IPOptimizer** fetches a list of optimized IPs (IPv4 and IPv6) with the lowest latency from [Hostmonit](https://hostmonit.com/) every 5 hours. These IPs are ideal for configuring proxies, VPNs, or improving network performance.

**Last Updated:** 2026-12-17 05:00:23 +0330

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
| 198.41.209.19 | 80, 443, 8080 | 50 |
| 198.41.208.193 | 80, 443, 8080 | 50 |
| 198.41.209.228 | 80, 443, 8080 | 50 |
| 198.41.209.19 | 80, 443, 8080 | 50 |
| 198.41.208.193 | 80, 443, 8080 | 50 |
| 198.41.209.228 | 80, 443, 8080 | 50 |
| 198.41.208.59 | 80, 443, 8080 | 52 |
| 198.41.208.59 | 80, 443, 8080 | 52 |
| 198.41.208.136 | 80, 443, 8080 | 53 |
| 198.41.208.136 | 80, 443, 8080 | 53 |
| 104.19.123.120 | 80, 443, 8080 | 142 |
| 104.19.212.90 | 80, 443, 8080 | 143 |
| 104.19.137.103 | 80, 443, 8080 | 146 |
| 104.17.249.51 | 80, 443, 8080 | 149 |
| 104.18.255.243 | 80, 443, 8080 | 149 |

### IPv6
| IP | Suggested Ports | Latency (ms) |
|:---:|:---------------:|:------------:|
| [2606:4700:3018:3205:c1ea:6cbe:a9ff:b087] | 80, 443, 8080 | 3 |
| [2606:4700:9aef:53fe:3801:df1a:f6d7:63c0] | 80, 443, 8080 | 3 |
| [2606:4700:3018:3205:c1ea:6cbe:a9ff:b087] | 80, 443, 8080 | 3 |
| [2606:4700:9aef:53fe:3801:df1a:f6d7:63c0] | 80, 443, 8080 | 3 |
| [2606:4700:3018:3205:c1ea:6cbe:a9ff:b087] | 80, 443, 8080 | 3 |
| [2606:4700:9aef:53fe:3801:df1a:f6d7:63c0] | 80, 443, 8080 | 3 |
| [2606:4700:3018:7988:8aee:c75e:4e7c:c8ee] | 80, 443, 8080 | 16 |
| [2606:4700:3018:7988:8aee:c75e:4e7c:c8ee] | 80, 443, 8080 | 16 |
| [2606:4700:3018:7988:8aee:c75e:4e7c:c8ee] | 80, 443, 8080 | 16 |
| [2606:4700:90c3:6609:f7c6:4ba0:4ac3:485b] | 80, 443, 8080 | 163 |
| [2606:4700:90c3:6609:f7c6:4ba0:4ac3:485b] | 80, 443, 8080 | 163 |
| [2606:4700:90c3:6609:f7c6:4ba0:4ac3:485b] | 80, 443, 8080 | 163 |
| [2606:4700:90c3:b05e:159a:1280:84a9:4440] | 80, 443, 8080 | 171 |
| [2606:4700:90c3:b05e:159a:1280:84a9:4440] | 80, 443, 8080 | 171 |
| [2606:4700:90c3:b05e:159a:1280:84a9:4440] | 80, 443, 8080 | 171 |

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
