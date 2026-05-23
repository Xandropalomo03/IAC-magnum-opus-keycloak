# Keycloak Role

## Beschrijving

De `keycloak` role installeert en configureert een Keycloak Identity and Access Management server voor het Magnum Opus-project.

De role voorziet:

- installatie van Java 21
- downloaden en installeren van Keycloak
- configuratie van de Keycloak server
- bouwen van een geoptimaliseerde Keycloak binary
- configuratie van de systemd service
- aanmaken van een test realm
- aanmaken van testgebruikers
- aanmaken van een gesimuleerde client

Binnen dit project wordt Keycloak gebruikt als centrale authenticatie- en autorisatieserver met PostgreSQL als backend database.

De role is herbruikbaar gemaakt via variabelen zodat de deployment eenvoudig aangepast kan worden aan andere omgevingen.

---

## Structuur

```text
roles/keycloak/
├── defaults
│   └── main.yml
├── tasks
│   ├── configure.yml
│   ├── install.yml
│   ├── main.yml
│   ├── realm.yml
│   └── service.yml
└── templates
    ├── keycloak.conf.j2
    └── keycloak.service.j2
```

---

## Functionaliteit

### 1. Installatie van Java 21

Keycloak vereist Java 21. De role installeert `java-21-openjdk` via dnf en verwijdert eventuele oudere Java versies.

---

### 2. Installatie van Keycloak

De role downloadt Keycloak rechtstreeks van GitHub releases en extraheert het archief naar de installatiedirectory.

Er wordt een symbolische link aangemaakt zodat het pad altijd consistent blijft ongeacht de versie:

```
/opt/keycloak → /opt/keycloak-{{ keycloak_version }}
```

---

### 3. Configuratie

De role deployt een `keycloak.conf` via een Jinja2 template met onder andere:

- database connectie naar PostgreSQL
- HTTP binding
- hostname configuratie
- health en metrics endpoints

Na het deployen van de configuratie wordt `kc.sh build` uitgevoerd. Dit is vereist voor het gebruik van de `--optimized` flag bij opstarten, wat een snellere en efficiëntere start garandeert.

---

### 4. Bootstrap admin

De bootstrap admin credentials worden opgeslagen in een beveiligd environment bestand:

```
/etc/keycloak/keycloak.env
```

Dit bestand wordt enkel leesbaar gemaakt voor root (mode 0600) en ingeladen via de systemd service.

---

### 5. Systemd service

Keycloak wordt geconfigureerd als een systemd service met:

- automatisch opstarten bij boot
- automatisch herstarten bij crashes
- gebruik van een dedicated keycloak systeemgebruiker

---

### 6. Realm aanmaken

Na het opstarten maakt de role automatisch een test realm aan via `kcadm.sh`. De realm wordt enkel aangemaakt als deze nog niet bestaat, waardoor de role idempotent blijft.

---

### 7. Gebruikers aanmaken

Testgebruikers worden automatisch aangemaakt in de test realm. Wachtwoorden worden ingesteld via `kcadm.sh set-password`. Bestaande gebruikers worden niet overschreven.

---

### 8. Client aanmaken

Een gesimuleerde applicatieclient (`demo-app`) wordt aangemaakt als public client in de test realm. Dit simuleert een echte webapplicatie zonder dat een aparte applicatie nodig is.

De ingebouwde Keycloak account console is bereikbaar via:

```
http://{{ keycloak_hostname }}:{{ keycloak_http_port }}/realms/{{ keycloak_realm }}/account
```

---

## Variabelen

### defaults/main.yml

```yaml
keycloak_version: "26.2.5"

keycloak_user: keycloak
keycloak_group: keycloak

keycloak_install_dir: /opt
keycloak_home: /opt/keycloak

keycloak_http_port: 8080
keycloak_bind_address: 127.0.0.1

keycloak_realm: testrealm
keycloak_client_id: demo-app
```

---

## Voorbeeld group_vars

### inventories/lab/group_vars/all.yml

```yaml
keycloak_hostname: 192.168.1.11
keycloak_client_redirect_uri: "http://192.168.1.11:8080/*"

keycloak_admin_user: admin
keycloak_admin_password: Admin123!

keycloak_db_host: 192.168.1.12
keycloak_db_port: 5432
keycloak_db_name: keycloak
keycloak_db_user: keycloak
keycloak_db_password: SUPER_SECRET_PASSWORD

keycloak_users:
  - username: testuser1
    password: Test1234!
    email: testuser1@example.com
    first_name: Test
    last_name: User1
  - username: testuser2
    password: Test1234!
    email: testuser2@example.com
    first_name: Test
    last_name: User2
```

---

## Voorbeeld playbook

```yaml
---
- name: Deploy Keycloak
  hosts: proxy_keycloak

  roles:
    - keycloak
```

---

## Poorten

| Poort | Doel |
|-------|------|
| 8080  | Keycloak webinterface en authenticatie |
| 9000  | Health, metrics en management endpoints |

---

## Idempotentie

De role controleert voor elke actie of resources al bestaan:

- realm wordt enkel aangemaakt als die nog niet bestaat
- gebruikers worden enkel aangemaakt als ze nog niet bestaan
- client wordt enkel aangemaakt als die nog niet bestaat

Hierdoor is de role veilig opnieuw uitvoerbaar.

---

## Gebruik binnen het Magnum Opus-project

Keycloak vormt binnen dit project de centrale authenticatielaag.

De volgende componenten zijn geautomatiseerd opgezet:

- **testrealm**: een geïsoleerde realm voor testdoeleinden
- **testuser1 / testuser2**: gesimuleerde eindgebruikers
- **demo-app**: een gesimuleerde applicatieclient

De Keycloak admin console is bereikbaar via:

```
http://192.168.1.11:8080
```

De account console voor eindgebruikers via:

```
http://192.168.1.11:8080/realms/testrealm/account
```

---

## Waarom Keycloak?

Keycloak is een enterprise-grade open source Identity Provider die officieel ondersteund wordt door Red Hat.

Voordelen:

- centrale gebruikersbeheer
- ondersteuning voor OAuth2, OpenID Connect en SAML
- ingebouwde admin console
- sterke community en documentatie
- officieel aanbevolen voor productieomgevingen met PostgreSQL als backend

---

## Toekomstige uitbreidingen

Mogelijke uitbreidingen:

- TLS/HTTPS configuratie
- reverse proxy integratie (NGINX/HAProxy)
- DNS integratie voor hostname-gebaseerde toegang
- realm import via JSON export
- e-mail configuratie
- monitoring via metrics endpoint
- high availability setup