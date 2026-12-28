---
title: "Building a Cloud Honeypot Lab"
description: "How I connected an AWS DShield honeypot to Security Onion at home using WireGuard, Zeek and Suricata."
image: /images/preview.png
---
[← Back to home](/)

# Building a Cloud Honeypot Lab

## Objective

I wanted to create a honeypot to observe the **most** traffic possible, while building my detection engineering and analysis skills with as much data as possible. I used an on-premises Security Onion instance on Proxmox for analysis, and an AWS EC2 instance running the honeypot, Zeek, and Suricata. A WireGuard tunnel forwards the logs between them.

### Why Zeek, Suricata, and Security Onion?

I decided to utilize both Zeek and Suricata for passive monitoring NIDS platforms and Security Onion as the analysis interface with its rich log ingestion (Elastic) and visualization features (Kibana). Zeek and Suricata each utilize different approaches for analysis of network traffic and alerting. Zeek excels as a **Protocol Analyzer** analyzing DNS, HTTP, SSL/TLS, SMB, and many more protocols. Zeek is really good at identifying **anomalies**, whereas Suricata excels more with **Deep Packet Inspection** and Signature-based detection.

### Why an AWS Cloud Instance?

My ISP puts me behind double NAT, so I can’t get a public IP at home. Hosting in the cloud solves that, gives the honeypot a static public address that attracts more scanning than a residential IP, and keeps hostile traffic segmented away from my home lab.

## Infrastructure Overview

- On-premises Home Lab
    - Proxmox Hypervisor - Dell Optiplex 9020 SFF
        - Hardware
            - 32GB of DDR3
            - Intel i5-4590 (4 Cores)
            - 1TB SSD
            - 1 Port onboard GbE NIC
            - HP Ethernet 1Gb 4-Port 331T Adapter 647594-B21
        - Virtual Machines
            - Security Onion 2.4 (4 CPUs, 24GB Memory, 200GB SSD)
            - OPNsense Router (1 CPU, 4GB Memory, 32GB SSD)
    - NETGEAR 8-Port Gigabit Ethernet Easy Smart Managed Network Switch (GS308E)
        - 1 Port configured as Mirror, forwarding traffic destined to ISP into Security Onion Monitoring Interface
- Cloud
    - AWS EC2 Virtual Machine t2.medium (2 vCPUs, 4GB Memory, 100 GiB gp3 volume)
        - Ubuntu Server running DShield ISC Honeypot with Zeek, Suricata, and Elastic Agent
    - AWS EC2 Virtual Machine t2.nano (1 vCPU, 0.5GB Memory)

![Lab network diagram](images/lab-diagram.png)

## Setup Process

### Part 1: On-Premises Lab (Proxmox, OPNsense, Security Onion)

1. Configure Proxmox Server bridges
    - `vmbr0` - Linux bridge with connection to ISP Router for OPNsense WAN connection
    - `vmbr1` - Linux bridge with no uplink connection for OPNsense LAN connection and communication between virtual machines
    - `onion1` - Linux bridge with uplink connection to mirror port on Netgear network switch
    - MTU set to 9000 for Jumbo Frames
    - Turned MAC Address learning off by adding: `post-up bridge link set dev enp2s0f3 learning off` in `/etc/network/interfaces` under `onion1` bridge so that traffic would be copied to the Security Onion Monitoring interface

    ![Mirror bridge configuration](images/mirror-bridge.png)

    ![Proxmox network bridges](images/proxmox-bridges.png)

2. Create OPNsense Router on Proxmox Server
    - 4GB Memory (Ballooning and KSM off)
    - 1 Core
    - 32GB SSD
    - vNIC1 on `vmbr0` (WAN)
    - vNIC2 on `vmbr1` (LAN)

    ![OPNsense VM hardware](images/opnsense-vm.png)

3. Create Security Onion Appliance on Proxmox Server
    - 24GB Memory (Ballooning and KSM off)
    - 4 Cores
    - 200GB SSD (Data)
    - 48GB SSD (swap file)
    - vNIC1 on `vmbr1` (OPNsense LAN)
    - vNIC2 on `onion1` (Mirror Port)

    ![Security Onion VM hardware](images/security-onion-vm.png)

### Part 2: Cloud Hosting (AWS)

1. Create DShield Honeypot AWS EC2 virtual machine
    - t2.medium
    - Ubuntu Server
    - Installed DShield ISC Honeypot
    - us-east-1
    - Created AWS Security Group to allow all inbound/outbound traffic
2. Create standby AWS EC2 virtual machine used for SSH remote access to DShield Honeypot
    - t2.nano

### Part 3: WireGuard Tunnel

Create WireGuard tunnel between OPNsense Router and DShield Honeypot

1. Create `wg0` interface on OPNsense Router
    - Port: 51820
    - Tunnel Address: `10.99.0.1/24`
    - Generate Public/Private Key pair

    ![WireGuard instance on OPNsense](images/wireguard-instance.png)

    - Enable WireGuard interface and configure Firewall rule to allow UDP 51820 inbound/outbound from 10.99.0.2
