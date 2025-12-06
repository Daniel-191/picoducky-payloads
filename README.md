# Pico Ducky Payloads

A comprehensive collection of DuckyScript 1.0 payloads for the Raspberry Pi Pico configured as a USB Rubber Ducky device.

---

## Table of Contents

- [Legal Disclaimer](#legal-disclaimer)
- [Payload Categories](#payload-categories)
- [Quick Start Guide](#quick-start-guide)
- [Additional Resources](#additional-resources)

---

## Legal Disclaimer

**WARNING: These payloads are strictly for educational and authorized security testing purposes.**

- Only use on systems you own or have explicit written permission to test
- Unauthorized access to computer systems is illegal under federal and state laws
- Users are solely responsible for any actions taken with these payloads
- Some payloads can cause system damage, data loss, or service disruption
- Always obtain proper authorization and document your testing scope

**By using these payloads, you agree to use them responsibly and legally.**

---

## Payload Categories

### Testing and Development

| Payload | Description | Risk Level |
|---------|-------------|------------|
| `test-payload.txt` | Simple notepad test to verify Pico Ducky functionality | Safe |
| `open-hidden-powershell.txt` | Template for opening hidden PowerShell sessions | Low |

### Information Gathering

| Payload | Description | Risk Level |
|---------|-------------|------------|
| `windows-info-gather.txt` | Collects system information, network config, and running processes | Low |
| `wifi-password-grab.txt` | Extracts saved WiFi network passwords from Windows | Medium |

### Data Exfiltration

| Payload | Description | Risk Level |
|---------|-------------|------------|
| `discord-webhook-message.txt` | Sends basic system info to Discord webhook | Medium |
| `discord-webhook-exfiltrate.txt` | Advanced exfiltration of system data and WiFi networks | High |
| `discord-webhook-screenshot.txt` | Captures screenshot and uploads to Discord | High |

**Note:** Discord webhook payloads require you to replace `YOUR_DISCORD_WEBHOOK_URL_HERE` with your actual webhook URL.

### Remote Access & Offensive Security

| Payload | Description | Risk Level |
|---------|-------------|------------|
| `reverse-shell-powershell.txt` | PowerShell reverse shell - connects back to attacker | HIGH |
| `reverse-shell-powershell-stealth.txt` | Hidden PowerShell reverse shell | HIGH |
| `reverse-shell-netcat.txt` | Netcat reverse shell - downloads nc.exe and connects back | HIGH |

**IMPORTANT:** Reverse shells require attacker machine running listener (e.g., `nc -lvnp 4444`). Replace `ATTACKER_IP` and `ATTACKER_PORT` placeholders before use.

### Social Engineering

| Payload | Description | Risk Level |
|---------|-------------|------------|
| `fake-login-prompt.txt` | Fake Windows credential prompt to capture passwords | HIGH |

**Note:** Social engineering payloads are for authorized security awareness training only.

### Denial of Service (DESTRUCTIVE)

| Payload | Description | Risk Level |
|---------|-------------|------------|
| `forkbomb.txt` | Classic batch fork bomb - fastest method | CRITICAL |
| `forkbomb-batch.txt` | Persistent batch file fork bomb | CRITICAL |
| `forkbomb-calculator.txt` | Spawns infinite calculator windows | CRITICAL |
| `forkbomb-calculator-stealth.txt` | Calculator fork bomb from hidden window | CRITICAL |

**CRITICAL WARNING:** Fork bombs will crash the target system, cause data loss, and require hard reboot. Only use in isolated test environments.

### Pranks (Non-Destructive)

| Payload | Description | Risk Level |
|---------|-------------|------------|
| `prank-flip-screen.txt` | Flips screen upside down (Ctrl+Alt+Up to restore) | Safe |
| `prank-volume-max.txt` | Maximizes volume and opens YouTube video | Safe |
| `troll.txt` | Persistent background troll that survives after disconnect | Medium |

---

## Additional Resources

- [Hak5 USB Rubber Ducky Documentation](https://docs.hak5.org/hak5-usb-rubber-ducky/)
- [DuckyScript Documentation](https://github.com/hak5darren/USB-Rubber-Ducky/wiki/Duckyscript)
- [Pico Ducky Firmware](https://github.com/dbisu/pico-ducky)