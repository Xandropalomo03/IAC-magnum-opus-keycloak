# pfSense Initialize Role

## Beschrijving

Deze Ansible role initialiseert een pfSense firewall voor gebruik binnen een Infrastructure as Code omgeving.

De role configureert basisinstellingen van pfSense en installeert essentiële packages die gebruikt worden binnen het project. Daarnaast ondersteunt de role het automatisch aanmaken van pfSense aliases voor interne services.

De role werd ontworpen met herbruikbaarheid en uitbreidbaarheid in gedachten zodat ze later eenvoudig uitgebreid kan worden met firewall rules, NAT-configuratie, VPN's of andere netwerkfunctionaliteiten.

---

# Functionaliteiten

Deze role configureert:

- Hostname
- Domeinnaam
- DNS servers
- Timezone
- pfSense packages
- Host aliases

---

# Vereisten

## Ansible Collection

Installeer de vereiste collectie:

```bash
ansible-galaxy collection install pfsensible.core
```

Of via `requirements.yml`:

```yaml
collections:
  - name: pfsensible.core
```

Daarna:

```bash
ansible-galaxy install -r requirements.yml
```

---

# Vereiste pfSense configuratie

De pfSense firewall moet:

- SSH toegang hebben ingeschakeld
- Bereikbaar zijn vanaf de Ansible control node
- Python beschikbaar hebben op:

```text
/usr/local/bin/python3.11
```

---

# Inventory configuratie

## hosts.yml

```yaml
all:
  children:

    firewall:
      hosts:
        pfsense:
          ansible_host: 10.0.92.120
```

---

## group_vars/firewall.yml

```yaml
ansible_user: admin
ansible_port: 22

ansible_become: false

ansible_python_interpreter: /usr/local/bin/python3.11
```

---

# Variabelen

## defaults/main.yml

```yaml
pfsense_hostname: pfsense
pfsense_domain: lab.local

pfsense_dns_servers:
  - 1.1.1.1
  - 9.9.9.9

pfsense_timezone: Europe/Brussels

pfsense_packages:
  - pfSense-pkg-pfBlockerNG-devel
  - pfSense-pkg-System_Patches
  - pfSense-pkg-acme
  - ntopng
  - suricata
  - iperf

pfsense_host_aliases: []
```

---

# Voorbeeld aliases

Deze kunnen ingesteld worden in:

```text
inventories/lab/group_vars/firewall.yml
```

Voorbeeld:

```yaml
pfsense_host_aliases:
  - name: srv_proxy
    address: 192.168.1.11
    description: Reverse proxy server

  - name: srv_keycloak
    address: 192.168.1.11
    description: Keycloak authentication server

  - name: srv_database
    address: 192.168.1.12
    description: PostgreSQL database server

  - name: srv_dns
    address: 192.168.1.13
    description: Internal DNS server
```

---

# Gebruik

## Playbook

```yaml
- name: Initialize pfSense
  hosts: firewall
  roles:
    - pfsense_initialize
```

---

# Uitvoeren

```bash
ansible-playbook playbooks/pfsense_initialize.yml
```

---

# Idempotentie

De role werd ontworpen om idempotent te werken.

Bij meerdere uitvoeringen zullen reeds toegepaste configuraties niet opnieuw gewijzigd worden.

Voor sommige `pfsensible.core` modules werd `changed_when: false` gebruikt omdat bepaalde modules wijzigingen rapporteren terwijl de configuratie reeds correct is toegepast.

---

# Toekomstige uitbreidingen

Deze role vormt de basis voor verdere automatisatie zoals:

- Firewall rules
- NAT / Port forwarding
- Reverse proxy configuratie
- VPN configuratie
- IDS/IPS tuning
- VLAN configuratie
- DNS resolver configuratie
- Logging / SIEM integratie
- High availability

---

# Structuur

```text
roles/
└── pfsense_initialize
    ├── defaults
    │   └── main.yml
    ├── tasks
    │   ├── aliases.yml
    │   ├── main.yml
    │   ├── packages.yml
    │   └── setup.yml
    └── README.md
```

---

# Auteur

Bachelor Cybersecurity & Cloud — Infrastructure as Code Magnum Opus