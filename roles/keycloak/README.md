# Keycloak Ansible Role

## Beschrijving

Deze Ansible role installeert en configureert een herbruikbare Keycloak omgeving op Linux servers.

De role ondersteunt:
- installatie van Keycloak
- configuratie van Keycloak
- systemd service configuratie
- reverse proxy ondersteuning
- externe PostgreSQL database
- optioneel firewall beheer
- health en metrics endpoints
- HTTP en HTTPS configuratie

De role is ontworpen om:
- herbruikbaar te zijn
- flexibel te zijn via variabelen
- projectspecifieke configuratie via group_vars of host_vars toe te laten

---

# Vereisten

## Ondersteunde systemen

- AlmaLinux 9
- RHEL 9 compatible systemen
- Linux systemen met systemd

## Vereiste software

- Java 21 OpenJDK
- PostgreSQL server (optioneel extern)
- firewalld (optioneel)

---

# Role structuur

```text
roles/keycloak/
├── defaults/
├── handlers/
├── tasks/
├── templates/
└── README.md
```

---

# Variabelen

## Algemene configuratie

| Variabele | Beschrijving | Default |
|---|---|---|
| keycloak_version | Keycloak versie | 26.2.5 |
| keycloak_install_dir | Installatie directory | /opt/keycloak |
| keycloak_download_dir | Tijdelijke download directory | /tmp |

---

## Gebruikers configuratie

| Variabele | Beschrijving | Default |
|---|---|---|
| keycloak_user | Linux gebruiker | keycloak |
| keycloak_group | Linux groep | keycloak |

---

## Netwerk configuratie

| Variabele | Beschrijving | Default |
|---|---|---|
| keycloak_bind_address | Bind adres | 0.0.0.0 |
| keycloak_http_enabled | HTTP activeren | true |
| keycloak_http_port | HTTP poort | 8080 |
| keycloak_https_enabled | HTTPS activeren | false |
| keycloak_https_port | HTTPS poort | 8443 |
| keycloak_hostname | Hostname | localhost |

---

## Reverse proxy configuratie

| Variabele | Beschrijving | Default |
|---|---|---|
| keycloak_proxy_enabled | Reverse proxy ondersteuning | false |
| keycloak_proxy_headers | Proxy headers type | xforwarded |
| keycloak_proxy_mode | Proxy mode | "" |

---

## Database configuratie

| Variabele | Beschrijving | Default |
|---|---|---|
| keycloak_db_vendor | Database type | postgres |
| keycloak_db_host | Database host | localhost |
| keycloak_db_port | Database poort | 5432 |
| keycloak_db_name | Database naam | keycloak |
| keycloak_db_user | Database gebruiker | keycloak |
| keycloak_db_password | Database wachtwoord | "" |

---

## Administrator configuratie

| Variabele | Beschrijving | Default |
|---|---|---|
| keycloak_admin_user | Bootstrap admin gebruiker | admin |
| keycloak_admin_password | Bootstrap admin wachtwoord | change_me |

---

## Firewall configuratie

| Variabele | Beschrijving | Default |
|---|---|---|
| keycloak_manage_firewall | Firewall beheren | true |
| keycloak_firewall_services | Firewall services | [http, https] |

---

## Monitoring configuratie

| Variabele | Beschrijving | Default |
|---|---|---|
| keycloak_enable_health | Health endpoint activeren | true |
| keycloak_enable_metrics | Metrics endpoint activeren | true |

---

# Voorbeeld playbook

```yaml
---
- name: Deploy Keycloak
  hosts: keycloak

  roles:
    - keycloak
```

---

# Voorbeeld group_vars

## group_vars/keycloak.yml

```yaml
keycloak_hostname: auth.lab.local

keycloak_proxy_enabled: true
keycloak_proxy_headers: xforwarded

keycloak_db_host: 192.168.1.12
keycloak_db_name: keycloak
keycloak_db_user: keycloak

keycloak_admin_user: admin
keycloak_admin_password: "{{ vault_keycloak_admin_password }}"
```

---

# Vault voorbeeld

## group_vars/all/vault.yml

```yaml
vault_keycloak_admin_password: "SUPER_SECRET_PASSWORD"

vault_keycloak_db_password: "SUPER_SECRET_DB_PASSWORD"
```

---

# Firewall gedrag

De role controleert automatisch of firewalld aanwezig is.

Indien firewalld niet geïnstalleerd is:
- worden firewall taken automatisch geskipt

Dit zorgt ervoor dat de role:
- bruikbaar blijft op minimale systemen
- bruikbaar blijft in containers
- bruikbaar blijft achter externe firewalls

---

# Reverse proxy ondersteuning

De role ondersteunt reverse proxy deployments.

Voorbeeld:
- NGINX reverse proxy
- Keycloak intern op poort 8080
- HTTPS terminatie op de reverse proxy

Voorbeeld architectuur:

```text
Client
  ↓
NGINX Reverse Proxy
  ↓
Keycloak
  ↓
PostgreSQL
```

---

# Idempotentie

De role is idempotent:
- meerdere uitvoeringen veroorzaken geen onnodige wijzigingen
- configuratie wordt enkel aangepast indien nodig

---

# Handlers

De role bevat handlers voor:
- systemd reload
- Keycloak restart

---

# Beveiliging

Gevoelige informatie hoort:
- niet in defaults
- niet in playbooks

Gebruik:
- Ansible Vault
- group_vars
- host_vars

voor:
- wachtwoorden
- tokens
- secrets

---