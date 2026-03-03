# TP3: DNS Server Configuration (Bind9)

## Objectives
- Install and configure **Bind9** DNS server.
- Set up **Forward** and **Reverse** DNS zones for `esprit1.com`.
- Verify name resolution using `dig` and `nslookup`.
- Integrate DNS with the Web Server.

---

## 1. Installation of BIND 9
First, we install the BIND 9 server and utilities.

**Commands:**
```bash
sudo apt update
sudo apt install bind9 bind9utils bind9-doc dnsutils -y
```

> [!TIP]
> **Screenshot 1:** Verification that Bind9 is active (`sudo systemctl status bind9`).
> `![Bind9 Status](./screenshots/step1_bind_status.png)`

---

## 2. Global Options Configuration
Modify `/etc/bind/named.conf.options` to define the ACL (LAN) and recursion settings.

**Key changes:**
- Define `acl "trusted" { 127.0.0.0/8; 192.168.50.0/24; };` (Update with your IP range).
- Allow queries from trusted clients.
- Set up forwarders (e.g., Google DNS: `8.8.8.8`).

---

## 3. Zone Definitions
Add the zones to `/etc/bind/named.conf.local`.

**Added content:**
```text
zone "esprit1.com" {
    type master;
    file "/etc/bind/zones/esprit1.com";
};

zone "50.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/zones/esprit1.com.rev";
};
```

---

## 4. Forward Zone File
Create `/etc/bind/zones/esprit1.com` and add standard records (A, NS, CNAME).

---

## 5. Reverse Zone File
Create `/etc/bind/zones/esprit1.com.rev` to map IPs back to domain names (PTR records).

---

## 6. Testing Resolution
Verify that the configuration works using the `dig` command.

**Forward lookup:**
```bash
dig www.esprit1.com @localhost
```

**Reverse lookup:**
```bash
dig -x 192.168.50.160 @localhost
```

> [!IMPORTANT]
> **Screenshot 2:** Successful output of the `dig` command.
> `![DNS Test Results](./screenshots/step6_dig_test.png)`
