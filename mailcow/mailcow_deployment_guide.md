# Guide de déploiement Mailcow avec Dokploy — Emails Professionnels

## Table des matières

1. [Prérequis](#prérequis)
2. [Architecture](#architecture)
3. [Installation sur le serveur (via SSH)](#1-installation-sur-le-serveur)
4. [Configuration mailcow.conf](#2-configuration-mailcowconf)
5. [Certificat SSL](#3-certificat-ssl)
6. [Démarrage de Mailcow](#4-démarrage-de-mailcow)
7. [Intégration dans Dokploy](#5-intégration-dans-dokploy)
8. [Configuration DNS sur Camoo.hosting](#6-configuration-dns-sur-camoohosting)
9. [Ajouter des domaines dans Mailcow](#7-ajouter-des-domaines-dans-mailcow)
10. [Créer des boîtes mail professionnelles](#8-créer-des-boîtes-mail)
11. [Configurer DKIM / SPF / DMARC](#9-configurer-dkim-spf-dmarc)
12. [Accès aux emails](#10-accès-aux-emails)
13. [Intégration Spring Boot](#11-intégration-spring-boot)
14. [Commandes utiles](#12-commandes-utiles)
15. [Dépannage](#13-dépannage)

---

## Prérequis

| Élément | Valeur minimale |
|---|---|
| OS | Ubuntu 22.04 LTS |
| RAM | **6 GB minimum** (8 GB recommandé) |
| CPU | 2 vCores |
| Disque | 20 GB |
| Docker | ≥ 24.x + Compose plugin |
| Dokploy | Installé sur le même serveur ou un serveur séparé |

### Ports requis (à ouvrir dans le firewall)

| Port | Protocole | Usage |
|---|---|---|
| 25 | TCP | SMTP (réception) |
| 465 | TCP | SMTPS (envoi sécurisé) |
| 587 | TCP | Submission (envoi avec STARTTLS) |
| 143 | TCP | IMAP |
| 993 | TCP | IMAPS |
| 110 | TCP | POP3 |
| 995 | TCP | POP3S |
| 8085 | TCP | Interface Web Mailcow (HTTP) |
| 8443 | TCP | Interface Web Mailcow (HTTPS) |

> ⚠️ **IMPORTANT** : Beaucoup de fournisseurs cloud (AWS, DigitalOcean, Hetzner) **bloquent le port 25** par défaut. Vous devez ouvrir un ticket support pour le débloquer.

---

## Architecture

```
┌─────────────────────────────────────────────────┐
│                   SERVEUR VPS                    │
│                                                  │
│  ┌──────────┐     ┌──────────────────────────┐  │
│  │ Dokploy  │     │  Mailcow (Docker Compose) │  │
│  │ (gestion)│     │                            │  │
│  │          │     │  ┌─────┐ ┌──────┐ ┌────┐  │  │
│  └──────────┘     │  │NGINX│ │Postfix│ │Dove│  │  │
│                   │  │:8085│ │ :25  │ │cot │  │  │
│                   │  └─────┘ └──────┘ └────┘  │  │
│                   │  ┌─────┐ ┌──────┐ ┌────┐  │  │
│                   │  │SOGo │ │MySQL │ │Redis│  │  │
│                   │  └─────┘ └──────┘ └────┘  │  │
│                   └──────────────────────────┘  │
└─────────────────────────────────────────────────┘
        ▲
        │  DNS (MX, A, SPF, DKIM, DMARC)
        │
┌───────┴──────────────────────────┐
│  le nom de domaine principale de votre choix  │  mathurinosarl.com │
│  (Camoo.hosting DNS)             │
└──────────────────────────────────┘
```

---

## 1. Installation sur le serveur

### 1.1 Installer Docker

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER && newgrp docker
```

### 1.2 Cloner et configurer Mailcow

```bash
cd /opt
git clone https://github.com/mailcow/mailcow-dockerized
cd mailcow-dockerized

# Générer la configuration
./generate_config.sh
```

> Lors de `generate_config.sh`, entrer votre hostname mail : **`le nom de domaine de votre choix`**

---

## 2. Configuration `mailcow.conf`

```bash
vi mailcow.conf
```

Modifier/vérifier ces lignes :

```ini
# ------------------------------
# mailcow web ui configuration
# ------------------------------
# example.org is _not_ a valid hostname, use a fqdn here.
# Default admin user is "admin"
# Default password is "moohoo"
MAILCOW_HOSTNAME=le nom de domaine de votre choix

# Password hash algorithm
# Only certain password hash algorithm are supported. For a fully list of supported schemes,
# see https://docs.mailcow.email/models/model-passwd/
MAILCOW_PASS_SCHEME=BLF-CRYPT

# ------------------------------
# SQL database configuration
# ------------------------------
DBNAME=mailcow
DBUSER=mailcow

# Please use long, random alphanumeric strings (A-Za-z0-9)
DBPASS=TFdt2MXsUHc7S5wMUelynOeB3XdJ
DBROOT=yaGjlEBmZ0ZbA5pXkBYzHdXGNLFw

# ------------------------------
# REDIS configuration
# ------------------------------
REDISPASS=y3q93Mt1YPdWiqdv930oD0XoREIy

# ------------------------------
# HTTP/S Bindings
# ------------------------------

# You should use HTTPS, but in case of SSL offloaded reverse proxies:
# Might be important: This will also change the binding within the container.
# If you use a proxy within Docker, point it to the ports you set below.
# Do _not_ use IP:PORT in HTTP(S)_BIND or HTTP(S)_PORT
# IMPORTANT: Do not use port 8081, 9081, 9082 or 65510!
# Example: HTTP_BIND=1.2.3.4
# For IPv4 leave it as it is: HTTP_BIND= & HTTPS_PORT=
# For IPv6 see https://docs.mailcow.email/post_installation/firststeps-ip_bindings/
HTTP_PORT=8085
HTTP_BIND=

HTTPS_PORT=8443
HTTPS_BIND=

# Redirect HTTP connections to HTTPS - y/n
HTTP_REDIRECT=n

# ------------------------------
# Other bindings
# ------------------------------
# You should leave that alone
# Format: 11.22.33.44:25 or 12.34.56.78:465 etc.
SMTP_PORT=25
SMTPS_PORT=465
SUBMISSION_PORT=587
IMAP_PORT=143
IMAPS_PORT=993
POP_PORT=110
POPS_PORT=995
SIEVE_PORT=4190
DOVEADM_PORT=127.0.0.1:19991
SQL_PORT=127.0.0.1:13306
REDIS_PORT=127.0.0.1:7654

# Your timezone
# See https://en.wikipedia.org/wiki/List_of_tz_database_time_zones for a list of timezones
# Use the column named 'TZ identifier' + pay attention for the column named 'Notes'
TZ=Africa/Lagos

# Fixed project name
# Please use lowercase letters only
COMPOSE_PROJECT_NAME=mailcowdockerized

# Used Docker Compose version
# Switch here between native (compose plugin) and standalone
# For more information take a look at the mailcow docs regarding the configuration options.
# Normally this should be untouched but if you decided to use either of those you can switch it manually here.
# Please be aware that at least one of those variants should be installed on your machine or mailcow will fail.
DOCKER_COMPOSE_VERSION=

# Set this to "allow" to enable the anyone pseudo user. Disabled by default.
# When enabled, ACL can be created, that apply to "All authenticated users"
# This should probably only be activated on mail hosts, that are used exclusively by one organisation.
# Otherwise a user might share data with too many other users.
ACL_ANYONE=disallow

# Garbage collector cleanup
# Deleted domains and mailboxes are moved to /var/vmail/_garbage/timestamp_sanitizedstring
# How long should objects remain in the garbage until they are being deleted? (value in minutes)
# Check interval is hourly
MAILDIR_GC_TIME=7200

# Additional SAN for the certificate
#
# You can use wildcard records to create specific names for every domain you add to mailcow.
# Example: Add domains "example.com" and "example.net" to mailcow, change ADDITIONAL_SAN to a value like:
#ADDITIONAL_SAN=imap.*,smtp.*
# This will expand the certificate to "imap.example.com", "smtp.example.com", "imap.example.net", "smtp.example.net"
# plus every domain you add in the future.
#
# You can also just add static names...
#ADDITIONAL_SAN=srv1.example.net
# ...or combine wildcard and static names:
#ADDITIONAL_SAN=imap.*,srv1.example.com
ADDITIONAL_SAN=

# Obtain certificates for autodiscover.* and autoconfig.* domains.
# This can be useful to switch off in case you are in a scenario where a reverse proxy already handles those.
# There are mixed scenarios where ports 80,443 are occupied and you do not want to share certs
# between services. So acme-mailcow obtains for maildomains and all web-things get handled
# in the reverse proxy.
AUTODISCOVER_SAN=y

# Additional server names for mailcow UI
#
# Specify alternative addresses for the mailcow UI to respond to
# This is useful when you set mail.* as ADDITIONAL_SAN and want to make sure mail.maildomain.com will always point to the mailcow UI.
# If the server name does not match a known site, Nginx decides by best-guess and may redirect users to the wrong web root.
# You can understand this as server_name directive in Nginx.
# Comma separated list without spaces! Example: ADDITIONAL_SERVER_NAMES=a.b.c,d.e.f
ADDITIONAL_SERVER_NAMES=

# Skip running ACME (acme-mailcow, Let's Encrypt certs) - y/n
SKIP_LETS_ENCRYPT=n

# Create separate certificates for all domains - y/n
# this will allow adding more than 100 domains, but some email clients will not be able to connect with alternative hostnames
# see https://doc.dovecot.org/admin_manual/ssl/sni_support
ENABLE_SSL_SNI=n

# Skip IPv4 check in ACME container - y/n
SKIP_IP_CHECK=n

# Skip HTTP verification in ACME container - y/n
SKIP_HTTP_VERIFICATION=n

# Skip Unbound (DNS Resolver) Healthchecks (NOT Recommended!) - y/n
SKIP_UNBOUND_HEALTHCHECK=n

# Skip ClamAV (clamd-mailcow) anti-virus (Rspamd will auto-detect a missing ClamAV container) - y/n
SKIP_CLAMD=n

# Skip Olefy (olefy-mailcow) anti-virus for Office documents (Rspamd will auto-detect a missing Olefy container) - y/n
SKIP_OLEFY=n

# Skip SOGo: Will disable SOGo integration and therefore webmail, DAV protocols and ActiveSync support (experimental, unsupported, not fully implemented) - y/n
SKIP_SOGO=n

# Skip FTS (Fulltext Search) for Dovecot on low-memory, low-threaded systems or if you simply want to disable it.
# Dovecot inside mailcow use Flatcurve as FTS Backend.
SKIP_FTS=n

# Dovecot Indexing (FTS) Process maximum heap size in MB, there is no recommendation, please see Dovecot docs.
# Flatcurve (Xapian backend) is used as the FTS Indexer. It is supposed to be efficient in CPU and RAM consumption.
# However: Please always monitor your Resource consumption!
FTS_HEAP=128

# Controls how many processes the Dovecot indexing process can spawn at max.
# Too many indexing processes can use a lot of CPU and Disk I/O.
# Please visit: https://doc.dovecot.org/configuration_manual/service_configuration/#indexer-worker for more information
FTS_PROCS=1

# Allow admins to log into SOGo as email user (without any password)
ALLOW_ADMIN_EMAIL_LOGIN=n

# Enable watchdog (watchdog-mailcow) to restart unhealthy containers
USE_WATCHDOG=y

# Send watchdog notifications by mail (sent from watchdog@MAILCOW_HOSTNAME)
# CAUTION:
# 1. You should use external recipients
# 2. Mails are sent unsigned (no DKIM)
# 3. If you use DMARC, create a separate DMARC policy ("v=DMARC1; p=none;" in _dmarc.MAILCOW_HOSTNAME)
# Multiple rcpts allowed, NO quotation marks, NO spaces
#WATCHDOG_NOTIFY_EMAIL=a@example.com,b@example.com,c@example.com
#WATCHDOG_NOTIFY_EMAIL=

# Send notifications to a webhook URL that receives a POST request with the content type "application/json".
# You can use this to send notifications to services like Discord, Slack and others.
#WATCHDOG_NOTIFY_WEBHOOK=https://discord.com/api/webhooks/XXXXXXXXXXXXXXXXXXX/XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
# JSON body included in the webhook POST request. Needs to be in single quotes.
# Following variables are available: SUBJECT, BODY
#WATCHDOG_NOTIFY_WEBHOOK_BODY='{"username": "mailcow Watchdog", "content": "****\n"}'

# Notify about banned IP (includes whois lookup)
WATCHDOG_NOTIFY_BAN=n

# Send a notification when the watchdog is started.
WATCHDOG_NOTIFY_START=y

# Subject for watchdog mails. Defaults to "Watchdog ALERT" followed by the error message.
#WATCHDOG_SUBJECT=

# Checks if mailcow is an open relay. Requires a SAL. More checks will follow.
# https://www.servercow.de/mailcow?lang=en
# https://www.servercow.de/mailcow?lang=de
# No data is collected. Opt-in and anonymous.
# Will only work with unmodified mailcow setups.
WATCHDOG_EXTERNAL_CHECKS=n

# Enable watchdog verbose logging
WATCHDOG_VERBOSE=n

# Max log lines per service to keep in Redis logs
LOG_LINES=9999

# Internal IPv4 /24 subnet, format n.n.n (expands to n.n.n.0/24)
# Use private IPv4 addresses only, see https://en.wikipedia.org/wiki/Private_network#Private_IPv4_addresses
IPV4_NETWORK=172.28.1

# Internal IPv6 subnet in fc00::/7
# Use private IPv6 addresses only, see https://en.wikipedia.org/wiki/Private_network#Private_IPv6_addresses
IPV6_NETWORK=fd4d:6169:6c63:6f77::/64

# Use this IPv4 for outgoing connections (SNAT)
#SNAT_TO_SOURCE=

# Use this IPv6 for outgoing connections (SNAT)
#SNAT6_TO_SOURCE=

# Create or override an API key for the web UI
# You _must_ define API_ALLOW_FROM, which is a comma separated list of IPs
# An API key defined as API_KEY has read-write access
# An API key defined as API_KEY_READ_ONLY has read-only access
# Allowed chars for API_KEY and API_KEY_READ_ONLY: a-z, A-Z, 0-9, -
# You can define API_KEY and/or API_KEY_READ_ONLY

#API_KEY=
#API_KEY_READ_ONLY=
#API_ALLOW_FROM=172.22.1.1,127.0.0.1
API_KEY=mK8xR2pL9nQ4vT7wJ3cY6bF1eA5sD0hN
API_KEY_READ_ONLY=
API_ALLOW_FROM=0.0.0.0/0
# mail_home is ~/Maildir
MAILDIR_SUB=Maildir

# SOGo session timeout in minutes
SOGO_EXPIRE_SESSION=480

# SOGo URL encryption key (exactly 16 characters, limited to A–Z, a–z, 0–9)
# This key is used to encrypt email addresses within SOGo URLs
SOGO_URL_ENCRYPTION_KEY=x5gDLhMjH63Q63Ev

# DOVECOT_MASTER_USER and DOVECOT_MASTER_PASS must both be provided. No special chars.
# Empty by default to auto-generate master user and password on start.
# User expands to DOVECOT_MASTER_USER@mailcow.local
# LEAVE EMPTY IF UNSURE
DOVECOT_MASTER_USER=admin
# LEAVE EMPTY IF UNSURE
DOVECOT_MASTER_PASS=moohoo

# WebAuthn device manufacturer verification
# After setting WEBAUTHN_ONLY_TRUSTED_VENDORS=y only devices from trusted manufacturers are allowed
# root certificates can be placed for validation under mailcow-dockerized/data/web/inc/lib/WebAuthn/rootCertificates
WEBAUTHN_ONLY_TRUSTED_VENDORS=n

# Spamhaus Data Query Service Key
# Optional: Leave empty for none
# Enter your key here if you are using a blocked ASN (OVH, AWS, Cloudflare e.g) for the unregistered Spamhaus Blocklist.
# If empty, it will completely disable Spamhaus blocklists if it detects that you are running on a server using a blocked AS.
# Otherwise it will work normally.
SPAMHAUS_DQS_KEY=

# IPv6 Controller Section
# This variable controls the usage of IPv6 within mailcow.
# Can either be true or false | Defaults to true
# WARNING: MAKE SURE TO PROPERLY CONFIGURE IPv6 ON YOUR HOST FIRST BEFORE ENABLING THIS AS FAULTY CONFIGURATIONS CAN LEAD TO OPEN RELAYS!
# A COMPLETE DOCKER STACK REBUILD (compose down && compose up -d) IS NEEDED TO APPLY THIS.
ENABLE_IPV6=false

# Prevent netfilter from setting an iptables/nftables rule to isolate the mailcow docker network - y/n
# CAUTION: Disabling this may expose container ports to other neighbors on the same subnet, even if the ports are bound to localhost
DISABLE_NETFILTER_ISOLATION_RULE=n
```

> ⚠️ Générer votre propre `API_KEY` (32 caractères alphanumériques).
> ⚠️ **Ne jamais utiliser `moohoo`** comme mot de passe en production !

---

## 3. Certificat SSL

### Option A : Let's Encrypt (recommandé en production)

Mettre `SKIP_LETS_ENCRYPT=n` dans `mailcow.conf`. Mailcow générera automatiquement le certificat au démarrage.

### Option B : Certificat auto-signé (dev/test)

```bash
mkdir -p data/assets/ssl

openssl req -x509 -nodes -days 3650 -newkey rsa:2048 \
  -keyout data/assets/ssl/key.pem \
  -out data/assets/ssl/cert.pem \
  -subj "/C=CM/ST=Centre/L=Yaounde/O=YouthFP/CN=le nom de domaine de votre choix"
```

---

## 4. Démarrage de Mailcow

```bash
docker compose pull
docker compose up -d

# Vérifier que tout tourne
docker compose ps
docker compose logs nginx-mailcow --tail=20
```

### ⚠️ Erreur : "Pool overlaps with other one on this address space"

Si vous obtenez cette erreur, le subnet `172.22.1.0/24` est déjà utilisé par un autre service (Dokploy, Traefik, etc.).

**1. Identifier les réseaux existants :**

```bash
docker network ls
docker network inspect $(docker network ls -q) | grep -E '"Name"|"Subnet"'
```

**2. Changer le subnet dans `mailcow.conf` :**

```bash
vi /opt/mailcow-dockerized/mailcow.conf
```

Modifier la ligne `IPV4_NETWORK` :

```ini
# Avant (conflit) :
IPV4_NETWORK=172.22.1

# Après (choisir un subnet libre, ex: 172.28.1, 172.29.1, 172.30.1) :
IPV4_NETWORK=172.28.1
```

**3. Relancer :**

```bash
docker compose up -d
```

---

## 5. Intégration dans Dokploy

Mailcow est un stack Docker Compose complexe. **Il ne faut PAS le déployer comme une "Application" classique** dans Dokploy.

### Méthode recommandée

1. **Installer Mailcow manuellement via SSH** (étapes 1-4 ci-dessus)
2. **Dans Dokploy**, créer un nouveau projet de type **"Docker Compose"**
3. Pointer vers le répertoire `/opt/mailcow-dockerized`
4. Dokploy pourra ensuite :
   - Visualiser les logs des conteneurs
   - Monitorer l'état des services
   - Gérer le cycle de vie (restart/stop)

### ⚠️ Éviter les conflits avec Traefik (Dokploy)

Si Dokploy utilise Traefik comme reverse proxy :

| Problème | Solution |
|---|---|
| Traefik occupe les ports 80/443 | Mailcow utilise `HTTP_PORT=8085` et `HTTPS_PORT=8443` |
| Traefik intercepte le trafic | Les ports SMTP (25, 465, 587) et IMAP (993) sont en TCP pur, Traefik ne les gère pas par défaut |
| Conflit de certificats SSL | Chaque service gère ses propres certificats séparément |

---

## 6. Configuration DNS sur Camoo.hosting

C'est l'étape **la plus importante**. Sans DNS correct, vos emails ne fonctionneront pas.

### 6.1 Configuration pour `le nom de domaine principale de votre choix`

Dans le panneau DNS de Camoo.hosting (`camoo.hosting/c_panel/dns-managers`), ajoutez ces enregistrements :

| Hôte | Type | Cible / Valeur | Priorité | Notes |
|---|---|---|---|---|
| `le nom de domaine de votre choix` | **A** | `IP_DE_VOTRE_SERVEUR` | - | Pointe vers votre VPS |
| `le nom de domaine principale de votre choix` | **MX** | `le nom de domaine de votre choix` | **10** | Dirige les emails vers le serveur mail |
| `autoconfig.le nom de domaine principale de votre choix` | **CNAME** | `le nom de domaine de votre choix` | - | Auto-configuration clients mail |
| `autodiscover.le nom de domaine principale de votre choix` | **CNAME** | `le nom de domaine de votre choix` | - | Auto-découverte (Outlook) |
| `le nom de domaine principale de votre choix` | **TXT** | `v=spf1 mx a ~all` | - | SPF — autorise le serveur à envoyer |
| `_dmarc.le nom de domaine principale de votre choix` | **TXT** | `v=DMARC1; p=quarantine; ruf=mailto:postmaster@le nom de domaine principale de votre choix` | - | DMARC |
| `dkim._domainkey.le nom de domaine principale de votre choix` | **TXT** | *(voir étape 9)* | - | DKIM — à copier depuis Mailcow |

### 6.2 Configuration pour `mathurinosarl.com`

Même chose chez le registrar de `mathurinosarl.com` :

| Hôte | Type | Cible / Valeur | Priorité |
|---|---|---|---|
| `mail.mathurinosarl.com` | **A** | `IP_DE_VOTRE_SERVEUR` | - |
| `mathurinosarl.com` | **MX** | `le nom de domaine de votre choix` | **10** |
| `mathurinosarl.com` | **TXT** | `v=spf1 mx a ~all` | - |
| `_dmarc.mathurinosarl.com` | **TXT** | `v=DMARC1; p=quarantine; ruf=mailto:postmaster@mathurinosarl.com` | - |
| `dkim._domainkey.mathurinosarl.com` | **TXT** | *(voir étape 9)* | - |

> 💡 **Note** : Le record MX de `mathurinosarl.com` pointe vers `le nom de domaine de votre choix` car c'est le même serveur Mailcow qui gère les deux domaines.

### 6.3 Comment ajouter un enregistrement sur Camoo.hosting

D'après vos captures d'écran :

1. Cliquez sur **"Ajouter une entrée DNS +"** (bouton vert)
2. Dans le formulaire :
   - **Hôte** : saisir le nom (ex: `mail` pour `le nom de domaine de votre choix`)
   - **Type** : sélectionner le type (A, MX, TXT, CNAME...)
   - **Cible** : saisir la valeur
   - **Priorité** : uniquement pour MX (mettre `10`)
3. Cliquer sur **"Sauvegarder"**

### 6.4 Reverse DNS (PTR) — CRUCIAL

Contactez votre hébergeur VPS pour configurer le **reverse DNS** :

```
IP_DU_SERVEUR → le nom de domaine de votre choix
```

Sans rDNS, vos emails seront marqués comme spam par Gmail, Outlook, etc.

---

## 7. Ajouter des domaines dans Mailcow

### 7.1 Accéder à l'interface admin

Ouvrez : `http://IP_DU_SERVEUR:8085`

- Login : `admin`
- Mot de passe : celui défini dans `mailcow.conf`

> ⚠️ Changez le mot de passe admin immédiatement !

### 7.2 Ajouter le domaine `le nom de domaine principale de votre choix`

1. Allez dans **Configuration** → **Mail Setup** → **Domains**
2. Cliquez **"Add domain"**
3. Remplissez :
   - **Domain** : `le nom de domaine principale de votre choix`
   - **Max. mailboxes** : selon vos besoins (ex: 50)
   - **Mailbox quota (MB)** : ex: 1024 (1 GB par boîte)
4. Cliquez **"Add domain and restart SOGo"**



> 💡 Vous pouvez ajouter autant de domaines que nécessaire sur la même instance Mailcow.

---

## 8. Créer des boîtes mail

### 8.1 Créer une boîte mail

1. Allez dans **Configuration** → **Mail Setup** → **Mailboxes**
2. Cliquez **"Add mailbox"**
3. Remplissez :

| Champ | Exemple pour YouthFP | Exemple pour Mathurinosa |
|---|---|---|
| **Username (local part)** | `contact` | `direction` |
| **Domain** | `le nom de domaine principale de votre choix` ▼ | `mathurinosarl.com` ▼ |
| **Full name** | `Contact YouthFP` | `Direction Mathurinosa` |
| **Password** | `MotDePasseFort!` | `MotDePasseFort!` |
| **Quota (MB)** | `1024` | `1024` |
| **Active** | ✅ | ✅ |

4. Cliquez **"Add"**

### 8.2 Exemples de boîtes à créer

**Pour `le nom de domaine principale de votre choix` :**

| Adresse | Usage |
|---|---|
| `contact@le nom de domaine principale de votre choix` | Contact général |
| `admin@le nom de domaine principale de votre choix` | Administration |
| `info@le nom de domaine principale de votre choix` | Informations |
| `noreply@le nom de domaine principale de votre choix` | Emails automatiques (Spring Boot) |
| `postmaster@le nom de domaine principale de votre choix` | Obligatoire (rapports DMARC) |

**Pour `mathurinosarl.com` :**

| Adresse | Usage |
|---|---|
| `contact@mathurinosarl.com` | Contact général |
| `direction@mathurinosarl.com` | Direction |
| `comptabilite@mathurinosarl.com` | Comptabilité |
| `noreply@mathurinosarl.com` | Emails automatiques |

---

## 9. Configurer DKIM / SPF / DMARC

### 9.1 Méthode rapide : le bouton DNS (recommandé)

Dans la page **Domaines** (`http://IP:8085/admin/mailbox`), cliquez sur le bouton vert **"DNS"** à droite du domaine `le nom de domaine principale de votre choix`.

Mailcow affiche **tous les enregistrements DNS nécessaires** en une seule page :
- Enregistrement **MX** avec la valeur exacte
- Enregistrement **SPF** (TXT) prêt à copier
- Enregistrement **DKIM** (TXT) avec la clé publique
- Enregistrement **DMARC** (TXT)
- Enregistrements **autoconfig/autodiscover**

> 💡 Il suffit de copier chaque valeur et de la coller dans Camoo.hosting.

### 9.2 Méthode manuelle : générer la clé DKIM

Si la clé DKIM n'apparaît pas dans le bouton DNS, il faut la générer :

1. Dans le menu du haut, cliquez sur **"Système"** (ou **"Configuration"**)
2. Cherchez l'onglet **"ARC/DKIM keys"** (ou **"Clés ARC/DKIM"**)
3. Sélectionnez `le nom de domaine principale de votre choix` dans la liste déroulante
4. Choisissez **2048** pour la longueur de clé
5. Cliquez **"Générer"**
6. Mailcow affiche une longue chaîne :
   ```
   v=DKIM1; k=rsa; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA...très_long...QwIDAQAB
   ```
7. **Copiez** cette chaîne

> ⚠️ Répétez pour chaque domaine (`le nom de domaine principale de votre choix`, `mathurinosarl.com`, etc.)

### 9.3 Ajouter la clé DKIM dans le DNS (Camoo.hosting)

Sur Camoo.hosting → DNS → **"Ajouter une entrée DNS +"** :

| Champ du formulaire | Valeur à saisir |
|---|---|
| **Hôte** | `dkim._domainkey` |
| **Type** | `TXT` |
| **Cible** | La clé copiée depuis Mailcow (commence par `v=DKIM1; k=rsa; p=...`) |

> Faites la même chose pour `mathurinosarl.com` avec sa propre clé DKIM (chez le registrar de ce domaine).

### 9.4 Vérifier la configuration

Utilisez ces outils en ligne pour valider :

| Outil | URL | Ce qu'il vérifie |
|---|---|---|
| MXToolbox | `mxtoolbox.com` | MX, SPF, DKIM, DMARC |
| Mail-tester | `mail-tester.com` | Score de délivrabilité global |
| DKIM Validator | `dkimvalidator.com` | Clé DKIM spécifiquement |

---

## 10. Accès aux emails

### 10.1 Webmail (SOGo)

| Service | URL |
|---|---|
| **Webmail SOGo** | `http://IP_DU_SERVEUR:8085/SOGo` |
| **Admin UI** | `http://IP_DU_SERVEUR:8085` |
| **API REST** | `http://IP_DU_SERVEUR:8085/api/v1/` |

Se connecter avec l'adresse email complète :
- **Login** : `contact@le nom de domaine principale de votre choix`
- **Mot de passe** : celui défini lors de la création

### 10.2 Client mail (Outlook, Thunderbird, Gmail mobile)

| Paramètre | Valeur |
|---|---|
| **Serveur IMAP** | `le nom de domaine de votre choix` |
| **Port IMAP** | `993` (SSL/TLS) |
| **Serveur SMTP** | `le nom de domaine de votre choix` |
| **Port SMTP** | `587` (STARTTLS) ou `465` (SSL) |
| **Identifiant** | `contact@le nom de domaine principale de votre choix` (adresse complète) |
| **Mot de passe** | Celui de la boîte mail |

> ⚠️ **IMPORTANT** : Thunderbird peut auto-détecter un mauvais serveur (ex: `mx-dc03.ewodi.net` de Camoo). Il faut toujours cliquer **"MODIFIER LA CONFIGURATION"** et saisir `le nom de domaine de votre choix` manuellement.

### 10.3 Problème de certificat SSL dans Thunderbird

Si Thunderbird affiche **"Le certificat ne provient pas d'une source sûre"**, c'est parce que Let's Encrypt n'a pas pu générer le certificat (les ports 80/443 sont occupés par Dokploy/Traefik).

#### Solution rapide : accepter le certificat auto-signé

Dans Thunderbird, quand l'alerte certificat apparaît → cliquez **"Confirmer l'exception de sécurité"**. Le mail fonctionnera normalement, c'est juste un avertissement visuel.

#### Solution définitive : obtenir un certificat Let's Encrypt (testé ✅)

Le problème : Mailcow écoute sur le port `8085`, mais Let's Encrypt a besoin du **port 80** pour la validation HTTP. Ce port est occupé par Dokploy/Traefik.

**Procédure complète :**

```bash
# 1. Arrêter Traefik (Dokploy) pour libérer le port 80
docker stop dokploy-traefik

# 2. Basculer Mailcow sur les ports 80/443
cd /opt/mailcow-dockerized
sed -i 's/HTTP_PORT=8085/HTTP_PORT=80/' mailcow.conf
sed -i 's/HTTPS_PORT=8443/HTTPS_PORT=443/' mailcow.conf

# 3. Forcer le redémarrage de nginx + acme (important : --force-recreate)
docker compose up -d --force-recreate nginx-mailcow acme-mailcow

# 4. Suivre les logs ACME en temps réel
docker compose logs -f acme-mailcow
# Attendre les messages :
#   "le nom de domaine de votre choix verified!"
#   "Certificate signed!"
#   "Certificate successfully obtained"
# Puis Ctrl+C pour quitter les logs

# 5. Remettre les ports d'origine
sed -i 's/HTTP_PORT=80/HTTP_PORT=8085/' mailcow.conf
sed -i 's/HTTPS_PORT=443/HTTPS_PORT=8443/' mailcow.conf

# 6. Relancer Mailcow avec les ports d'origine
docker compose up -d --force-recreate nginx-mailcow

# 7. Redémarrer Traefik (Dokploy)
docker start dokploy-traefik
```

> ⚠️ Vos applications Dokploy seront temporairement inaccessibles pendant les étapes 1-7 (~5 minutes).
> 💡 Le certificat Let's Encrypt est valide 90 jours. Il faudra refaire cette manip si le renouvellement automatique échoue (car le port 80 sera repris par Traefik).

---

### 10.4 Emails arrivent en spam — comment corriger

Si vos emails sont reçus mais atterrissent dans les **spams** de Gmail/Outlook, voici les causes et solutions :

#### 1. Reverse DNS (PTR) — cause #1

Le reverse DNS est **indispensable**. Sans lui, Gmail et Outlook classent systématiquement vos emails en spam.

**Vérifier :**

```bash
dig -x [IP_ADDRESS] +short
```

Si ça ne retourne pas `le nom de domaine de votre choix`, contactez votre **hébergeur VPS** pour configurer le PTR record :

```
[IP_ADDRESS] → le nom de domaine de votre choix
```

> ⚠️ Le PTR se configure **chez le fournisseur du VPS** (pas dans Camoo.hosting). C'est l'hébergeur qui contrôle l'IP.

#### 2. Tester votre score de délivrabilité

1. Allez sur **[mail-tester.com](https://www.mail-tester.com)**
2. Copiez l'adresse email temporaire affichée
3. Envoyez un email depuis votre boîte Mailcow vers cette adresse
4. Revenez sur mail-tester.com et cliquez "Vérifier votre score"
5. **Visez un score de 9+/10**

Le rapport détaille exactement ce qui manque (PTR, SPF, DKIM, DMARC, contenu, etc.)

#### 3. Vérifier les enregistrements DNS

```bash
# Vérifier SPF
dig TXT le nom de domaine principale de votre choix +short
# Attendu : "v=spf1 mx a ~all"

# Vérifier DKIM
dig TXT dkim._domainkey.le nom de domaine principale de votre choix +short
# Attendu : "v=DKIM1; k=rsa; p=MIIBIjAN..."

# Vérifier DMARC
dig TXT _dmarc.le nom de domaine principale de votre choix +short
# Attendu : "v=DMARC1; p=quarantine; ..."

# Vérifier MX
dig MX le nom de domaine principale de votre choix +short
# Attendu : 1 le nom de domaine de votre choix.

# Vérifier PTR (reverse DNS)
dig -x [IP_ADDRESS] +short
# Attendu : le nom de domaine de votre choix.
```

#### 4. Vérifier la réputation de l'IP

Votre IP pourrait être sur des blacklists. Vérifiez sur :
- [mxtoolbox.com/blacklists.aspx](https://mxtoolbox.com/blacklists.aspx) — entrez `[IP_ADDRESS]`
- Si l'IP est blacklistée, demandez un retrait (delist) sur chaque liste

#### 5. Récapitulatif des priorités

| Priorité | Élément | Impact sur la délivrabilité |
|---|---|---|
| 🔴 Critique | **PTR (reverse DNS)** | Sans PTR = spam systématique |
| 🔴 Critique | **SPF** | Vérifie que le serveur est autorisé à envoyer |
| 🔴 Critique | **DKIM** | Signature cryptographique des emails |
| 🟡 Important | **DMARC** | Politique anti-usurpation |
| 🟡 Important | **IP propre** | IP non blacklistée |
| 🟢 Bonus | **Contenu** | Éviter les mots spam, ajouter un lien de désabonnement |

---

## 11. Intégration Spring Boot

Dans `application.yml` :

```yaml
# ═══════════════════════════════════════════
# Configuration Mailcow API
# ═══════════════════════════════════════════
mailcow:
  api-url: http://IP_DU_SERVEUR:8085
  api-key: VOTRE_CLE_API_32_CARACTERES
  default-domain: le nom de domaine principale de votre choix
  master-user: admin
  master-password: VotreMotDePasseFort123!

# ═══════════════════════════════════════════
# Configuration SMTP pour envoi d'emails
# ═══════════════════════════════════════════
spring:
  mail:
    host: le nom de domaine de votre choix
    port: 587
    username: noreply@le nom de domaine principale de votre choix
    password: MotDePasseNoreply!
    properties:
      mail:
        smtp:
          auth: true
          starttls:
            enable: true
            required: true
```

Ou via variables d'environnement :

```bash
MAILCOW_API_URL=http://IP_DU_SERVEUR:8085
MAILCOW_API_KEY=VOTRE_CLE_API_32_CARACTERES
MAILCOW_DEFAULT_DOMAIN=le nom de domaine principale de votre choix
SPRING_MAIL_HOST=le nom de domaine de votre choix
SPRING_MAIL_PORT=587
SPRING_MAIL_USERNAME=noreply@le nom de domaine principale de votre choix
SPRING_MAIL_PASSWORD=MotDePasseNoreply!
```

---

## 12. Commandes utiles

```bash
# Arrêter Mailcow
cd /opt/mailcow-dockerized
docker compose down

# Redémarrer un service spécifique
docker compose restart nginx-mailcow
docker compose restart postfix-mailcow
docker compose restart dovecot-mailcow

# Voir les logs en temps réel
docker compose logs -f

# Logs d'un service spécifique
docker compose logs -f postfix-mailcow    # envoi/réception
docker compose logs -f dovecot-mailcow    # authentification

# Mettre à jour Mailcow
docker compose pull && docker compose up -d

# Forcer la recréation de Dovecot (Master User)
docker compose up -d --force-recreate dovecot-mailcow

# Vérifier l'état de tous les services
docker compose ps
```

---

## 13. Dépannage

| Erreur | Solution |
|---|---|
| `cert.pem: No such file` | Générer le certificat SSL (étape 3) |
| `nginx exited with code 1` | Problème SSL → vérifier le cert |
| `Dovecot health level: 0%` | Dépend du cert SSL → résoudre nginx d'abord |
| Interface inaccessible | Vérifier que le port `HTTP_PORT` est ouvert dans le firewall |
| API retourne 401 | Vérifier `API_KEY` et `API_ALLOW_FROM` dans `mailcow.conf` |
| IMAP `[AUTHENTICATIONFAILED]` | Modifier `DOVECOT_MASTER_USER/PASS` dans `mailcow.conf` puis : `docker compose up -d --force-recreate dovecot-mailcow` |
| Emails arrivent en spam | Vérifier SPF, DKIM, DMARC et le reverse DNS (PTR) |
| Port 25 bloqué | Contacter le fournisseur cloud pour débloquer le port |
| MX non résolu | Attendre la propagation DNS (jusqu'à 48h) ou vérifier sur mxtoolbox.com |
| Emails non reçus | Vérifier les logs Postfix : `docker compose logs -f postfix-mailcow` |
| `Pool overlaps with other one on this address space` | Conflit de subnet Docker. Changer `IPV4_NETWORK` dans `mailcow.conf` (ex: `172.28.1`) puis relancer `docker compose up -d` |
| Certificat SSL invalide (Thunderbird) | Let's Encrypt échoue car ports 80/443 pris par Dokploy. Accepter le certificat auto-signé ou libérer temporairement les ports (voir section 10.3) |
| `HTTP validation failed` dans logs ACME | Mailcow sur port 8085 mais Let's Encrypt a besoin du port 80. Voir section 10.3 |
| Thunderbird détecte le mauvais serveur | Cliquer "Modifier la configuration" et saisir `le nom de domaine de votre choix` manuellement |

---

## Checklist de mise en production

- [ ] Serveur VPS avec 6+ GB RAM
- [ ] Docker installé
- [ ] Mailcow cloné et configuré
- [ ] Port 25 débloqué chez le fournisseur cloud
- [ ] Ports ouverts dans le firewall (25, 465, 587, 993, 8085)
- [ ] Enregistrement A : `le nom de domaine de votre choix` → IP serveur
- [ ] Enregistrement MX : `le nom de domaine principale de votre choix` → `le nom de domaine de votre choix` (priorité 10)
- [ ] Enregistrement SPF (TXT) pour chaque domaine
- [ ] Reverse DNS (PTR) configuré
- [ ] Domaines ajoutés dans Mailcow UI
- [ ] Clés DKIM générées et ajoutées dans le DNS
- [ ] DMARC configuré pour chaque domaine
- [ ] Boîtes mail créées
- [ ] Mot de passe admin changé
- [ ] Test d'envoi/réception effectué
- [ ] Score vérifié sur mail-tester.com (viser 9+/10)
