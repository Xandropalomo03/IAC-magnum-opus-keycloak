# keycloak

Installeert Keycloak met Java 21 op een Linux-host met `dnf`, koppelt het aan een externe PostgreSQL-database,
draait het als systemd-service en maakt daarna via `kcadm.sh` een testrealm, testgebruikers en een
publieke client aan. Terug naar de [hoofd-README](../../README.md).

## Bestanden

| Bestand | Inhoud | Gebruikt door |
|---|---|---|
| `tasks/main.yml` | Importeert `install`, `configure`, `service`, `realm` in die volgorde | `playbooks/keycloak.yml` |
| `tasks/install.yml` | Java 21, systeemgebruiker, download en uitpakken van Keycloak, symlink, firewallpoorten | `main.yml` |
| `tasks/configure.yml` | `keycloak.conf`, `kc.sh build`, bootstrap-admin in `/etc/keycloak/keycloak.env` | `main.yml` |
| `tasks/service.yml` | systemd-unit plaatsen, starten en wachten op de HTTP-poort | `main.yml` |
| `tasks/realm.yml` | Health-check, `kcadm.sh`-login, realm, gebruikers, wachtwoorden en client | `main.yml` |
| `handlers/main.yml` | `restart keycloak` | `configure.yml` |
| `templates/keycloak.conf.j2` | Databaseverbinding, HTTP-instellingen, hostname, health en metrics | `configure.yml` |
| `templates/keycloak.service.j2` | systemd-unit die `kc.sh start --optimized` draait | `service.yml` |
| `defaults/main.yml` | Standaardwaarden (zie hieronder) | de rol |

## Verloop

```mermaid
flowchart TB
    install["install.yml<br/>Java 21, gebruiker keycloak, download en uitpakken"]
    configure["configure.yml<br/>keycloak.conf, kc.sh build bij wijziging"]
    service["service.yml<br/>systemd-unit, start, wacht op poort"]
    realm["realm.yml<br/>wacht op /health/ready, kcadm.sh"]
    install --> configure --> service --> realm
    realm --> r1["realm bestaat niet: aanmaken"]
    realm --> r2["gebruiker bestaat niet: aanmaken + wachtwoord zetten"]
    realm --> r3["client bestaat niet: aanmaken"]
```

## `tasks/install.yml`

| Stap | Doel |
|---|---|
| `java-21-openjdk`, `java-21-openjdk-devel`, `tar` installeren | Runtime voor Keycloak |
| Java 8 verwijderen | Oude Java-versie mag niet de actieve zijn (fouten worden genegeerd) |
| Groep en gebruiker `keycloak` aanmaken | Systeemgebruiker zonder shell, home op `keycloak_home` |
| Archief downloaden van de Keycloak GitHub-releases | Versie uit `keycloak_version` |
| Uitpakken naar `keycloak_install_dir` | Overgeslagen als `bin/kc.sh` al bestaat |
| Symlink `keycloak_home` naar de versiemap | Vast pad ongeacht de versie |
| firewalld: `keycloak_http_port`/tcp en 9000/tcp openen | HTTP en management |

## `tasks/configure.yml`

`keycloak.conf` wordt uit de template geplaatst. Alleen als dat bestand wijzigt, draait `kc.sh build`
(nodig voor `start --optimized`) en die build meldt de handler `restart keycloak`, zodat de service aan
het einde van de play met de nieuwe build herstart. De bootstrap-admin (`keycloak_admin_user`, `keycloak_admin_password`)
komt in `/etc/keycloak/keycloak.env` met mode `0600`; de systemd-unit leest dat bestand als `EnvironmentFile`.

## `tasks/realm.yml`

Wacht tot `http://<keycloak_hostname>:9000/health/ready` 200 geeft (maximaal 30 pogingen, 10 seconden
ertussen), logt `kcadm.sh` in op de realm `master` en controleert telkens eerst of iets bestaat voordat
het wordt aangemaakt. De taken met wachtwoorden hebben `no_log: true`. Wachtwoorden van bestaande
gebruikers worden niet overschreven.

De client `keycloak_client_id` wordt aangemaakt als publieke client met `keycloak_client_redirect_uri`
als redirect URI en `*` als web origin.

## Variabelen

Standaardwaarden in `defaults/main.yml`:

| Variabele | Standaard | Doel |
|---|---|---|
| `keycloak_version` | `26.2.5` | Te downloaden versie |
| `keycloak_user` / `keycloak_group` | `keycloak` | Systeemgebruiker en -groep |
| `keycloak_install_dir` | `/opt` | Waar het archief wordt uitgepakt |
| `keycloak_home` | `/opt/keycloak` | Symlink naar de versiemap |
| `keycloak_http_port` | `8080` | HTTP-poort |
| `keycloak_bind_address` | `127.0.0.1` | Adres waarop `service.yml` wacht tot de poort open is |
| `keycloak_realm` | `testrealm` | Aan te maken realm |
| `keycloak_client_id` | `demo-app` | Aan te maken client |

Zonder standaardwaarde, dus verplicht in de inventory (in dit project in
`inventories/lab/group_vars/keycloak/main.yml`):

| Variabele | Doel |
|---|---|
| `keycloak_hostname` | `hostname` in `keycloak.conf` en adres voor health-check en `kcadm.sh` |
| `keycloak_client_redirect_uri` | Redirect URI van de client |
| `keycloak_admin_user` / `keycloak_admin_password` | Bootstrap-admin en login voor `kcadm.sh` |
| `keycloak_db_host`, `keycloak_db_port`, `keycloak_db_name`, `keycloak_db_user`, `keycloak_db_password` | JDBC-verbinding naar PostgreSQL |
| `keycloak_users` | Lijst met `username`, `password`, `email`, `first_name`, `last_name` |

## Poorten

| Poort | Doel |
|---|---|
| `keycloak_http_port` (8080) | Webinterface en authenticatie; Keycloak luistert op `0.0.0.0` |
| 9000 | Management: health en metrics |

## Uitbreiden

- Andere versie: `keycloak_version` aanpassen. Een nieuwe versie wordt naast de oude uitgepakt en de
  symlink wordt omgezet.
- Extra gebruikers: items toevoegen aan `keycloak_users`.
- Extra realm-instellingen: een stap in `realm.yml` met hetzelfde patroon (eerst `kcadm.sh get`, dan
  `create` met een `when`).

## Tests

Er zijn geen tests. De rol controleert zichzelf alleen via de health-check in `realm.yml`.

## Bekende beperkingen

- De rol heeft geen preflight-controles, in tegenstelling tot de meeste andere rollen.
- Keycloak draait alleen over HTTP (`http-enabled=true`); TLS is niet geconfigureerd.
- `keycloak_db_password` komt in platte tekst in `keycloak.conf` (mode `0644`).
- In dit project staan de wachtwoorden in `group_vars/keycloak/main.yml` en niet in de vault.

Zie ook: [postgresql](../postgresql/README.md) (de database) en [reverse_proxy](../reverse_proxy/README.md).
