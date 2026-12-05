<h1 align="center">Magnum Opus: Keycloak Infrastructure as Code</h1>

<p align="center">
  Ansible-project dat een Keycloak-identity provider met een aparte PostgreSQL-database uitrolt in een lab achter pfSense,
  <br />
  bereikbaar voor de Ansible control node via een Tailscale subnet router in plaats van open WAN-poorten.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Ansible-IaC-EE0000.svg" alt="Ansible" />
  <img src="https://img.shields.io/badge/Keycloak-26.2.5-4d4d4d.svg" alt="Keycloak 26.2.5" />
</p>

---

## Waarom dit project

Een identity provider zoals Keycloak met de hand opzetten betekent: Java installeren, Keycloak downloaden,
een database klaarzetten, `keycloak.conf` schrijven, een systemd-service maken, firewallregels openen en
daarna in de admin console een realm, gebruikers en een client aanklikken. Daar komt in dit lab nog bij
dat de servers achter een pfSense-firewall staan en van buitenaf niet bereikbaar zijn. Elke herinstallatie
is opnieuw hetzelfde handwerk, en een vergeten stap valt pas op als iets niet werkt.

Dit project legt die stappen vast als Ansible-rollen en playbooks. Elke rol doet één ding (firewall,
basisconfiguratie, database, Keycloak, ...) en wordt via variabelen in de inventory ingesteld. Voor de
toegang tot het interne netwerk gebruikt het een tijdelijke bootstrap: een port forward op pfSense wordt
geopend, een interne server wordt Tailscale subnet router, de control node komt in hetzelfde tailnet en
daarna wordt de port forward weer verwijderd.

Voor die externe toegang zijn deze opties overwogen:

| Optie | Nadeel volgens het ontwerp | Gekozen |
|---|---|---|
| Permanente port forwarding | Blijvende WAN-opening, groter aanvalsoppervlak | Nee (alleen tijdelijk tijdens de bootstrap) |
| Port knocking | Complex beheer, moeilijk te automatiseren | Nee |
| Bastion host | Extra server om te onderhouden en te hardenen | Nee |
| Tailscale (WireGuard-gebaseerd) | Vereist een Tailscale-account en auth key | Ja |

Het project is gebouwd als Magnum Opus, een eindproject rond automatisering, security, identity management
en Infrastructure as Code.

## Projectdoelen

- Keycloak automatisch uitrollen.
- Een centrale authenticatie-infrastructuur voorzien.
- Veilige toegang tot de interne infrastructuur realiseren, zonder permanente WAN-openingen.
- Modulaire, herbruikbare Ansible-rollen ontwikkelen die via variabelen worden ingesteld.
- De infrastructuur reproduceerbaar maken.
- Enterprise-architectuurprincipes toepassen, zoals een aparte databaseserver en logische inventory-groepen.
- Ruimte laten voor latere security-uitbreidingen.

## Onderdelen

| Rol | Wat het doet | Playbook |
|---|---|---|
| [`pfsense_initialize`](roles/pfsense_initialize/README.md) | Hostname, domein, DNS-servers, tijdzone, packages, host-aliassen en DNS resolver op pfSense | `playbooks/pfsense_initialize.yml` |
| [`pfsense_portforward`](roles/pfsense_portforward/README.md) | Eén NAT port forward (met gekoppelde pass-regel) aanmaken of verwijderen | `playbooks/pfsense_portforward.yml` |
| [`tailscale_router`](roles/tailscale_router/README.md) | IP forwarding aanzetten en Tailscale installeren via `artis3n.tailscale.machine` | `playbooks/tailscale_router.yml` |
| [`linux_baseline`](roles/linux_baseline/README.md) | Basispakketten, optionele updates, tijdzone, chrony, SELinux en firewalld | `playbooks/linux_baseline.yml` |
| [`postgresql`](roles/postgresql/README.md) | PostgreSQL installeren, netwerktoegang instellen, databases en gebruikers aanmaken | `playbooks/postgresql.yml` |
| [`keycloak`](roles/keycloak/README.md) | Java 21 en Keycloak installeren, configureren als systemd-service, testrealm, testgebruikers en `demo-app`-client aanmaken | `playbooks/keycloak.yml` |
| [`reverse_proxy`](roles/reverse_proxy/README.md) | Nginx als reverse proxy met virtual hosts uit de inventory | `playbooks/reverse_proxy.yml` |
| [`dns`](roles/dns/README.md) | BIND-DNS-server met één zone en records uit de inventory | `playbooks/dns.yml` |

