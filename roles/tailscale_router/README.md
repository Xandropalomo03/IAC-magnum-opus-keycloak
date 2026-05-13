# Tailscale Router Role

## Beschrijving

De `tailscale_router` role configureert een Linux-host als een Tailscale subnet router.

Deze role werd ontwikkeld voor een Infrastructure as Code omgeving waarbij een machine:

- verbinding maakt met een Tailscale tailnet
- interne subnet routes adverteert
- optioneel functioneert als exit node
- verkeer doorstuurt tussen Tailscale en het interne netwerk

De role activeert de vereiste kernel IP forwarding instellingen en gebruikt de externe Ansible role:

- `artis3n.tailscale.machine`

voor de installatie en configuratie van Tailscale zelf.

Deze role werd gebouwd voor het Magnum Opus Keycloak project.

---

# Functionaliteiten

- Activeert IPv4 forwarding
- Activeert IPv6 forwarding
- Installeert en configureert Tailscale
- Ondersteunt subnet route advertisement
- Ondersteunt Tailscale exit nodes
- Herbruikbaar voor meerdere Linux-hosts
- Ontworpen voor volledige automatisatie

---

# Vereisten

## Vereiste Ansible collections

Installeer eerst de nodige collections:

```bash
ansible-galaxy collection install artis3n.tailscale
ansible-galaxy collection install ansible.posix
```

---

# Role structuur

```text
roles/tailscale_router/
├── defaults
│   └── main.yml
├── meta
│   └── main.yml
├── README.md
└── tasks
    ├── forwarding.yml
    ├── main.yml
    └── tailscale.yml
```

---

# Variabelen

## defaults/main.yml

```yaml
---
tailscale_router_enable_ipv4_forwarding: true

tailscale_router_enable_ipv6_forwarding: true

tailscale_router_manage_tailscale: true
```

Deze defaults zorgen ervoor dat:

- IPv4 forwarding standaard actief is
- IPv6 forwarding standaard actief is
- Tailscale standaard beheerd wordt door de role

Deze waarden kunnen overschreven worden via inventory variables.

---

# Belangrijke inventory variabelen

De volgende variabelen worden buiten de role gedefinieerd, meestal in:

- `group_vars`
- `host_vars`

## Voorbeeld

```yaml
tailscale_authkey: "{{ vault_tailscale_auth_key }}"

tailscale_tags:
  - router

tailscale_args: >-
  --reset
  --advertise-routes=192.168.1.0/24
  --advertise-exit-node
```

---

# Voorbeeld inventory configuratie

## group_vars/linux.yml

```yaml
ansible_user: user

ansible_become: true
ansible_become_method: sudo
ansible_become_password: "{{ vault_linux_password }}"

ansible_ssh_private_key_file: ~/.ssh/id_ed25519_iac

tailscale_authkey: "{{ vault_tailscale_auth_key }}"

tailscale_tags:
  - router

tailscale_args: >-
  --reset
  --advertise-routes=192.168.1.0/24
  --advertise-exit-node
```

---

# Voorbeeld playbook

```yaml
---
- name: Bootstrap Tailscale subnet router
  hosts: dns

  vars:
    ansible_host: "{{ hostvars['pfsense']['ansible_host'] }}"
    ansible_port: "{{ hostvars['pfsense']['pfsense_portforward_wan_port'] }}"
    ansible_user: user

  roles:
    - tailscale_router
```

---

# Wat doet deze role?

## 1. Kernel IP forwarding activeren

De role activeert volgende kernel parameters:

```text
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
```

Dit laat de Linux-host verkeer doorsturen tussen:

- het Tailscale netwerk
- het interne LAN netwerk

Zonder forwarding zullen:

- subnet routes
- exit node functionaliteit

niet werken.

---

## 2. Installatie en configuratie van Tailscale

De role gebruikt:

```yaml
artis3n.tailscale.machine
```

Deze externe role verzorgt:

- installatie van Tailscale
- service management
- authenticatie
- verbinding met de tailnet
- route advertisement

---

## 3. Adverteren van interne subnet routes

Voorbeeld:

```yaml
--advertise-routes=192.168.1.0/24
```

Hierdoor kunnen andere Tailscale clients toegang krijgen tot interne infrastructuur via deze router.

Voorbeelden van bereikbare hosts:

- PostgreSQL server
- Reverse proxy server
- DNS server
- Keycloak server

---

## 4. Exit node functionaliteit

Voorbeeld:

```yaml
--advertise-exit-node
```

Hierdoor kunnen externe Tailscale clients al hun internetverkeer via deze router sturen.

---

# Gebruik binnen Magnum Opus

Deze role wordt gebruikt om:

- veilige infrastructuurtoegang op te zetten
- manuele SSH port forwarding te vermijden
- veilige toegang tot interne services te voorzien
- Infrastructure as Code workflows volledig te automatiseren

De DNS server functioneert momenteel als:

- interne DNS server
- Tailscale subnet router
- bootstrap gateway voor infrastructuurtoegang

De architectuur van deze role laat toe om deze functionaliteit later eenvoudig naar een andere host te verplaatsen zonder playbooks aan te passen.

---

# Ontwerpdoelen

Deze role werd ontworpen met focus op:

- herbruikbaarheid
- modulariteit
- automatisatie
- onderhoudbaarheid
- Infrastructure as Code principes
- minimale hardcoded logica

---

# Mogelijke toekomstige uitbreidingen

Mogelijke verbeteringen:

- automatische firewall configuratie
- dynamische route generatie
- NAT configuratie
- high availability subnet routers
- automatische route approval via Tailscale API
- ondersteuning voor dedicated router hosts

---