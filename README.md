# Moodle Docker Setup Guide (External DB + Nginx Reverse Proxy with HTTPS)

This guide helps you deploy a **Moodle instance using Docker Compose**, where:

- Moodle runs in a **container**
- MySQL runs on the **host or any other machine**
- Nginx acts as a **reverse proxy with HTTPS** (also on the host)

---

## 📁 Folder Structure

```
moodle-docker/
│
├── Dockerfile                    # Custom PHP 8.3 + Apache + Moodle setup
├── docker-compose.yml            # Defines the Moodle service
├── config_with_working_ssl.conf  # Contains DB and other configs
├── nginx/moodle.conf             # Nginx config with reverse proxy and SSL
├── run                           # bash install script
```

---

## ✅ Prerequisites

- Docker & Docker Compose installed
- MySQL or MariaDB server running (host or remote)
- Nginx installed on host
- Ports `80`, `443`, and `8080` must be free

---

## 🛠 Step 1 – Install Requirements

Install the following:

```bash
sudo apt install docker.io docker-compose nginx certbot git mysql-server
```

---

## 🔐 Step 2 – Generate SSL Certificate

Use Certbot to generate SSL:

```bash
sudo certbot --nginx
```

Follow the interactive instructions.

---

## Step 3 – Configure the Database

- Make MySQL/MariaDB accessible from any IP or domain.
- Create database and user for Moodle.
- Follow the Moodle DB setup instructions:  
  👉 https://docs.moodle.org/500/en/Installation_quick_guide

---

## Step 4 – Configure Moodle

Edit `config_with_working_ssl.conf`:

- Set domain
- DB host/user/password
- Refer to [`config_with_doc.php`](config_with_doc.php) for documented config

---

## Final Step – Run Setup Script

Run the setup script:

```bash
chmod +x run
./run
```

Ensure you’re in a Bash environment.

---

## ⚠️ Final Notes

- **Don’t reuse the same DB twice** unless you clean it first.
- **Always note the version ID** from `version.php` for it play a major role in config in your setup.

