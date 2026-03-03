# TP0: Basic Network Configuration

## Objectives
- Manage network interfaces
- Configure static IP addresses
- Set up network aliases
- Configure local name resolution (hosts file)
- Test connectivity

---

## 1. Network Interface Information
First, we identify the network interfaces available on the system.

**Command:**
```bash
ip addr
```

**My Current State:**
- **Interface Name:** `ens33`
- **Current NAT IP:** `192.168.75.134`

> [!IMPORTANT]
> **Screenshot 1:** Take a screenshot of the `ip addr` output you just ran.
> `![Network Interfaces](./screenshots/step1_interfaces.png)`

---

## 2. Setting a Static IP (For Lab Requirements)
To follow the TP instructions, we configure `ens33` with the static IP `192.168.1.100`.

**Command:**
```bash
sudo ifconfig ens33 192.168.1.100 netmask 255.255.255.0
```


---

## 3. Creating Network Aliases
We can assign multiple IP addresses to a single network card.

**Commands:**
```bash
sudo ifconfig ens33:1 192.168.1.101 netmask 255.255.255.0
sudo ifconfig ens33:2 192.168.1.102 netmask 255.255.255.0
```

> [!TIP]
> **Screenshot 2:** Show the output of `ifconfig` after adding aliases.
> `![IP Aliases](./screenshots/step3_aliases.png)`

---

## 4. Local Name Resolution
Configuring `/etc/hosts` to associate an IP with a machine name.

**Modification:**
Add the following line to `/etc/hosts`:
```text
192.168.1.100  votre_machine_nom
```

---

## 5. Connectivity Testing
Verifying the configuration using `ping`.

**Testing commands:**
- `ping 127.0.0.1` (Loopback)
- `ping 192.168.1.100` (Local IP)
- `ping votre_machine_nom` (Local Name)
- `ping 8.8.8.8` (Internet - requires NAT/Gateway)

> [!TIP]
> **Screenshot 3:** Successful ping tests.
> `![Connectivity Tests](./screenshots/step5_ping.png)`
