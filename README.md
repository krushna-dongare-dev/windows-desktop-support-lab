# Windows Desktop Support & Troubleshooting Lab

## Overview

This repository documents hands-on practice with Windows desktop support, device driver troubleshooting, and basic network diagnostics using a Windows 10 laptop.

The objective is to understand common desktop support tasks, practise Windows troubleshooting commands, investigate device issues, and verify results.

## Lab 1: Windows Device Driver Troubleshooting

**Folder:** `01-Device-Driver-Troubleshooting`

### Tasks Performed
- Inspected hardware components using Windows Device Manager.
- Identified unknown devices using Hardware IDs.
- Investigated missing Intel chipset, Intel Management Engine, Realtek Card Reader, and Ralink Bluetooth drivers.
- Installed available driver updates through Windows Update.
- Restarted the system and verified the driver status in Device Manager.

## Lab 2: Windows Network Troubleshooting

**Folder:** `02-Network-Troubleshooting`

### Tasks Performed
- Inspected IP configuration using `ipconfig /all`.
- Checked TCP/IP loopback using `ping 127.0.0.1`.
- Tested connectivity using `ping google.com` and `ping 8.8.8.8`.
- Verified DNS resolution using `nslookup google.com`.
- Inspected DNS cache using `ipconfig /displaydns`.
- Cleared the DNS cache using `ipconfig /flushdns`.
- Traced the network route using `tracert -d 8.8.8.8`.
- Inspected DHCP configuration and lease information.
- Practised DHCP lease renewal using `ipconfig /renew`.

### Verification Results
- DNS resolution succeeded after clearing the DNS cache.
- The traceroute successfully reached the destination.
- Ping to `8.8.8.8` completed with 0% packet loss.
- DHCP was enabled and IP configuration was displayed for the Wi-Fi adapter.

## Technologies & Tools

- Windows 10
- Device Manager
- Windows Update
- Command Prompt (CMD)
- PowerShell
- TCP/IP fundamentals
- DHCP and DNS fundamentals
- Git and GitHub

## Learning Objectives

- Develop a systematic approach to desktop troubleshooting.
- Understand hardware and driver identification.
- Practise basic Windows network diagnostics.
- Document troubleshooting steps and verification results.

## Disclaimer

These are personal hands-on learning labs performed on a Windows laptop. They are not professional work experience or enterprise support deployments.