# postgresql

Installeert PostgreSQL uit de distributie-repository, initialiseert de cluster, stelt in op welke adressen
en voor welke netwerken de server bereikbaar is, en maakt databases en gebruikers aan. In dit project is
het de backend voor [Keycloak](../keycloak/README.md). Terug naar de [hoofd-README](../../README.md).

## Bestanden

| Bestand | Inhoud | Gebruikt door |
|---|---|---|
| `tasks/main.yml` | Importeert `preflight`, `install`, `configure`, `validate`, `database` | `playbooks/postgresql.yml` |
| `tasks/preflight.yml` | Controleert type en vorm van alle variabelen | `main.yml` |
| `tasks/install.yml` | Pakketten, `postgresql-setup --initdb` als `PG_VERSION` ontbreekt, service starten | `main.yml` |
| `tasks/configure.yml` | `listen_addresses` en `port` in `postgresql.conf`, beheerd blok in `pg_hba.conf` | `main.yml` |
| `tasks/validate.yml` | Wacht tot de poort open is op `127.0.0.1` en op de overige listen-adressen | `main.yml` |
| `tasks/database.yml` | Databases, gebruikers en `ALL`-rechten op hun database | `main.yml` |
| `handlers/main.yml` | `restart postgresql` en `reload postgresql` | `configure.yml` |
| `defaults/main.yml` | Standaardwaarden (zie hieronder) | de rol |

## Verloop

```mermaid
flowchart LR
    preflight --> install --> configure --> validate --> database
    configure -.->|notify| restart["handler: restart postgresql"]
```

## `tasks/configure.yml`

| Stap | Doel |
|---|---|
| `listen_addresses` zetten | Waarden uit `postgresql_listen_addresses`, kommagescheiden |
| `port` zetten | Waarde uit `postgresql_port` |
| Blok in `pg_hba.conf` | Per netwerk in `postgresql_allowed_networks` een regel `host all all <netwerk> md5` |
| Handlers direct uitvoeren | Zodat de herstart gebeurt vóór de validatie |

## `tasks/database.yml`

| Module | Doel |
|---|---|
| `community.postgresql.postgresql_db` | Database per item in `postgresql_databases`, met `postgresql_encoding` en `postgresql_locale` |
| `community.postgresql.postgresql_user` | Gebruiker per item in `postgresql_users` |
| `community.postgresql.postgresql_privs` | `ALL` op de database uit `item.database` |

## Variabelen

| Variabele | Standaard | Doel |
|---|---|---|
| `postgresql_version` | `15` | Wordt alleen in de preflight gecontroleerd; de geïnstalleerde versie is die van de repository |
| `postgresql_service_name` | `postgresql` | Naam van de systemd-service |
| `postgresql_listen_addresses` | `["127.0.0.1"]` | Lijst, niet leeg |
| `postgresql_port` | `5432` | TCP-poort |
| `postgresql_allowed_networks` | `[]` | Netwerken die met `md5` mogen verbinden |
| `postgresql_databases` | `[]` | Items met `name` |
| `postgresql_users` | `[]` | Items met `name`, `password`, `database` |
| `postgresql_encoding` | `UTF8` | Encoding van nieuwe databases |
| `postgresql_locale` | `en_US.UTF-8` | `lc_collate` en `lc_ctype` |

In dit project staan de waarden in `inventories/lab/group_vars/databases/main.yml`. Het wachtwoord van de
gebruiker `keycloak` komt uit de vault-variabele `vault_keycloak_db_password`.

## Uitbreiden

Een extra database met eigen gebruiker is een extra item in `postgresql_databases` en `postgresql_users`.
Een extra netwerk dat mag verbinden is een extra item in `postgresql_allowed_networks`.

## Tests

Er zijn geen tests. `preflight.yml` valideert de invoer en `validate.yml` controleert of de server luistert.

## Bekende beperkingen

- `pg_hba.conf`-regels gelden voor alle databases en alle gebruikers per toegelaten netwerk.
- De paden onder `/var/lib/pgsql/data` zijn vast; dat werkt alleen met de standaardinstallatie van de distributie.
- `postgresql_version` heeft geen invloed op wat er geïnstalleerd wordt.
- De firewallpoort wordt niet door deze rol geopend, maar door [linux_baseline](../linux_baseline/README.md)
  via `linux_baseline_firewall_services` in `inventories/lab/host_vars/database.yml`.