2. Install WireGuard on Ubuntu DShield Server and configure tunnel along with iptables rule to allow traffic.

    ```bash
    # https://www.wireguard.com/quickstart/
    # Install WireGuard
    sudo apt update && sudo apt install -y wireguard

    # Create public/private key pair
    mkdir wireguard
    cd wireguard
    wg genkey | tee privatekey | wg pubkey > publickey

    # Create pre-shared key
    sudo sh -c 'umask 077; wg genpsk > /etc/wireguard/psk'
    sudo cat /etc/wireguard/psk   # copy this into OPNsense's Shared Secret field

    # Copy OPNsense public key into file
    cat << EOF > /home/ubuntu/wireguard/opnsensepubkey
    opnsensepubkey-goes-here=
    EOF

    # Create wg0 config
    sudo tee /etc/wireguard/wg0.conf > /dev/null << EOF
    [Interface]
    Address = 10.99.0.2/24
    ListenPort = 51820
    PrivateKey = $(cat /home/ubuntu/wireguard/privatekey)
    MTU = 1380

    [Peer]
    PublicKey = $(cat /home/ubuntu/wireguard/opnsensepubkey)
    AllowedIPs = 10.99.0.1/32, 192.168.1.2/32
    PresharedKey = $(cat /etc/wireguard/psk)
    EOF

    sudo chmod 600 /etc/wireguard/wg0.conf
    sudo wg-quick up wg0
    sudo wg show

    sudo iptables -I INPUT 1 -p udp --dport 51820 -j ACCEPT
    ```

    ![WireGuard interface running on the honeypot](images/wireguard-up.png)

3. Configure tunnel peer on OPNsense Router

    ![WireGuard peer on OPNsense](images/wireguard-peer.png)

4. Configure firewall rule to allow traffic on OPNsense `wg0`

5. Verify the WireGuard tunnel connection

    ![Successful ping through the tunnel](images/tunnel-ping.png)

6. Now that the tunnel connection is verified, let’s make the iptables rules persistent and start `wg0` on boot for the DShield sensor.

    ```bash
    # Start new iptables rules
    sudo mkdir -p /etc/systemd/system/dshieldfw.service.d && printf '[Service]\nType=oneshot\nRemainAfterExit=yes\nExecStartPost=/usr/sbin/iptables-restore -n /etc/network/iptables.local\n' | sudo tee /etc/systemd/system/dshieldfw.service.d/local.conf

    # Create iptables rules to allow wg traffic
    sudo tee /etc/network/iptables.local > /dev/null << 'EOF'
    *filter
    -I LOCALINPUT 1 -p udp --dport 51820 -j ACCEPT
    -I LOCALINPUT 1 -i wg0 -j ACCEPT
    COMMIT
    EOF
    sudo chmod 600 /etc/network/iptables.local
    sudo systemctl enable --now wg-quick@wg0 # Enable wg to start on boot
    sudo reboot
    ```

7. Create firewall rule on OPNsense Router to allow `wg` traffic to pass into Security Onion Server from the DShield Sensor
    - Pass; any; source: 10.99.0.2 -> 192.168.1.2
    - Verify connectivity from DShield to Security Onion: `ping 192.168.1.2`

### Part 4: Network Sensors on the Honeypot

1. Install Suricata on DShield Sensor

    ```bash
    sudo apt-get install software-properties-common
    sudo add-apt-repository ppa:oisf/suricata-stable
    sudo apt update
    sudo apt install suricata jq
    sudo ip link show

    sudo vim /etc/suricata/suricata.yaml # Modify af-packet capture interface
    sudo suricata-update
    ```

2. Install Zeek on DShield Sensor

    ```bash
    echo 'deb https://download.opensuse.org/repositories/security:/zeek/xUbuntu_24.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list
    curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_24.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/security_zeek.gpg > /dev/null
    sudo apt update
    # Installs into /opt/zeek
    sudo apt install zeek

    # Update bashrc and path for zeek binaries
    echo "export PATH=$PATH:/opt/zeek/bin" >> ~/.bashrc 

    # Zeek configuration file - replace "interface" with interface name
    ip link show
    vi /opt/zeek/etc/node.cfg 
    ```

3. Configure logging for Zeek on DShield Sensor to be json for easier analysis in Security Onion

    ```bash
    echo '@load policy/tuning/json-logs' | sudo tee -a /opt/zeek/share/zeek/site/local.zeek 

    sudo /opt/zeek/bin/zeekctl deploy
    ```

### Part 5: Log Collection and Forwarding