`reverse_proxy` en `dns` zijn wel aanwezig, maar staan in `playbooks/totaal.yml` uitgecommentarieerd.

## Hoe het werkt

```mermaid
graph TB
    subgraph wan ["Buiten: internet / WAN"]
        control(["Ansible control node<br/>ansible.cfg, inventories/lab"])
        tailnet(("Tailscale tailnet"))
    end

    pfsense["pfSense: enige rand naar buiten<br/>pfsense_initialize, pfsense_portforward"]

    subgraph lab ["Intern netwerk achter pfSense: 192.168.1.0/24"]
        direction TB
        dns["dns (192.168.1.13)<br/>tailscale_router, linux_baseline"]
        kc["proxy_keycloak (192.168.1.11)<br/>linux_baseline, keycloak"]
        db[("database (192.168.1.12)<br/>linux_baseline, postgresql")]
    end

    control -->|"SSH (pfsensible.core)"| pfsense
    control -.->|"bootstrap: SSH via WAN-poort 2222"| pfsense
    pfsense -.->|"tijdelijke port forward naar :22"| dns
    pfsense ---|"LAN"| lab
    control -->|"lid met --accept-routes"| tailnet
    dns -->|"adverteert 192.168.1.0/24 (uitgaand via pfSense)"| tailnet
    tailnet -->|"SSH naar interne hosts via subnet router"| dns
    dns --> kc
    dns --> db
    kc -->|"JDBC :5432"| db

    classDef ctrl fill:#1f6feb,stroke:#0b3d91,color:#fff
    classDef net fill:#8250df,stroke:#4c2889,color:#fff
    classDef fw fill:#cf222e,stroke:#82071e,color:#fff
    classDef host fill:#2da44e,stroke:#116329,color:#fff
    classDef data fill:#bf8700,stroke:#7d4e00,color:#fff
    class control ctrl
    class tailnet net
    class pfsense fw
    class dns,kc host
    class db data
```

`playbooks/totaal.yml` voert alles in deze volgorde uit:

1. **pfSense initialiseren** (`pfsense_initialize`).
2. **Tijdelijke port forward openen** (`pfsense_portforward`): WAN-poort 2222 naar poort 22 van de host `dns`.
3. **Subnet router opzetten** (`tailscale_router` op `dns`): de verbinding loopt via het WAN-adres van pfSense en poort 2222. De router adverteert `192.168.1.0/24` en zichzelf als exit node.
4. **Control node in het tailnet** (`artis3n.tailscale.machine` op `localhost` met `--accept-routes`).
5. **Connectiviteit testen** met `ansible.builtin.ping` naar alle hosts in `linux`, nu via de normale inventory-adressen.
6. **Port forward verwijderen** (`pfsense_portforward` met `pfsense_portforward_state: absent`).
7. **Linux baseline**, **PostgreSQL** en **Keycloak** uitrollen.

Keycloak en de reverse proxy draaien op dezelfde host (`proxy_keycloak`), maar zitten in aparte
inventory-groepen (`keycloak` en `proxy`). Zo kan een dienst later naar een andere host verhuizen door
alleen `inventories/lab/hosts.yml` aan te passen.

### Automatische route-goedkeuring in Tailscale

Om de geadverteerde route en de exit node niet manueel te moeten goedkeuren, gebruikt het ontwerp
`autoApprovers` in de Tailscale-ACL voor `tag:router`. Die ACL staat niet in deze repo; ze wordt in de
Tailscale-beheeromgeving ingesteld:

```json
{
  "tagOwners": {
    "tag:router": ["autogroup:admin"]
  },
  "autoApprovers": {
    "routes": {
      "192.168.1.0/24": ["tag:router"]
    },
    "exitNode": ["tag:router"]
  }
}
```

## Status

Werkend en via `playbooks/totaal.yml` uitgerold:

- pfSense-automatisering (initialisatie en de tijdelijke port forward);
- de Tailscale-infrastructuur (subnet router en control node in het tailnet);
- de Linux baseline;
- de PostgreSQL-backend;
- de Keycloak-deployment met testrealm, testgebruikers en de client `demo-app`, getest met een login in de browser.

