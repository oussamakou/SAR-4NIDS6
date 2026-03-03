# TP1: Web Server Configuration (Apache2)

## Objectives
- Install and configure Apache2 on Ubuntu 22.04.
- Set up **Name-based** Virtual Hosts.
- Set up **IP-based** Virtual Hosts.
- Set up **Port-based** Virtual Hosts.

---

## 1. Installation of Apache2
Update the package list and install the Apache2 web server.

**Commands:**
```bash
sudo apt update
sudo apt install apache2 -y
```

> [!TIP]
> **Screenshot 1:** Show that Apache2 is installed and running (`sudo systemctl status apache2`).
> `![Apache2 Status](./screenshots/step1_apache_status.png)`

---

## 2. Name-Based Virtual Hosts
We will host two sites: `esprit1.com` and `esprit2.com` on the same IP.

### Step 2.1: Directory Structure
```bash
sudo mkdir -p /var/www/esprit1.com/public_html
sudo mkdir -p /var/www/esprit2.com/public_html
```

### Step 2.2: Permissions
```bash
sudo chown -R $USER:$USER /var/www/esprit1.com/public_html
sudo chown -R $USER:$USER /var/www/esprit2.com/public_html
sudo chmod -R 755 /var/www
```

### Step 2.3: Create Demo Pages
Create a simple `index.html` for each site.
- `/var/www/esprit1.com/public_html/index.html`
- `/var/www/esprit2.com/public_html/index.html`

### Step 2.4: Configuration Files
Copy the default config and modify it:
```bash
sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/esprit1.com.conf
sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/esprit2.com.conf
```
*Edit each file to set `ServerName`, `ServerAdmin`, and `DocumentRoot` accordingly.*

### Step 2.5: Enable Sites
```bash
sudo a2ensite esprit1.com.conf
sudo a2ensite esprit2.com.conf
sudo a2dissite 000-default.conf
sudo systemctl reload apache2
```

> [!TIP]
> **Screenshot 2:** Browsing both `esprit1.com` and `esprit2.com` (requires adding them to `/etc/hosts`).
> `![Name-based Virtual Hosts](./screenshots/step2_name_based.png)`

---

## 3. IP-Based Virtual Hosts
We will use the IP aliases from TP0 (`192.168.1.102`) for a third site: `esprit3.com`.

### Step 3.1: Configuration
Create `/etc/apache2/sites-available/esprit3.com.conf` and update the `<VirtualHost>` tag:
```apache
<VirtualHost 192.168.1.102:80>
    ServerName www.esprit3.com
    DocumentRoot /var/www/esprit3.com/public_html
    ...
</VirtualHost>
```

> [!TIP]
> **Screenshot 3:** Browsing `esprit3.com` on its specific IP.
> `![IP-based Virtual Host](./screenshots/step3_ip_based.png)`

---

## 4. Port-Based Virtual Hosts
Serving a site on a different port (e.g., `8080`).

### Step 4.1: Update Listen Port
Edit `/etc/apache2/ports.conf` to add `Listen 8080`.

### Step 4.2: Configuration
Create `/etc/apache2/sites-available/esprit4.com.conf`:
```apache
<VirtualHost *:8080>
    ServerName www.esprit4.com
    DocumentRoot /var/www/esprit4.com/public_html
    ...
</VirtualHost>
```

> [!TIP]
> **Screenshot 4:** Browsing `esprit4.com` on port 8080.
> `![Port-based Virtual Host](./screenshots/step4_port_based.png)`
