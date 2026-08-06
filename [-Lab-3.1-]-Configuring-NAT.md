# Lab 3.1: Configuring NAT

## Task 1: Switch dom0’s Netplan from a bridge back to a plain interface

<img width="936" height="258" alt="image" src="https://github.com/user-attachments/assets/fc9610b6-1398-4759-bea5-d29a262d43cc" />

Commented out the bridge and set dhcp4 to be yes on the interface.

<img width="550" height="45" alt="image" src="https://github.com/user-attachments/assets/68393697-8630-4a50-8809-2c04d9c89dad" />

Applied the config and then rebooted

<img width="741" height="219" alt="image" src="https://github.com/user-attachments/assets/575f324b-672f-451e-bac2-baa15a1f63a9" />

Can see now the ip is now on the interface rather than the bridge

## Task 2: Enable IP forwarding persistently

<img width="935" height="419" alt="image" src="https://github.com/user-attachments/assets/3f49c436-8451-4235-b2af-a8690d2eae7c" />

Uncommented to allow for IP forwarding

<img width="433" height="50" alt="image" src="https://github.com/user-attachments/assets/0c66b9c1-063c-4793-acc1-b1effc1ae63f" />

Verified that it worked

## Task 3: Add the masquerade rule

<img width="659" height="129" alt="image" src="https://github.com/user-attachments/assets/3e38ef86-0908-416c-8bd4-4d05b58526dc" />

Lets guest VMs reach external networks via dom0.

## Task 4: Make the rule survive a reboot

<img width="653" height="317" alt="image" src="https://github.com/user-attachments/assets/b5ef184e-3772-4e77-bbf2-b8771565356f" />

Installed packed to allow ip tables to be persistent

<img width="664" height="51" alt="image" src="https://github.com/user-attachments/assets/fa7e8e2f-eee5-4e81-90a3-e9d10672ca11" />

## Part 4 - Point the guest at NAT

```
#!/bin/bash

# Load Xen’s common virtual interface functions and variables
. /etc/xen/scripts/vif-common.sh

# Define the private network used by DomU guests
SUBNET="192.168.5.0/24"

# Define Dom0’s IP address on the private DomU network (acts as the gateway)
ROUTER_IP="192.168.5.1"

case "$command" in
    online)
        # Bring the virtual interface up so it can transmit and receive packets
        ip link set "$dev" up

        # Assign the router IP address to the Dom0 side of the virtual interface
        ip addr add "$ROUTER_IP"/24 dev "$dev"

        # Enable IPv4 packet forwarding so Dom0 can route traffic from DomU
        echo 1 > /proc/sys/net/ipv4/ip_forward

        # Check whether a NAT rule already exists; if not, add a MASQUERADE rule
        # to translate DomU private IP addresses when accessing external networks
        iptables -t nat -C POSTROUTING -s "$SUBNET" ! -d "$SUBNET" -j MASQUERADE 2>/dev/null || \
            iptables -t nat -A POSTROUTING -s "$SUBNET" ! -d "$SUBNET" -j MASQUERADE
        ;;

    offline)
        # Actions performed when Xen removes the virtual interface

        # Disable the virtual interface
        ip link set "$dev" down
        ;;

esac

# Exit successfully
exit 0
```

<img width="952" height="187" alt="image" src="https://github.com/user-attachments/assets/ca1d2220-74af-4f02-98dd-47e43ea5058e" />

Added the script above

<img width="540" height="27" alt="image" src="https://github.com/user-attachments/assets/0d7639fb-f007-4855-9970-724deba65a30" />

Made script executable

## Task 5: Update the guest’s vif line

<img width="936" height="318" alt="image" src="https://github.com/user-attachments/assets/ef06692f-c5c9-412b-a82e-5ae0e901d7dd" />

Modified clone1 config so that it uses the script in vif line

<img width="785" height="126" alt="image" src="https://github.com/user-attachments/assets/34b42f9e-d344-412d-8b80-65d4c7ec7e31" />

Had to recreate lv because it had been removed previously

<img width="664" height="112" alt="image" src="https://github.com/user-attachments/assets/32f62786-e787-49f0-86f0-169eb7e2d6a7" />

Created vm

<img width="544" height="151" alt="image" src="https://github.com/user-attachments/assets/dc5b8bc0-4cf8-41ca-9736-dbefd7433d12" />

attached using `sudo xl console clone1`

## Task 6: Set a static address in the guest

