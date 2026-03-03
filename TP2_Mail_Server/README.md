# TP2: Mail Server Implementation (Postfix & Dovecot)

## Objectives
- Install and configure a Mail Transfer Agent (MTA) using **Postfix**.
- Install and configure a Mail Delivery Agent (MDA) using **Dovecot**.
- Setup user accounts and system aliases.
- Test the mail flow using `telnet` and a GUI client (Thunderbird).

---

## 1. Creating User Accounts
We create two local users, `user1` and `user2`, to test internal mail delivery.

**Commands:**
```bash
sudo useradd -m user1
sudo passwd user1
# Enter password: user1 (or as preferred)

sudo useradd -m user2
sudo passwd user2
# Enter password: user2
```

---

## 2. Installing Postfix
Postfix is our MTA. During installation, select **"Internet Site"** and set the system mail name to **`esprit.com`**.

**Commands:**
```bash
sudo apt update
sudo apt install postfix -y
```

> [!IMPORTANT]
> **Screenshot 1:** Postfix installation prompts (Internet Site / esprit.com).
> `![Postfix Installation](./screenshots/step2_postfix_install.png)`

---

## 3. Configuring Postfix
Modify `/etc/postfix/main.cf` to set the hostname and mailbox format.

**Key changes in `main.cf`:**
- `myhostname = mail.esprit.com`
- `mydestination = $myhostname, esprit.com, localhost.esprit.com, localhost`
- `mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128, 192.168.1.0/24` (Update with your subnet)
- `home_mailbox = Maildir/`

---

## 4. System Aliases
Configuring `/etc/aliases` to redirect root mail.

**Commands:**
```bash
sudo nano /etc/aliases
# Add: 
# user1: user1@esprit.com
# user2: user2@esprit.com

sudo newaliases
```

---

## 5. Firewall Configuration
Allow SMTP (25), POP3 (110), and IMAP (143).

**Commands:**
```bash
sudo ufw allow 25/tcp
sudo ufw allow 110/tcp
sudo ufw allow 143/tcp
sudo ufw reload
```

---

## 6. Testing Postfix (SMTP)
Use `telnet` to send a test mail from `user1` to `user2`.

**Commands:**
```bash
telnet localhost 25
# Commands inside telnet:
# ehlo localhost
# mail from:user1@esprit.com
# rcpt to:user2@esprit.com
# data
# Subject: Test Mail
# Hello from user1!
# .
# quit
```

> [!TIP]
> **Screenshot 2:** Successful SMTP session via telnet.
> `![SMTP Test](./screenshots/step6_smtp_test.png)`

---

## 7. Installing & Configuring Dovecot
Dovecot allows users to retrieve their mail via IMAP/POP3.

**Commands:**
```bash
sudo apt install dovecot-imapd dovecot-pop3d -y
```

*Configure `/etc/dovecot/conf.d/10-mail.conf` to use `Maildir`.*

---

## 8. Final Test (Thunderbird)
Configure Thunderbird with `user1@esprit.com` and `user2@esprit.com` using the server's IP address and send a test email.

> [!TIP]
> **Screenshot 3:** Thunderbird receiving the test email.
> `![Thunderbird Test](./screenshots/step8_thunderbird.png)`
