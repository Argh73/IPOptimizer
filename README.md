# IPOptimizer

[![GitHub Actions](https://github.com/Argh94/IPOptimizer/workflows/IPOptimizer/badge.svg)](https://github.com/Argh94/IPOptimizer/actions)
[![PHP Version](https://img.shields.io/badge/PHP-8.0-blue)](https://www.php.net)
[![Update Frequency](https://img.shields.io/badge/Updates-Every%205%20Hours-green)](https://github.com/Argh94/IPOptimizer)
[![License](https://img.shields.io/badge/License-MIT-yellow)](https://opensource.org/licenses/MIT)
[![Issues](https://img.shields.io/github/issues/Argh94/IPOptimizer)](https://github.com/Argh94/IPOptimizer/issues)

## 🚀 Network Optimization with Top IPs

**IPOptimizer** fetches a list of optimized IPs (IPv4 and IPv6) with the lowest latency from [Hostmonit](https://hostmonit.com/) every 5 hours. These IPs are ideal for configuring proxies, VPNs, or improving network performance.

**Last Updated:** 2027-01-01 18:45:15 +0330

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
| 198.41.209.164 | 80, 443, 8080 | 52 |
| 198.41.209.56 | 80, 443, 8080 | 53 |
| 198.41.208.9 | 80, 443, 8080 | 53 |
| 162.159.236.194 | 80, 443, 8080 | 54 |
| 141.101.113.10 | 80, 443, 8080 | 55 |
| 172.64.67.117 | 80, 443, 8080 | 57 |
| 172.64.83.52 | 80, 443, 8080 | 57 |
| 198.41.209.161 | 80, 443, 8080 | 61 |
| 104.21.224.12 | 80, 443, 8080 | 136 |
| 104.18.229.220 | 80, 443, 8080 | 141 |
| 104.19.115.179 | 80, 443, 8080 | 142 |
| 104.18.252.88 | 80, 443, 8080 | 143 |
| 172.67.251.117 | 80, 443, 8080 | 145 |
| 104.19.216.110 | 80, 443, 8080 | 149 |
| 162.159.128.150 | 80, 443, 8080 | 168 |

### IPv6
| IP | Suggested Ports | Latency (ms) |
|:---:|:---------------:|:------------:|
| [2606:4700:3055:daee:f30a:48ee:9d06:de3e] | 80, 443, 8080 | 12 |
| [2606:4700:3055:daee:f30a:48ee:9d06:de3e] | 80, 443, 8080 | 12 |
| [2606:4700:3055:daee:f30a:48ee:9d06:de3e] | 80, 443, 8080 | 12 |
| [2606:4700:3055:becb:5ccd:91d7:417d:50e1] | 80, 443, 8080 | 13 |
| [2606:4700:3055:becb:5ccd:91d7:417d:50e1] | 80, 443, 8080 | 13 |
| [2606:4700:3055:becb:5ccd:91d7:417d:50e1] | 80, 443, 8080 | 13 |
| [2606:4700:9aed:46f:6a5d:92c5:d04a:e36c] | 80, 443, 8080 | 14 |
| [2606:4700:9aed:d99d:a1a:8af5:a5d6:2ccc] | 80, 443, 8080 | 14 |
| [2606:4700:8394:f1fa:649f:736b:a5bd:f184] | 80, 443, 8080 | 14 |
| [2606:4700:9aed:46f:6a5d:92c5:d04a:e36c] | 80, 443, 8080 | 14 |
| [2606:4700:9aed:d99d:a1a:8af5:a5d6:2ccc] | 80, 443, 8080 | 14 |
| [2606:4700:8394:f1fa:649f:736b:a5bd:f184] | 80, 443, 8080 | 14 |
| [2606:4700:9aed:46f:6a5d:92c5:d04a:e36c] | 80, 443, 8080 | 14 |
| [2606:4700:9aed:d99d:a1a:8af5:a5d6:2ccc] | 80, 443, 8080 | 14 |
| [2606:4700:8394:f1fa:649f:736b:a5bd:f184] | 80, 443, 8080 | 14 |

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
