# IPOptimizer

[![GitHub Actions](https://github.com/Argh94/IPOptimizer/workflows/IPOptimizer/badge.svg)](https://github.com/Argh94/IPOptimizer/actions)
[![PHP Version](https://img.shields.io/badge/PHP-8.0-blue)](https://www.php.net)
[![Update Frequency](https://img.shields.io/badge/Updates-Every%205%20Hours-green)](https://github.com/Argh94/IPOptimizer)
[![License](https://img.shields.io/badge/License-MIT-yellow)](https://opensource.org/licenses/MIT)
[![Issues](https://img.shields.io/github/issues/Argh94/IPOptimizer)](https://github.com/Argh94/IPOptimizer/issues)

## 🚀 Network Optimization with Top IPs

**IPOptimizer** fetches a list of optimized IPs (IPv4 and IPv6) with the lowest latency from [Hostmonit](https://hostmonit.com/) every 5 hours. These IPs are ideal for configuring proxies, VPNs, or improving network performance.

**Last Updated:** 2026-12-30 04:57:02 +0330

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
| 198.41.209.239 | 80, 443, 8080 | 49 |
| 198.41.208.194 | 80, 443, 8080 | 50 |
| 198.41.209.82 | 80, 443, 8080 | 51 |
| 198.41.208.222 | 80, 443, 8080 | 54 |
| 162.159.236.194 | 80, 443, 8080 | 54 |
| 141.101.113.10 | 80, 443, 8080 | 55 |
| 172.64.67.117 | 80, 443, 8080 | 57 |
| 172.64.83.52 | 80, 443, 8080 | 57 |
| 198.41.223.78 | 80, 443, 8080 | 67 |
| 104.17.180.115 | 80, 443, 8080 | 139 |
| 104.17.156.253 | 80, 443, 8080 | 141 |
| 172.67.251.117 | 80, 443, 8080 | 145 |
| 162.159.160.150 | 80, 443, 8080 | 147 |
| 104.24.196.98 | 80, 443, 8080 | 147 |
| 104.17.170.247 | 80, 443, 8080 | 148 |

### IPv6
| IP | Suggested Ports | Latency (ms) |
|:---:|:---------------:|:------------:|
| [2606:4700:9b0d:c844:63d:7eac:fbfe:61d3] | 80, 443, 8080 | 3 |
| [2606:4700:3006:dd74:d2bb:ddae:2846:fc67] | 80, 443, 8080 | 3 |
| [2606:4700:9b0d:c844:63d:7eac:fbfe:61d3] | 80, 443, 8080 | 3 |
| [2606:4700:3006:dd74:d2bb:ddae:2846:fc67] | 80, 443, 8080 | 3 |
| [2606:4700:9b0d:c844:63d:7eac:fbfe:61d3] | 80, 443, 8080 | 3 |
| [2606:4700:3006:dd74:d2bb:ddae:2846:fc67] | 80, 443, 8080 | 3 |
| [2606:4700:139:5216:e5c0:2f51:daf8:7629] | 80, 443, 8080 | 4 |
| [2606:4700:139:5216:e5c0:2f51:daf8:7629] | 80, 443, 8080 | 4 |
| [2606:4700:139:5216:e5c0:2f51:daf8:7629] | 80, 443, 8080 | 4 |
| [2606:4700:9a63:6ec2:6c9f:4ee3:8d6c:f5db] | 80, 443, 8080 | 5 |
| [2606:4700:9a63:6ec2:6c9f:4ee3:8d6c:f5db] | 80, 443, 8080 | 5 |
| [2606:4700:9a63:6ec2:6c9f:4ee3:8d6c:f5db] | 80, 443, 8080 | 5 |
| [2606:4700:101:63a0:f354:c9f5:7787:f12c] | 80, 443, 8080 | 13 |
| [2606:4700:101:63a0:f354:c9f5:7787:f12c] | 80, 443, 8080 | 13 |
| [2606:4700:101:63a0:f354:c9f5:7787:f12c] | 80, 443, 8080 | 13 |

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
