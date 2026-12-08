# Windows Network Troubleshooting Lab

## Objective

To practise basic Windows network diagnostics using Command Prompt and understand IP configuration, connectivity, DNS resolution, DHCP, and network route tracing.

## System Environment

- Operating System: Windows 10 64-bit
- Network Connection: Wi-Fi
- Wi-Fi Adapter: Ralink RT3290 802.11bgn Wi-Fi Adapter

## Tools Used

- Command Prompt (CMD)
- Windows IP Configuration
- Ping
- Nslookup
- Tracert

## Practical Exercises

### 1. Inspect IP Configuration

Command:

`ipconfig /all`

Observations:
- Checked IPv4 address and subnet mask.
- Verified default gateway and DNS server entries.
- Confirmed DHCP was enabled.
- Inspected DHCP lease information.

### 2. Test TCP/IP Loopback

Command:

`ping 127.0.0.1`

Result: Received replies successfully.

Purpose: Checked local TCP/IP functionality using the loopback address.

### 3. Test Network Connectivity

Commands:

`ping google.com`

`ping 8.8.8.8`

Result:
- Received replies from both destinations.
- The ping to 8.8.8.8 completed with 0% packet loss.

Purpose: Practised checking hostname and IP connectivity.

### 4. Test DNS Resolution

Command:

`nslookup google.com`

Result: Successfully resolved the hostname and returned IP address records.

### 5. Inspect and Clear DNS Cache

Commands:

`ipconfig /displaydns`

`ipconfig /flushdns`

Result: Inspected the DNS cache, cleared it, and successfully performed another DNS lookup using nslookup.

### 6. Trace Network Route

Command:

`tracert -d 8.8.8.8`

Result:
- Observed intermediate network hops and response times.
- One intermediate hop timed out.
- Subsequent hops responded and the destination was reached successfully.

### 7. Inspect DHCP Configuration and Renew Lease

Commands:

`ipconfig /all`

`ipconfig /renew`

Observations:
- Confirmed DHCP was enabled on the Wi-Fi adapter.
- Inspected DHCP server and lease information.
- Ran the DHCP renewal command.
- Verified the Wi-Fi configuration remained available and connectivity to 8.8.8.8 worked afterward.

Note: Unused network adapters displayed Media disconnected. The active Wi-Fi adapter was connected.

## Skills Practised

- Windows IP configuration
- DHCP fundamentals
- DNS troubleshooting
- TCP/IP connectivity testing
- Ping diagnostics
- Traceroute analysis
- Command Prompt troubleshooting

## Outcome

Successfully practised common Windows network diagnostic commands and verified DNS resolution, network connectivity, DHCP configuration, and route tracing.

## Note

This practical was performed on a personal Windows laptop as a hands-on learning exercise.

## Project Evidence

### Network Connectivity Test (Ping)

![Network Connectivity Ping](../Screenshots/network-connectivity-ping.png)

### DNS Resolution Test (NSLookup)

![DNS Resolution](../Screenshots/dns-resolution-nslookup.png)