```
student@lab2:~$ cat /etc/netplan/01-netcfg.yaml
# This file describes the network interfaces available on your system
# For more information, see netplan(5).
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: no
      addresses:
        - 192.168.5.2/24
      routes:
        - to: 0.0.0.0/0
          via: 192.168.5.1
      nameservers:
        addresses:
          - 192.168.5.1
          - 1.1.1.1
```

<img width="541" height="312" alt="image" src="https://github.com/user-attachments/assets/92c46f24-f8b0-4a2c-93ab-4a40f0524386" />

Set config as above

<img width="277" height="34" alt="image" src="https://github.com/user-attachments/assets/b2311fd6-065a-42a9-8bb4-0c5efd1b9a9d" />

Applied config

## Task 7: Prove the path works, layer by layer

<img width="238" height="77" alt="image" src="https://github.com/user-attachments/assets/cd8eaa6e-e2c1-4943-a924-15bd3ed6199d" />

Found issue that had to use OP addresses

<img width="476" height="222" alt="image" src="https://github.com/user-attachments/assets/c6c16981-ee0f-4d75-8432-03585758e77d" />

## Task 8: Revert the changes

<img width="619" height="256" alt="image" src="https://github.com/user-attachments/assets/8431d780-abd8-4752-b8e5-729de7ab7b5b" />

Reverted change to netplan to enable bridge again

<img width="484" height="26" alt="image" src="https://github.com/user-attachments/assets/811b0bf0-6eeb-4201-ba3c-61b6137d622f" />

<img width="581" height="386" alt="image" src="https://github.com/user-attachments/assets/86a23802-cfb1-483e-9ab7-bd38e4ad97a0" />

Reverted guest config

<img width="646" height="94" alt="image" src="https://github.com/user-attachments/assets/d960610d-99cf-4e83-8b61-494aaecc1a46" />

Reverted ip tables

<img width="685" height="225" alt="image" src="https://github.com/user-attachments/assets/e26bf02c-d79f-4b25-8a44-cc53edf4551c" />

I had destroyed the previous one, recreated to see if all is working as should before today.

<img width="640" height="168" alt="image" src="https://github.com/user-attachments/assets/8d836d29-513a-4cf0-9b86-9033414dbe56" />

Guess 1 works as expected off the bridge

##

## Wrap-up and Reflection

### 1. Bridging vs NAT

**How does a guest get its address?**
- **Bridging:** From the physical LAN by DHCP
- **NAT:** Uses it's own local static ip

**Is the guest reachable from the LAN?**
- **Bridging:** The guest appears like a normal device and can be accessed directly. 
- **NAT:** No. because the guest is hidden behind dom0.

**Where does the security boundary sit?**
- **Bridging:** The guest is exposed directly to the LAN, must provide much of its own security.
- **NAT:** The security boundary is at dom0, which controls traffic entering and leaving the private network.

**When would you deliberately choose each?**
- **Bridging:** When the VM needs to behave like a normal machine on the network.
- **NAT:** When the VM only needs outbound internet access and you need better isolation.

---

### 2. IP Forwarding vs NAT

**What does enabling IP forwarding do?**

It allows packets to be routed through dom0, to pass traffic out to the external network.

**What does the NAT (MASQUERADE) rule do?**

It rewrites the source IP address of packets leaving the private network, so they appear to come from dom0's public interface. Return traffic is then translated back to the correct guest.

**Why is IP forwarding alone not enough for a guest with a private IP address to access the internet?**

Because the guest has a private IP it's unable to communicate out on the network, NAT fixes this by translating its private address into dom0's public address.

---

### 3. NAT as a Security Default

**Why is outbound-only NAT a useful security default?**

It allows guests to initiate outbound connections while blocking unsolicited inbound connections by default. This reduces the attack surface and helps protect guests from direct access.

**What must you deliberately configure to make a service inside a NATed guest accessible from outside?**

You must configure port forwarding (DNAT) or another explicit forwarding rule in dom0 to direct incoming traffic to the guest.

---

### 4. Security Boundary in dom0

**Why is the masquerade (NAT) rule configured in dom0 instead of inside the guest?**

Dom0 is the system that connects both the private guest network and the external network, so it performs the routing and address translation for all guests. The guest has no direct connection to the external network.

**Why is enforcing the security boundary below the guest stronger than relying on a firewall running inside the guest?**

Security controls in dom0 cannot be easily changed by software running inside the guest. Even if a guest is compromised or misconfigured, dom0 still controls what network traffic is allowed, providing stronger isolation and centralized enforcement.