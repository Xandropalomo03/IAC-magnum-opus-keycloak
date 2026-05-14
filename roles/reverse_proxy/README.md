# Reverse Proxy Role

## Beschrijving

De `reverse_proxy` role installeert en configureert een generieke Nginx reverse proxy op Linux-systemen.

De role is ontworpen om herbruikbaar en flexibel te zijn. De configuratie van virtual hosts en upstream applicaties gebeurt volledig via variabelen in de inventory (`group_vars` of `host_vars`), zodat dezelfde role gebruikt kan worden voor verschillende toepassingen zoals:

- Keycloak
- Grafana
- GitLab
- interne webapplicaties
- API gateways

De role beheert optioneel ook firewallregels via `firewalld`.

---

# Functionaliteiten

De role voert volgende taken uit:

- Installatie van Nginx
- Activeren en starten van de Nginx service
- Deployen van een algemene Nginx configuratie
- Aanmaken van virtual host configuraties
- Reverse proxy configuratie naar backend applicaties
- Optioneel beheren van firewallregels
- Verwijderen van de standaard Nginx welcome page
- Automatische restart van Nginx bij configuratiewijzigingen
- Idempotente deployment

---

# Role structuur

```text
roles/reverse_proxy/
├── defaults/
│   └── main.yml
├── handlers/
│   └── main.yml
├── tasks/
│   ├── main.yml
│   ├── install.yml
│   ├── configure.yml
│   ├── firewall.yml
│   └── vhosts.yml
├── templates/
│   ├── nginx.conf.j2
│   └── vhost.conf.j2
└── README.md
```

---

# Vereisten

## Ondersteunde systemen

Getest op:

- AlmaLinux 9
- RHEL 9 compatible systemen

## Vereiste Ansible collections

```bash
ansible-galaxy collection install ansible.posix
```

---

# Variabelen

## defaults/main.yml

```yaml
---
reverse_proxy_package: nginx

reverse_proxy_service: nginx

reverse_proxy_manage_firewall: true

reverse_proxy_firewall_services:
  - http
  - https

reverse_proxy_sites: []

reverse_proxy_config_path: /etc/nginx/conf.d

reverse_proxy_worker_connections: 1024
```

---

# Reverse proxy sites configureren

De role gebruikt de variabele `reverse_proxy_sites` om virtual hosts aan te maken.

## Voorbeeld

```yaml
reverse_proxy_sites:
  - server_name: auth.lab.local
    upstream_host: 127.0.0.1
    upstream_port: 8080
```

---

# Meerdere virtual hosts

```yaml
reverse_proxy_sites:
  - server_name: auth.lab.local
    upstream_host: 192.168.1.20
    upstream_port: 8080

  - server_name: grafana.lab.local
    upstream_host: 192.168.1.30
    upstream_port: 3000

  - server_name: gitlab.lab.local
    upstream_host: 192.168.1.40
    upstream_port: 8929
```

---

# Firewall beheer

Firewallbeheer is optioneel.

## Inschakelen

```yaml
reverse_proxy_manage_firewall: true
```

## Uitschakelen

```yaml
reverse_proxy_manage_firewall: false
```

Wanneer `firewalld` niet aanwezig is op het systeem, worden firewall taken automatisch overgeslagen.

---

# Voorbeeld inventory configuratie

## group_vars/proxy.yml

```yaml
---
reverse_proxy_sites:
  - server_name: auth.lab.local
    upstream_host: 127.0.0.1
    upstream_port: 8080
```

---

# Voorbeeld playbook

```yaml
---
- name: Deploy reverse proxy
  hosts: proxy

  roles:
    - reverse_proxy
```

---

# Gebruikte Nginx functionaliteiten

De role configureert standaard:

- Reverse proxy forwarding
- Proxy headers
- WebSocket ondersteuning
- HTTP/1.1 upstream communicatie

---

# Reverse proxy architectuur

```text
Client
   ↓
Nginx Reverse Proxy
   ↓
Backend Applicatie
```

Voorbeeld:

```text
https://auth.lab.local
        ↓
Nginx
        ↓
http://127.0.0.1:8080
```

---

# Idempotentie

De role is volledig idempotent.

Een tweede uitvoering zonder wijzigingen resulteert in:

```text
changed=0
```

---

# Toekomstige uitbreidingen

Mogelijke uitbreidingen:

- TLS ondersteuning
- Let's Encrypt integratie
- HTTP → HTTPS redirect
- Load balancing
- Security headers
- Rate limiting
- Authentication middleware

Deze uitbreidingen kunnen toegevoegd worden zonder de bestaande role architectuur te wijzigen.

---