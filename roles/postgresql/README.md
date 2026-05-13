# PostgreSQL Role

## Beschrijving

De `postgresql` role installeert en configureert een PostgreSQL database server voor het Magnum Opus-project.

De role voorziet:

- installatie van PostgreSQL
- initialisatie van de database
- configuratie van netwerktoegang
- configuratie van authenticatie
- aanmaken van databases
- aanmaken van databasegebruikers
- toekennen van rechten

Binnen dit project wordt PostgreSQL gebruikt als backend database voor Keycloak.

De role is herbruikbaar gemaakt via variabelen zodat meerdere databases en gebruikers eenvoudig beheerd kunnen worden.

---

# Structuur

```text
roles/postgresql/
├── defaults
│   └── main.yml
├── handlers
│   └── main.yml
├── README.md
└── tasks
    ├── configure.yml
    ├── databases.yml
    ├── install.yml
    └── main.yml
```

---

# Functionaliteit

## 1. Installatie van PostgreSQL

De role installeert PostgreSQL en de benodigde Python libraries voor Ansible modules.

Voor AlmaLinux/RHEL systemen worden onder andere volgende pakketten geïnstalleerd:

- postgresql-server
- postgresql
- python3-psycopg2

De role initialiseert daarna automatisch de databasecluster indien PostgreSQL nog niet geconfigureerd is.

---

## 2. PostgreSQL service beheer

De role:

- activeert PostgreSQL bij boot
- start de service automatisch

Dit gebeurt via systemd.

---

## 3. Configuratie van listen addresses

De role configureert PostgreSQL zodat verbindingen van andere servers mogelijk zijn.

Bijvoorbeeld:

```yaml id="w8uwje"
postgresql_listen_addresses: "*"
```

Dit is noodzakelijk zodat de Keycloak server verbinding kan maken met de database server.

---

## 4. Configuratie van PostgreSQL poort

Standaard gebruikt PostgreSQL:

```yaml id="pvcb6w"
postgresql_port: 5432
```

Deze poort kan aangepast worden via variabelen.

---

## 5. Configuratie van pg_hba.conf

De role configureert toegangsregels via `pg_hba.conf`.

Voorbeeld:

```yaml id="khm1wj"
postgresql_pg_hba:
  - type: host
    database: keycloak
    user: keycloak
    address: 192.168.1.11/32
    method: md5
```

Dit laat enkel de Keycloak server toe om verbinding te maken met de Keycloak database.

---

## 6. Aanmaken van databases

De role maakt automatisch databases aan via:

```yaml id="myojzt"
postgresql_databases:
```

Voorbeeld:

```yaml id="ew1n18"
postgresql_databases:
  - name: keycloak
```

---

## 7. Aanmaken van databasegebruikers

Databasegebruikers worden beheerd via:

```yaml id="r6k7x6"
postgresql_users:
```

Voorbeeld:

```yaml id="6y2i5m"
postgresql_users:
  - name: keycloak
    password: "{{ vault_postgresql_keycloak_password }}"
    database: keycloak
```

---

## 8. Toekennen van rechten

De role kent automatisch rechten toe zodat gebruikers toegang krijgen tot hun database.

Voorbeeld:

- CONNECT
- TEMP
- CREATE

---

# Variabelen

## defaults/main.yml

```yaml id="17izgw"
postgresql_version: 13

postgresql_listen_addresses: "*"

postgresql_port: 5432

postgresql_databases: []

postgresql_users: []

postgresql_pg_hba:
  - type: local
    database: all
    user: all
    method: peer

  - type: host
    database: all
    user: all
    address: 127.0.0.1/32
    method: md5

  - type: host
    database: all
    user: all
    address: ::1/128
    method: md5
```

---

# Voorbeeld group_vars

## inventories/lab/group_vars/databases.yml

```yaml id="wz9wx7"
postgresql_databases:
  - name: keycloak

postgresql_users:
  - name: keycloak
    password: "{{ vault_postgresql_keycloak_password }}"
    database: keycloak

postgresql_pg_hba:
  - type: local
    database: all
    user: all
    method: peer

  - type: host
    database: keycloak
    user: keycloak
    address: 192.168.1.11/32
    method: md5
```

---

# Vault variabelen

## inventories/lab/group_vars/all/vault.yml

```yaml id="wl3qqd"
vault_postgresql_keycloak_password: "SUPER_SECRET_PASSWORD"
```

---

# Voorbeeld playbook

```yaml id="v85v83"
---
- name: Deploy PostgreSQL
  hosts: databases

  roles:
    - postgresql
```

---

# Handlers

## handlers/main.yml

De role bevat handlers voor het herstarten van PostgreSQL wanneer configuratiebestanden wijzigen.

Voorbeeld:

```yaml id="31s0ii"
- name: restart postgresql
  ansible.builtin.systemd:
    name: postgresql
    state: restarted
```

---

# Idempotentie

De role gebruikt zoveel mogelijk native Ansible modules:

- ansible.builtin.dnf
- ansible.builtin.systemd
- community.postgresql.postgresql_db
- community.postgresql.postgresql_user
- community.postgresql.postgresql_privs
- ansible.builtin.lineinfile

Hierdoor blijft de deployment:

- reproduceerbaar
- veilig opnieuw uitvoerbaar
- consistent
- geschikt voor Infrastructure as Code

---

# Gebruik binnen het Magnum Opus-project

Binnen dit project vormt PostgreSQL de backend database voor Keycloak.

De database zal gebruikt worden voor:

- gebruikersaccounts
- realms
- groepen
- clients
- tokens
- configuratiegegevens

Door PostgreSQL apart te draaien van de Keycloak server ontstaat een betere scheiding van verantwoordelijkheden.

Voordelen:

- schaalbaarheid
- betere security
- eenvoudiger onderhoud
- eenvoudiger backups
- realistischer enterprise design

---

# Waarom PostgreSQL?

Keycloak raadt PostgreSQL officieel aan voor productieomgevingen.

Voordelen:

- stabiel
- performant
- enterprise-grade
- goede integratie met Keycloak
- sterke community ondersteuning

---

# Toekomstige uitbreidingen

Mogelijke uitbreidingen:

- TLS voor PostgreSQL
- automatische backups
- replication
- high availability
- pgBouncer
- monitoring/exporters
- database tuning
- schema migrations

---