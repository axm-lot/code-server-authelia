# code-server + Authelia 2FA — Documentation de déploiement

> Protection de [code-server](https://github.com/coder/code-server) par un portail d'authentification [Authelia](https://www.authelia.com/) (login + TOTP 2FA) derrière un reverse proxy Nginx, sur un VPS Ubuntu 24.04 (DigitalOcean).

## Architecture

```
Internet (HTTPS)
       │
       ▼
┌──────────────────────────────────────────┐
│              Nginx (port 443)            │
│                                          │
│  code.charlotaxm.me                      │
│    ├── auth_request ──► Authelia (9091)   │
│    │   401 ? → redirect auth.charlotaxm  │
│    └── proxy_pass ──► code-server (8080)  │
│                                          │
│  auth.charlotaxm.me                      │
│    └── proxy_pass ──► Authelia (9091)     │
└──────────────────────────────────────────┘
       │                         │
       ▼                         ▼
┌─────────────┐        ┌────────────────┐
│ code-server │        │   Authelia     │
│ 127.0.0.1   │        │  (Docker)      │
│   :8080     │        │ 127.0.0.1:9091 │
└─────────────┘        │   + Redis      │
                       └────────────────┘
```

**Principes de sécurité :**
- code-server écoute **uniquement** sur `127.0.0.1:8080` (inaccessible depuis l'extérieur)
- Authelia écoute **uniquement** sur `127.0.0.1:9091`
- Toute requête vers `code.charlotaxm.me` passe par `auth_request` Nginx → Authelia
- Si non authentifié → redirection `302` vers le portail Authelia
- Authentification : mot de passe + TOTP (Google Authenticator / Authy)

---

## Prérequis

| Composant | Version |
|-----------|---------|
| Ubuntu | 24.04 LTS |
| Docker + Compose | 29.x / v5.x |
| Nginx | installé via apt |
| Certbot | avec plugin nginx |
| code-server | installé via apt/deb |

**DNS (Cloudflare) :**

| Type | Nom | Contenu | Proxy |
|------|-----|---------|-------|
| A | `code` | `104.xxx.xxx.xxx` | ✅ Proxied |
| A | `auth` | `104.xxx.xxx.xxx` | ✅ Proxied |

---

## Étapes de déploiement

### 1. Restreindre code-server à localhost

Fichier : `~/.config/code-server/config.yaml`

```yaml
bind-addr: 127.0.0.1:8080
auth: password
password: <MOT_DE_PASSE>
cert: false
```

```bash
sudo systemctl restart code-server@ops
# Vérifier que le port n'est plus exposé
ss -tlnp | grep 8080
# Doit afficher : 127.0.0.1:8080
```

### 2. Déployer Authelia (Docker Compose)

Fichier : [`authelia/docker-compose.yml`](authelia/docker-compose.yml)

```bash
cd ~/authelia
docker compose up -d
# Vérifier
docker compose ps
curl http://127.0.0.1:9091/api/health
# → {"status":"OK"}
```

### 3. Configurer Authelia

Fichiers :
- [`authelia/configuration.yml`](authelia/configuration.yml) — configuration principale
- [`authelia/users_database.yml`](authelia/users_database.yml) — base utilisateurs (argon2id)

**Générer un hash de mot de passe :**

```bash
docker run --rm authelia/authelia:latest \
  authelia crypto hash generate argon2 --password 'MonMotDePasse'
```

**Générer les secrets :**

```bash
# JWT secret (reset password)
openssl rand -hex 64

# Session secret
openssl rand -hex 64

# Storage encryption key
openssl rand -hex 64
```

### 4. Configurer Nginx

#### Snippets Authelia

Fichier : [`nginx/snippets/authelia-location.conf`](nginx/snippets/authelia-location.conf)

→ Définit l'endpoint interne `/internal/authelia/authz` qui interroge Authelia pour chaque requête.

Fichier : [`nginx/snippets/authelia-proxy.conf`](nginx/snippets/authelia-proxy.conf)

→ À inclure dans chaque `location` protégé. Déclenche `auth_request` et redirige vers le portail si non authentifié.

#### Vhosts

Fichier : [`nginx/auth.charlotaxm.me`](nginx/auth.charlotaxm.me) — portail Authelia

Fichier : [`nginx/code.charlotaxm.me`](nginx/code.charlotaxm.me) — code-server protégé

**Installation des fichiers Nginx :**

```bash
# Snippets
sudo cp nginx/snippets/*.conf /etc/nginx/snippets/

# Vhosts
sudo cp nginx/auth.charlotaxm.me /etc/nginx/sites-available/
sudo cp nginx/code.charlotaxm.me /etc/nginx/sites-available/
sudo ln -sf /etc/nginx/sites-available/auth.charlotaxm.me /etc/nginx/sites-enabled/
sudo ln -sf /etc/nginx/sites-available/code.charlotaxm.me /etc/nginx/sites-enabled/

# Test et reload
sudo nginx -t && sudo nginx -s reload
```

### 5. Certificats SSL (Let's Encrypt)

```bash
sudo certbot --nginx -d auth.charlotaxm.me --non-interactive --agree-tos --email contact@charlotaxm.me
# Le certificat pour code.charlotaxm.me doit déjà exister
```

### 6. Enregistrer le TOTP 2FA

1. Aller sur `https://auth.charlotaxm.me`
2. Se connecter avec les identifiants
3. Cliquer sur **Register device** (TOTP)
4. Récupérer le code de vérification :
   ```bash
   sudo cat ~/authelia/data/notification.txt
   ```
5. Saisir le code one-time dans le navigateur
6. Scanner le QR code avec Google Authenticator / Authy

> **Note :** Le notifier est en mode `filesystem`. Pour recevoir les codes par email, configurer un serveur SMTP dans `configuration.yml` ([doc Authelia](https://www.authelia.com/configuration/notifications/smtp/)).

---

## Fichiers de configuration (référence)

```
code-server-authelia/
├── README.md                              ← ce fichier
├── authelia/
│   ├── docker-compose.yml                 ← stack Docker (Authelia + Redis)
│   ├── configuration.yml                  ← config Authelia (secrets masqués)
│   └── users_database.yml                 ← utilisateurs (hash masqué)
└── nginx/
    ├── snippets/
    │   ├── authelia-location.conf         ← endpoint auth_request
    │   └── authelia-proxy.conf            ← protection par location
    ├── auth.charlotaxm.me                 ← vhost portail Authelia
    └── code.charlotaxm.me                 ← vhost code-server protégé
```

---

## Checklist de validation

```bash
# 1. Authelia accessible
curl -s -o /dev/null -w "%{http_code}" https://auth.charlotaxm.me/
# → 200

# 2. code-server redirige vers Authelia
curl -s -o /dev/null -w "%{http_code}" -L --max-redirs 0 https://code.charlotaxm.me/
# → 302

# 3. code-server inaccessible en direct
curl -s -o /dev/null -w "%{http_code}" --connect-timeout 3 http://104.248.25.235:8080/
# → 000 (connexion refusée)

# 4. Authelia healthy
curl -s http://127.0.0.1:9091/api/health
# → {"status":"OK"}

# 5. Nginx config valide
sudo nginx -t
# → syntax is ok

# 6. Containers running
cd ~/authelia && docker compose ps
# → authelia: healthy, authelia-redis: healthy
```

---

## Commandes utiles

```bash
# Logs Authelia (temps réel)
cd ~/authelia && docker compose logs -f authelia

# Redémarrer la stack
cd ~/authelia && docker compose restart

# Redémarrer code-server
sudo systemctl restart code-server@ops

# Recharger Nginx après modif
sudo nginx -t && sudo nginx -s reload

# Voir les sessions actives Redis
docker exec authelia-redis redis-cli keys '*'
```

---

## Sécurité — Points d'attention

| Risque | Mitigation |
|--------|-----------|
| Accès direct au port 8080 | `bind-addr: 127.0.0.1:8080` |
| Accès direct au port 9091 | Docker publie sur `127.0.0.1:9091` uniquement |
| Brute-force login | Authelia intègre un rate-limiter natif |
| Secrets en clair dans les fichiers | Fichiers en `600`, lisibles uniquement par le propriétaire |
| Absence de 2FA | Policy `two_factor` obligatoire dans `access_control` |
| Certificats expirés | Certbot auto-renew via systemd timer |