Aanwezig maar nog niet in `totaal.yml` opgenomen: de rollen [`reverse_proxy`](roles/reverse_proxy/README.md)
(Nginx, alleen HTTP) en [`dns`](roles/dns/README.md) (BIND met de zone `lab.local`).

### Gepland

- **Reverse proxy afwerken:** TLS-terminatie en routering op hostnaam voor Keycloak (de vhost
  `auth.lab.local` staat al in `inventories/lab/group_vars/proxy/main.yml`).
- **DNS-integratie:** interne records en hostnaamresolutie in gebruik nemen en split DNS.
- **DMZ:** een volledig gescheiden DMZ-netwerk. Het plan is een extra fysieke netwerkadapter, een aparte
  DMZ-interface op pfSense, de reverse proxy in de DMZ en gecontroleerd doorsturen naar de interne diensten.
  Dat geeft betere netwerksegmentatie, een extra beveiligingslaag, minder laterale beweging en
  gecontroleerde toegang tot interne diensten.

```mermaid
graph TB
    internet(["Internet"])
    pfsense["pfSense"]
    subgraph dmz ["DMZ (gepland)"]
        proxy["Reverse proxy"]
    end
    subgraph lan ["Intern LAN"]
        kc["Keycloak"]
        db[("PostgreSQL")]
    end
    internet --> pfsense
    pfsense --> proxy
    pfsense --> lan
    proxy -->|"gecontroleerd doorsturen"| kc
    kc --> db

    classDef fw fill:#cf222e,stroke:#82071e,color:#fff
    classDef host fill:#2da44e,stroke:#116329,color:#fff
    classDef data fill:#bf8700,stroke:#7d4e00,color:#fff
    classDef ext fill:#1f6feb,stroke:#0b3d91,color:#fff
    class internet ext
    class pfsense fw
    class proxy,kc host
    class db data
```

### Leerpunten

Het project leverde inzichten op rond Infrastructure as Code, netwerksegmentatie, security-architectuur,
identity management, het ontwerp van automatisering, modulaire rollen, idempotentie en veilige remote toegang.

## Tech stack

| Laag | Technologie |
|---|---|
| Automatisering | Ansible (playbooks, rollen, Ansible Vault) |
| Collections | `ansible.posix`, `community.general`, `community.postgresql`, `pfsensible.core`, `artis3n.tailscale` (zie `requirements.yml`) |
| Firewall | pfSense (beheerd via `pfsensible.core`) |
| Remote toegang | Tailscale (subnet router en exit node) |
| Servers | Linux met `dnf`, firewalld, SELinux, chrony en systemd (de documentatie noemt AlmaLinux 9) |
| Identity provider | Keycloak 26.2.5 op Java 21 (OpenJDK) |
| Database | PostgreSQL (`postgresql-server` uit de distributie-repository) |
| Optioneel | Nginx (reverse proxy), BIND (DNS) |

## Gebruiken

### Vereisten

- Een Ansible control node met SSH-toegang. De inventory verwacht de sleutel `~/.ssh/id_ed25519_iac`
  (zie `inventories/lab/group_vars/all/all.yml`).
- Een pfSense-firewall met SSH ingeschakeld en Python op `/usr/local/bin/python3.11`
  (zie `inventories/lab/group_vars/firewall/main.yml`).
- Linux-servers met de gebruiker `user` en sudo-rechten (zie `inventories/lab/group_vars/linux/main.yml`).
- Een Tailscale-account met een auth key en de ACL hierboven.

De IP-adressen in [`inventories/lab/hosts.yml`](inventories/lab/hosts.yml) en de group_vars zijn die van het
eigen lab; pas ze aan aan de eigen omgeving.

### Collections installeren

```bash
ansible-galaxy collection install -r requirements.yml
```

`ansible.cfg` zet `collections_paths = collections`, dus de collections komen in een lokale map `collections/`.

### Ansible Vault instellen

`inventories/lab/group_vars/all/vault.yml` is versleuteld met het vault-wachtwoord van de auteur en is dus
niet bruikbaar voor anderen. `ansible.cfg` leest het vault-wachtwoord uit `./.vault-pass`; dat bestand staat
in `.gitignore`.

```bash
rm inventories/lab/group_vars/all/vault.yml
# zet een eigen vault-wachtwoord in .vault-pass
chmod 600 .vault-pass
ansible-vault create inventories/lab/group_vars/all/vault.yml
```

