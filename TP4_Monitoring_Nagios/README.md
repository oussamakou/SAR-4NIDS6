# TP4: Monitoring with Nagios

## Objectives
- Install Nagios Core and Plugins from source.
- Configure Nagios to monitor the local system.
- Add external hosts and services for monitoring.
- Access the Nagios Web Interface.

---

## 1. Prerequisites
Install the internal dependencies required for compiling Nagios.

**Commands:**
```bash
sudo apt update
sudo apt install build-essential apache2 php libgd-dev libapache2-mod-php libperl-dev libssl-dev daemon wget -y
```

---

## 2. User and Group Creation
Nagios runs under its own user account.

**Commands:**
```bash
sudo useradd nagios
sudo groupadd nagcmd
sudo usermod -a -G nagcmd nagios
sudo usermod -a -G nagios,nagcmd www-data
```

---

## 3. Download & Extract Nagios Core
We are using version 4.5.9.

**Commands:**
```bash
cd ~
wget https://github.com/NagiosEnterprises/nagioscore/releases/download/nagios-4.5.9/nagios-4.5.9.tar.gz
tar -xzf nagios-4.5.9.tar.gz
cd nagios-4.5.9
```

---

## 4. Compile and Install
Configure the build and install the binaries.

**Commands:**
```bash
sudo ./configure --with-nagios-group=nagios --with-command-group=nagcmd
sudo make all
sudo make install
sudo make install-commandmode
sudo make install-init
sudo make install-config
```

> [!IMPORTANT]
> **Screenshot 1:** Output of `sudo make all` or successful compilation.
> `![Nagios Compilation](./screenshots/step4_compilation.png)`

---

## 5. Web Interface Configuration
Install the Apache configuration for Nagios.

**Commands:**
```bash
sudo /usr/bin/install -c -m 644 sample-config/httpd.conf /etc/apache2/sites-available/nagios.conf
sudo ln -s /etc/apache2/sites-available/nagios.conf /etc/apache2/sites-enabled/
sudo a2enmod rewrite cgi
sudo systemctl restart apache2
```

---

## 6. Admin User Setup
Create a password for the `nagiosadmin` user.

**Command:**
```bash
sudo htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin
# Set password: sarsar
```

---

## 7. Nagios Plugins
Download and install the plugins to enable actual monitoring checks.

**Commands:**
```bash
cd ~
wget https://nagios-plugins.org/download/nagios-plugins-2.1.2.tar.gz
tar -xzf nagios-plugins-2.1.2.tar.gz
cd nagios-plugins-2.1.2/
./configure --with-nagios-user=nagios --with-nagios-group=nagios --with-openssl
sudo make
sudo make install
```

---

## 8. Final Verification
Start the Nagios service and access the dashboard.

**Commands:**
```bash
sudo systemctl enable nagios
sudo systemctl restart nagios
```

**Access:** `http://your_server_ip/nagios`

> [!IMPORTANT]
> **Screenshot 2:** Nagios Dashboard showing the `localhost` status.
> `![Nagios Dashboard](./screenshots/step8_dashboard.png)`
