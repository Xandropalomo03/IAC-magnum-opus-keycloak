# Magnum Opus – Infrastructure as Code Keycloak Platform

## Beschrijving

Dit project automatiseert de deployment van een volledige authenticatie-infrastructuur met behulp van:

- Ansible
- Keycloak
- PostgreSQL
- pfSense
- Tailscale
- AlmaLinux

Het doel van dit project was het bouwen van een modulaire, herbruikbare en uitbreidbare Infrastructure as Code omgeving waarin een enterprise-grade Identity Provider volledig automatisch kan worden gedeployed.

De infrastructuur werd opgebouwd volgens Infrastructure as Code principes waarbij:

- servers automatisch geconfigureerd worden
- netwerktoegang automatisch geregeld wordt
- authenticatie centraal beheerd wordt
- deployments reproduceerbaar blijven
- toekomstige uitbreidingen eenvoudig mogelijk zijn

---

# Projectdoelen

De belangrijkste doelstellingen van dit project waren:

- automatische deployment van Keycloak
- centrale authenticatie-infrastructuur voorzien
- veilige toegang tot interne infrastructuur realiseren
- modulaire Ansible roles ontwikkelen
- infrastructuur volledig reproduceerbaar maken
- enterprise architectuurprincipes toepassen
- uitbreidbaarheid voorzien voor toekomstige security-uitbreidingen

---

# Gebruikte Technologieën

| Technologie | Doel |
|---|---|
| Ansible | Infrastructure as Code automation |
| Keycloak | Identity Provider |
| PostgreSQL | Backend database |
| pfSense | Firewall en netwerkbeheer |
| Tailscale | Secure overlay netwerk |
| AlmaLinux 9 | Linux servers |
| systemd | Service management |
| firewalld | Linux firewall |
| GitHub | Versiebeheer |

---

# Architectuur

## Netwerkstructuur

```text
                         INTERNET
                              │
                              │
                    ┌─────────────────┐
                    │  Control Node   │
                    │  (Ansible)      │
                    └─────────────────┘
                              │
                       Tailscale VPN
                              │
                ┌────────────────────────┐
                │       pfSense          │
                │        Firewall        │
                └────────────────────────┘
                              │
                    Internal LAN Network
                              │
     ┌─────────────┬─────────────┬─────────────┐
     │             │             │             │
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│ Keycloak │ │PostgreSQL│ │ DNS + TS │ │ Future   │
│  Server  │ │ Database │ │  Router  │ │ Reverse  │
│          │ │          │ │          │ │  Proxy   │
└──────────┘ └──────────┘ └──────────┘ └──────────┘
```

---

# Belangrijke Ontwerpkeuzes

## Waarom aparte servergroepen?

De inventory werd bewust opgebouwd met logische groepen:

```yaml
proxy:
  hosts:
    proxy_keycloak:

keycloak:
  hosts:
    proxy_keycloak:
```

Hoewel proxy en Keycloak momenteel op dezelfde machine draaien, maakt deze structuur het mogelijk om later eenvoudig services te verplaatsen zonder playbooks of roles aan te passen.

Dit verhoogt:

- schaalbaarheid
- flexibiliteit
- onderhoudbaarheid
- herbruikbaarheid

---

# Waarom Tailscale?

Tijdens het ontwerp werden meerdere methodes onderzocht om veilige externe toegang mogelijk te maken:

## Onderzochte opties

### Port forwarding

Nadelen:

- permanente WAN-openingen
- verhoogd aanvalsoppervlak
- minder veilig

---

### Port knocking

Voordelen:

- verborgen SSH toegang

Nadelen:

- complex beheer
- minder schaalbaar
- moeilijker automatiseerbaar

---

### Bastion host

Voordelen:

- centrale toegangspoort

Nadelen:

- extra infrastructuur
- bijkomende hardening nodig
- extra onderhoud

---

### VPN-oplossingen

Er werd uiteindelijk gekozen voor Tailscale omdat:

- WireGuard-gebaseerd
- zeer eenvoudig beheer
- automatische NAT traversal
- veilige overlay networking
- geen permanente WAN-openingen nodig
- perfect combineerbaar met Infrastructure as Code

---

# Tailscale Bootstrap Workflow

Een belangrijk onderdeel van het project was het volledig automatiseren van Tailscale toegang.

Hiervoor werd een tijdelijke bootstrap workflow ontwikkeld.

## Workflow