De inventory verwijst naar deze vault-variabelen:

| Variabele | Gebruikt in |
|---|---|
| `vault_linux_password` | `group_vars/linux/main.yml`, `host_vars/localhost.yml` (sudo-wachtwoord) |
| `vault_tailscale_auth_key` | `group_vars/linux/main.yml`, `host_vars/localhost.yml` |
| `vault_keycloak_db_password` | `group_vars/databases/main.yml` (wachtwoord van de databasegebruiker `keycloak`) |

Achteraf aanpassen of bekijken gaat met `ansible-vault edit` en `ansible-vault view` op hetzelfde bestand.

De Keycloak-wachtwoorden (admin, database, testgebruikers) staan niet in de vault maar in
`inventories/lab/group_vars/keycloak/main.yml`. Zie [Bekende beperkingen](#bekende-beperkingen).

### Uitrollen

Alles in één keer, inclusief de Tailscale-bootstrap:

```bash
ansible-playbook playbooks/totaal.yml
```

Of per onderdeel:

```bash
ansible-playbook playbooks/pfsense_initialize.yml
ansible-playbook playbooks/tailscale_router.yml   # port forward, subnet router, control node, port forward weg
ansible-playbook playbooks/linux_baseline.yml
ansible-playbook playbooks/postgresql.yml
ansible-playbook playbooks/keycloak.yml
```

`playbooks/pfsense_portforward.yml` draait `pfsense_initialize` en zet daarna de port forward, zonder de
rest van de bootstrap.

### Resultaat

Na `playbooks/keycloak.yml` draait Keycloak op poort 8080 van `proxy_keycloak` (management en health op
poort 9000), met:

- de realm `testrealm`;
- de gebruikers uit `keycloak_users` (in het lab `testuser1` en `testuser2`);
- de publieke client `demo-app`.

De account console voor eindgebruikers staat op `http://<keycloak_hostname>:8080/realms/testrealm/account`.

## Projectstructuur

```text
.
├── ansible.cfg              inventory, roles_path, vault-wachtwoordbestand, privilege escalation
├── requirements.yml         benodigde Ansible collections
├── inventories/lab/
│   ├── hosts.yml            hosts en groepen
│   ├── group_vars/          variabelen per groep (all, databases, dns_servers, firewall, keycloak, linux, proxy)
│   └── host_vars/           variabelen per host (vooral firewalld-services)
├── playbooks/               één playbook per rol, plus totaal.yml
└── roles/                   acht rollen, elk met een eigen README
```

## Bekende beperkingen

- Er zijn geen tests, linting of CI-workflows.
- `inventories/lab/group_vars/keycloak/main.yml` bevat het Keycloak-admin-wachtwoord, het
  databasewachtwoord en de wachtwoorden van de testgebruikers in platte tekst. Het databasewachtwoord
  daar moet overeenkomen met `vault_keycloak_db_password`, anders kan Keycloak niet verbinden.
- De zone-template van de `dns`-rol bevat een vast IP-adres en een vast serienummer.
- Keycloak draait over HTTP; TLS en de reverse proxy voor Keycloak zijn nog niet ingeschakeld (zie [Gepland](#gepland)).

## Documentatie

| Document | Inhoud |
|---|---|
| [roles/pfsense_initialize/README.md](roles/pfsense_initialize/README.md) | Basisinstellingen, packages, aliassen en DNS resolver op pfSense |
| [roles/pfsense_portforward/README.md](roles/pfsense_portforward/README.md) | Tijdelijke NAT port forward voor de bootstrap |
| [roles/tailscale_router/README.md](roles/tailscale_router/README.md) | IP forwarding en Tailscale subnet router |
| [roles/linux_baseline/README.md](roles/linux_baseline/README.md) | Gemeenschappelijke basisconfiguratie van de Linux-servers |
| [roles/postgresql/README.md](roles/postgresql/README.md) | PostgreSQL-server, netwerktoegang, databases en gebruikers |
| [roles/keycloak/README.md](roles/keycloak/README.md) | Keycloak-installatie, configuratie, service en testrealm |
| [roles/reverse_proxy/README.md](roles/reverse_proxy/README.md) | Nginx reverse proxy met virtual hosts |
| [roles/dns/README.md](roles/dns/README.md) | BIND-DNS-server met één zone |
