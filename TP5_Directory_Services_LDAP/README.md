# TP5: Directory Services with OpenLDAP

## Objectives
- Install and configure OpenLDAP on Ubuntu 22.04.
- Reconfigure the `slapd` daemon to set the base DN.
- Create a Directory Information Tree (DIT) using LDIF files.
- Add Organizational Units (OUs), Groups, and Users.
- Test the directory structure using `ldapsearch` and a GUI tool (JXplorer).

---

## 1. Installation of OpenLDAP
Install the LDAP server (`slapd`) and the client utilities (`ldap-utils`).

**Commands:**
```bash
sudo apt update
sudo apt install slapd ldap-utils -y
```

> [!IMPORTANT]
> **Password Prompt:** During installation, you will be asked to set an administrator password for LDAP.
> (Suggested: `sarsar`)

---

## 2. Global Configuration
We reconfigure the package to set our specific domain (`sardomain.com`).

**Command:**
```bash
sudo dpkg-reconfigure slapd
```

**Configuration steps:**
1.  **Omit OpenLDAP server configuration?** No
2.  **DNS domain name:** `sardomain.com`
3.  **Organization name:** `sardomain.com`
4.  **Administrator password:** (re-enter your password)
5.  **Remove database when slapd is purged?** Yes
6.  **Move old database?** Yes

> [!IMPORTANT]
> **Screenshot 1:** Show the reconfiguration step for `sardomain.com`.
> `![LDAP Configuration](./screenshots/step2_reconfigure.png)`

---

## 3. Local Client Config
Update `/etc/ldap/ldap.conf` to make searching easier.

**Command:**
```bash
sudo nano /etc/ldap/ldap.conf
```
*Uncomment and set:*
```text
BASE    dc=sardomain,dc=com
URI     ldap://localhost
```

---

## 4. Building the DIT (Directory Information Tree)
We use LDIF files to add structure to our directory.

### Step 4.1: Create Base OUs
Create a file named `base-groups.ldif`:
```ldif
dn: ou=People,dc=sardomain,dc=com
objectClass: organizationalUnit
ou: People

dn: ou=Groups,dc=sardomain,dc=com
objectClass: organizationalUnit
ou: Groups

dn: ou=Files,dc=sardomain,dc=com
objectClass: organizationalUnit
ou: Files
```
**Apply:**
```bash
ldapadd -x -D cn=admin,dc=sardomain,dc=com -W -f base-groups.ldif
```

---

### Step 4.2: Create Groups and Users
Add your developers and users (e.g., `amine`, `ahmed`).

> [!TIP]
> **Screenshot 2:** Output of a successful `ldapsearch` showing your new structure.
> ```bash
> ldapsearch -x -LLL -b dc=sardomain,dc=com
> ```
> `![LDAP Search Results](./screenshots/step4_ldap_search.png)`

---

## 5. GUI Verification
Install JXplorer to visualize the directory.

**Command:**
```bash
sudo apt install jxplorer -y
```

> [!IMPORTANT]
> **Screenshot 3:** JXplorer showing the tree structure (`sardomain.com -> People -> amine`).
> `![JXplorer View](./screenshots/step5_jxplorer.png)`