1. tijdelijke pfSense port forward openen
2. Tailscale router installeren
3. control node verbinden met Tailscale
4. interne routes automatisch gebruiken
5. tijdelijke port forward verwijderen

---

# Bootstrap Playbook

```yaml
---
- name: Configure bootstrap access
  hosts: firewall

  roles:
    - pfsense_portforward

- name: Bootstrap Tailscale subnet router
  hosts: dns

  vars:
    ansible_host: "{{ hostvars['pfsense']['ansible_host'] }}"
    ansible_port: "{{ hostvars['pfsense']['pfsense_portforward_wan_port'] }}"
    ansible_user: user

  roles:
    - tailscale_router

- name: Join control node to Tailscale
  hosts: localhost

  vars:
    tailscale_args: "--accept-routes --reset"

  roles:
    - artis3n.tailscale.machine

- name: Test normal inventory connectivity
  hosts: linux

  tasks:
    - name: Test connectivity
      ansible.builtin.ping:

- name: Remove bootstrap port forward
  hosts: firewall

  vars:
    pfsense_portforward_state: absent

  roles:
    - pfsense_portforward
```

---

# Waarom deze aanpak?

Deze aanpak zorgt ervoor dat:

- de gebruiker enkel correcte inventory hosts moet invullen
- playbooks niet aangepast moeten worden
- bootstrap volledig geautomatiseerd verloopt
- geen permanente open WAN-poorten nodig zijn
- deployments veiliger verlopen

---

# Automatische Route Approval

Om manuele goedkeuring van subnet routes te vermijden werd gebruik gemaakt van Tailscale ACL configuratie.

## Access Control Configuratie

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

Hierdoor worden:

- subnet routes
- exit node configuraties

automatisch goedgekeurd.

---

# Waarom een Linux Baseline belangrijk is

De `linux_baseline` role vormt de fundering van alle Linux servers.

Deze baseline zorgt ervoor dat:

- alle servers consistent geconfigureerd zijn
- toekomstige roles op een voorspelbare omgeving kunnen rekenen
- security-basics aanwezig zijn
- troubleshooting eenvoudiger wordt
- deployments betrouwbaarder verlopen

De baseline configureert onder andere:

- basispackages
- timezone
- chrony/NTP
- firewalld
- SELinux
- updates

---

# Projectstructuur

```text
.
├── inventories
├── playbooks
├── roles
│   ├── linux_baseline
│   ├── keycloak
│   ├── postgresql
│   ├── tailscale_router
│   ├── pfsense_initialize
│   └── pfsense_portforward
├── group_vars
├── host_vars
└── README.md
```

---

# Inventory Structuur

```yaml
all:
  children:

    firewall:
      hosts:
        pfsense:
          ansible_host: 10.0.92.120

    linux:
      hosts:
        proxy_keycloak:
          ansible_host: 192.168.1.11

        database:
          ansible_host: 192.168.1.12

        dns:
          ansible_host: 192.168.1.13

    proxy:
      hosts:
        proxy_keycloak:

    keycloak:
      hosts:
        proxy_keycloak:

    databases:
      hosts:
        database:

    dns_servers:
      hosts:
        dns:
```

---

# Keycloak Deployment

De Keycloak role configureert:

- Java 21
- Keycloak installatie
- PostgreSQL verbinding
- systemd service
- optimized build
- test realm
- test users
- demo client

---

# Testomgeving

De deployment maakt automatisch volgende resources aan:

## Realm

```text
testrealm
```

---

## Gebruikers

```text
testuser1
testuser2
```

---

## Demo Client

```text
demo-app
```

---

# PostgreSQL

PostgreSQL werd gekozen omdat:

- officieel aanbevolen door Keycloak
- enterprise-grade
- stabiel
- performant
- schaalbaar

De database draait bewust apart van Keycloak voor:

- betere security
- schaalbaarheid
- eenvoudiger onderhoud

---

# Reproduceerbaarheid
# Ansible Vault Configuratie

De repository bevat een versleutelde `vault.yml`.

Deze vault kan niet gebruikt worden omdat de originele vault password niet gedeeld wordt.

Na het clonen van de repository moet een nieuwe vault aangemaakt worden.

---

## Stap 1 - Clone de repository

```bash
git clone <repository-url>
cd IAC-magnum-opus-keycloak
```

---

## Stap 2 - Verwijder de bestaande vault

```bash
rm inventories/lab/group_vars/all/vault.yml
```

---

## Stap 3 - Maak een vault password bestand

```bash
nano .vault-pass
```

Voorbeeld:

