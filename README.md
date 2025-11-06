## Overview

"Interceptor" is a Python tool that performs an active Man-in-the-Middle (MITM) attack using ARP spoofing. Unlike a passive packet sniffer, this tool actively manipulates a local network's traffic by poisoning the ARP cache of a target victim and the network gateway.

This forces all traffic between the victim and the gateway to flow *through* the attacker's machine, allowing tools like `packet_sniffer` (Task 5) or Wireshark to capture sensitive data.

This tool is built for educational purposes (e.g., CTFs, Hackathons) to demonstrate and understand Layer 2 network attacks and defenses.

**This tool must be run with Administrator or root privileges.**

## Core Features

-   **MAC Address Discovery:** Uses `scapy` to send broadcast ARP requests to find the real MAC addresses of the victim and gateway.
-   **ARP Cache Poisoning:** Sends forged ARP "is-at" (reply) packets to both the victim and the gateway, redirecting their traffic to the attacker's machine.
-   **IP Forwarding:** Includes a function to (on Linux/macOS) enable IP forwarding, allowing the victim's traffic to pass through the attacker's machine to the internet. This makes the attack "invisible" to the victim.
-   **Clean Exit:** On `Ctrl+C` (KeyboardInterrupt), the script automatically sends "clean" ARP packets to restore the victims' ARP tables, preventing permanent network disruption.

## How It Works

1.  **ARP (Address Resolution Protocol):** On a local network, devices find each other using MAC addresses (Layer 2), not just IP addresses (Layer 3). The ARP protocol is the "phone book" that maps an IP to a MAC (e.g., `192.168.1.1` *is at* `AA:BB:CC:DD:EE:FF`).
2.  **The Attack:** This script abuses the "trusting" nature of ARP. ARP has no authentication.
3.  **Poisoning:** The script sends two lies:
    * To the Victim: "Hey, I am the Gateway (`192.168.1.1`) and my MAC address is `[ATTACKER_MAC]`."
    * To the Gateway: "Hey, I am the Victim (`192.168.1.101`) and my MAC address is `[ATTACKER_MAC]`."
4.  **Interception:** Both devices update their ARP "phone book" (cache) with this false information. All traffic between them is now sent to the attacker's machine.
5.  **Forwarding:** The attacker's machine, with `IP Forwarding` enabled, acts as a router, forwarding the packets to their real destination. The victim experiences no internet loss, while the attacker captures all data.

## Requirements

-   Python 3.x
-   `scapy` library (`pip install scapy`)
-   **Administrator (Windows) or root (Linux/macOS) privileges.**

## How to Use

1.  Clone the repository and install `scapy`.
2.  Find your **Gateway IP** (router's IP, e.g., `192.168.1.1`).
3.  Find your **Victim IP** (another device on your network, e.g., `192.168.1.101`). **Warning: Only use this on networks you own.**
4.  Open `mitm_arp_spoofer.py` and change the `VICTIM_IP` and `GATEWAY_IP` variables at the bottom of the script.
5.  Run the script with **sudo/Admin** rights:
    ```bash
    # On Linux/macOS
    sudo python3 mitm_arp_spoofer.py
    
    # On Windows (in an Admin terminal)
    python mitm_arp_spoofer.py
    ```
6.  While the script is running, open your `packet_sniffer.py` (Task 5) or Wireshark on the attacker machine. You will now see all traffic from the victim machine.
7.  Press `Ctrl+C` to stop the attack and clean up the network.

## Defenses (How to Stop This)

-   **Static ARP Entries:** Manually setting a *permanent* ARP entry for the gateway. This is high-maintenance and not scalable.
-   **Port Security:** A feature on managed network switches that can limit a switch port to a single MAC address.
-   **Dynamic ARP Inspection (DAI):** The most effective defense. A feature on enterprise-grade switches that "trusts" the switch port connected to the router and *drops* any "invalid" or "spoofed" ARP packets coming from other ports.