1. Configure additional logging on DShield Sensor for web logs, ssh/telnet (cowrie), Firewall, and Honeypot Downloads/Uploads
    1. Web Logs
        - `/srv/log/webhoneypot_YYYY-mm-dd.json`
            - Retention: No fixed limit, but DShield's `status.sh` deletes files older than 30 days when it runs
            - Set `enable_local_logs` to `true` in `/srv/dshield/etc/dshield.ini` and restart honeypot
    2. SSH / telnet logs
        - `/srv/cowrie/var/log/cowrie/cowrie.json.YYYY-mm-dd`
            - Retention: 8 Days
    3. SSH / telnet tty files
        - `/srv/cowrie/var/lib/cowrie/tty/{hash-in-hex}`
            - Retention: No fixed limit, but `status.sh` deletes files older than 30 days when it runs
            - set `ttylog` to `true` in `/srv/cowrie/etc/cowrie.cfg`
    4. Firewall logs
        - `/var/log/dshield.log`
            - Retention: Resets each day at midnight
            - Additional log file can be created/added via `localcopy=<file path>` in `/etc/dshield.ini` `[DShield]` stanza
                - Since I have log forwarding configured, I will not be creating this additional log file
    5. Honeypot downloads/uploads (malware)
        - `/srv/cowrie/var/lib/cowrie/downloads/{file-hash-checksum-of-file}`
        - Retention: Infinite with the caveat of being rolled over during upgrades

2. Configure Security Onion Firewall and Install Elastic Agent on DShield Sensor
    1. Configure Salt Firewall on Security Onion to allow traffic from WireGuard IP address on DShield Sensor

        ![Security Onion agent firewall setting](images/agent-firewall.png)

    2. Install Elastic Agent on DShield Sensor.
        - Download installer, `scp` it over, and run it: `chmod +x linux*; ./linux*`
    3. Configure Elastic Agent in Security Onion for DShield Sensor to be "Detect Malware"

        ![Malware protection set to Detect](images/malware-detect.png)

3. Configure Log forwarding ingestion policies
    1. Web Logs:

        ![Web log integration](images/web-logs.png)

    2. SSH / Telnet Logs:

        ![SSH and Telnet log integration](images/ssh-logs.png)

    3. Firewall Logs:

        ![Firewall log integration](images/firewall-logs.png)

    4. Zeek Logs:

        ![Zeek log integration](images/zeek-logs.png)

        ![Zeek connection log integration](images/zeek-conn.png)

    5. Suricata Logs:

        ![Suricata log integration](images/suricata-logs.png)

## Issues and Resolutions

I ran into quite a few issues with the somewhat complex setup I am using.

1. Mirror port traffic was getting dropped on the physical interface prior to being ingested into Security Onion.
    - Fix: Configure `onion1` physical interface to turn off MAC address learning.
2. Without a public IP address, how do I get my logs forwarded to the Security Onion server safely and securely?
    - Fix: Set up a WireGuard tunnel from the EC2 instance to my OPNsense router, a tool I hadn't used before which was fun to learn.
3. Traffic for the WireGuard was being dropped on the DShield Sensor.
    - Fix: Did troubleshooting and added an iptables rule to allow traffic to/from the WireGuard tunnel and configured the service to start on boot.
4. Web logs were not reaching Security Onion because the integration path was `/srv/log/webhoneypot/*`, a folder that doesn't exist.
    - Fix: Changed the path to `/srv/log/webhoneypot_*.json` to match the actual files.

## Sample Dashboard

The sample dashboard below has a count of:

- Top Source countries
- Top/Bottom Source IPs (Cowrie + Suricata)
- Top/Bottom usernames tried (Cowrie)
- Top/Bottom passwords tried (Cowrie)
- Suricata Alerts by signature count
- Source IPs by unique usernames/passwords tried
- Commands run in Cowrie shell after "successful" SSH logon
- Cowrie files by SHA-256

![Events over time, source IPs and countries](images/dashboard-traffic.png)

![Usernames and passwords tried](images/dashboard-logins.png)

![Suricata alerts and source IPs](images/dashboard-alerts.png)

![Commands run and files captured](images/dashboard-commands.png)

## Summary and Next Steps

Now I have a working honeypot, log forwarding, signature and anomaly detection NIDS, plus some fancy dashboards to monitor! I had a ton of fun doing this project and learned a lot from the setup experience alone. Now I plan to create some more Kibana visualization dashboards, update Zeek/Suricata dashboards, and create some automated playbooks to analyze threat actors' attacks!

## Related

- [Panchan Worm: Honeypot Investigation](/panchan-analysis/), an attack captured with this setup

## Resources

- Suricata Documentation: <https://docs.suricata.io/en/suricata-8.0.8/>
- Zeek Documentation: <https://docs.zeek.org/en/current/>
- DShield Honeypot: <https://github.com/DShield-ISC/dshield>
- Security Onion Documentation: <https://docs.securityonion.net/>
- WireGuard Quick start: <https://www.wireguard.com/quickstart/>
- OPNsense Router Documentation: <https://docs.opnsense.org/>
