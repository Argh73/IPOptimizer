# IPOptimizer

[![GitHub Actions](https://github.com/Argh94/IPOptimizer/workflows/IPOptimizer/badge.svg)](https://github.com/Argh94/IPOptimizer/actions)
[![PHP Version](https://img.shields.io/badge/PHP-8.0-blue)](https://www.php.net)
[![Update Frequency](https://img.shields.io/badge/Updates-Every%205%20Hours-green)](https://github.com/Argh94/IPOptimizer)
[![License](https://img.shields.io/badge/License-MIT-yellow)](https://opensource.org/licenses/MIT)
[![Issues](https://img.shields.io/github/issues/Argh94/IPOptimizer)](https://github.com/Argh94/IPOptimizer/issues)

## 🚀 Network Optimization with Top IPs

**IPOptimizer** fetches a list of optimized IPs (IPv4 and IPv6) with the lowest latency from [Hostmonit](https://hostmonit.com/) every 5 hours. These IPs are ideal for configuring proxies, VPNs, or improving network performance.

**Last Updated:** 2026-12-21 19:27:06 +0330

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
| 198.41.209.140 | 80, 443, 8080 | 56 |
| 198.41.209.140 | 80, 443, 8080 | 56 |
| 198.41.208.150 | 80, 443, 8080 | 137 |
| 198.41.208.150 | 80, 443, 8080 | 137 |
| 104.16.111.194 | 80, 443, 8080 | 141 |
| 104.17.133.1 | 80, 443, 8080 | 141 |
| 104.18.19.116 | 80, 443, 8080 | 143 |
| 104.16.254.23 | 80, 443, 8080 | 143 |
| 104.19.40.175 | 80, 443, 8080 | 144 |
| 162.159.160.91 | 80, 443, 8080 | 155 |
| 162.159.160.91 | 80, 443, 8080 | 155 |
| 162.159.128.44 | 80, 443, 8080 | 164 |
| 162.159.138.146 | 80, 443, 8080 | 164 |
| 162.159.128.44 | 80, 443, 8080 | 164 |
| 162.159.138.146 | 80, 443, 8080 | 164 |

### IPv6
| IP | Suggested Ports | Latency (ms) |
|:---:|:---------------:|:------------:|
| [2606:4700:3055:366e:8578:5dbb:cd4d:5450] | 80, 443, 8080 | 3 |
| [2606:4700:8dee:6988:fb8b:2671:d52c:94b9] | 80, 443, 8080 | 3 |
| [2606:4700:964c:caf0:a82:d501:c3e1:255e] | 80, 443, 8080 | 3 |
| [2606:4700:8d72:bcc4:c4c4:92c3:d925:d1b3] | 80, 443, 8080 | 3 |
| [2606:4700:3055:366e:8578:5dbb:cd4d:5450] | 80, 443, 8080 | 3 |
| [2606:4700:8dee:6988:fb8b:2671:d52c:94b9] | 80, 443, 8080 | 3 |
| [2606:4700:964c:caf0:a82:d501:c3e1:255e] | 80, 443, 8080 | 3 |
| [2606:4700:8d72:bcc4:c4c4:92c3:d925:d1b3] | 80, 443, 8080 | 3 |
| [2606:4700:3055:366e:8578:5dbb:cd4d:5450] | 80, 443, 8080 | 3 |
| [2606:4700:8dee:6988:fb8b:2671:d52c:94b9] | 80, 443, 8080 | 3 |
| [2606:4700:964c:caf0:a82:d501:c3e1:255e] | 80, 443, 8080 | 3 |
| [2606:4700:8d72:bcc4:c4c4:92c3:d925:d1b3] | 80, 443, 8080 | 3 |
| [2606:4700:3055:b57e:ed8f:2687:eb27:10cf] | 80, 443, 8080 | 16 |
| [2606:4700:3055:b57e:ed8f:2687:eb27:10cf] | 80, 443, 8080 | 16 |
| [2606:4700:3055:b57e:ed8f:2687:eb27:10cf] | 80, 443, 8080 | 16 |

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