```text
MijnSterkVaultWachtwoord123!
```

Beveilig het bestand:

```bash
chmod 600 .vault-pass
```

---

## Stap 4 - Maak een nieuwe vault

```bash
ansible-vault create inventories/lab/group_vars/all/vault.yml
```

Omdat `ansible.cfg` reeds een `vault_password_file` bevat zal Ansible automatisch `.vault-pass` gebruiken.

---

## Stap 5 - Voeg volgende variabelen toe

```yaml
vault_pfsense_password: "CHANGEME"

vault_linux_password: "CHANGEME"

vault_tailscale_auth_key: "tskey-auth-xxxxxxxxxxxxxxxx"

vault_keycloak_db_password: "SUPER_SECRET_PASSWORD"

vault_keycloak_admin_password: "SUPER_SECRET_ADMIN_PASSWORD"
```

---

## Stap 6 - Vault later wijzigen

```bash
ansible-vault edit inventories/lab/group_vars/all/vault.yml
```

---

## Stap 7 - Vault bekijken

```bash
ansible-vault view inventories/lab/group_vars/all/vault.yml
```

---

# Waarom wordt de vault niet gedeeld?

De originele vault bevatte gevoelige gegevens zoals:

- pfSense administrator wachtwoorden
- Linux sudo wachtwoorden
- Tailscale authenticatiesleutels
- PostgreSQL credentials
- Keycloak administrator credentials

Deze gegevens zijn bewust niet bruikbaar gemaakt zodat de repository veilig gedeeld kan worden.

## Vereisten

### Collections installeren

```bash
ansible-galaxy collection install pfsensible.core
ansible-galaxy collection install community.postgresql
ansible-galaxy collection install ansible.posix
```

---

### Externe role installeren

```bash
ansible-galaxy role install artis3n.tailscale.machine
```

---

# Basis Deployment Volgorde

## 1. Linux baseline

```bash
ansible-playbook playbooks/linux_baseline.yml
```

---

## 2. pfSense initialisatie

```bash
ansible-playbook playbooks/pfsense_initialize.yml
```

---

## 3. Tailscale bootstrap

```bash
ansible-playbook playbooks/bootstrap_tailscale.yml
```

---

## 4. PostgreSQL deployment

```bash
ansible-playbook playbooks/postgresql.yml
```

---

## 5. Keycloak deployment

```bash
ansible-playbook playbooks/keycloak.yml
```

---

# Toekomstige Uitbreidingen

## Reverse Proxy

Geplande uitbreiding:

- NGINX
- HAProxy
- TLS termination
- hostname-based routing

---

## DNS Integratie

Geplande uitbreiding:

- interne DNS records
- automatische hostname resolutie
- split DNS

---

# Geplande DMZ Architectuur

De uiteindelijke doelarchitectuur was een volledig gescheiden DMZ netwerk.

Hiervoor was het plan om:

- een extra fysieke netwerkadapter toe te voegen
- een aparte DMZ interface op pfSense te configureren
- reverse proxies in de DMZ te plaatsen
- verkeer gecontroleerd door te sturen naar interne services

## Geplande Architectuur

```text
INTERNET
    │
    ▼
┌─────────────┐
│   pfSense   │
└─────────────┘
    │
 ┌──┴───────┐
 │          │
 ▼          ▼
DMZ       Internal LAN
 │             │
 ▼             ▼
Reverse      Keycloak
Proxy        PostgreSQL
```

---

# Waarom een DMZ?

Een DMZ zorgt voor:

- betere netwerksegmentatie
- extra beveiligingslaag
- beperking van laterale beweging
- gecontroleerde toegang tot interne services

Dit zou de infrastructuur dichter bij een echte enterprise omgeving brengen.

---

# Wat werd uiteindelijk gerealiseerd?

Volledig werkende:

- Keycloak deployment
- PostgreSQL backend
- Tailscale infrastructuur
- pfSense automation
- Linux baseline automation
- test realm deployment
- test users
- demo application client

Alles werd succesvol getest via browser login.

---

# Belangrijke Leerpunten

Tijdens dit project werden belangrijke inzichten opgedaan rond:

- Infrastructure as Code
- netwerksegmentatie
- security architectuur
- identity management
- automation design
- role modulariteit
- idempotentie
- veilige remote access

---


# Auteur

Xandro Palomo Fernandez
Magnum Opus – Infrastructure as Code Keycloak Platform

Ontwikkeld als eindproject rond:

- automation
- security
- identity management
- Infrastructure as Code
