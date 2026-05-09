# pfsense_portforward

Ansible role voor het beheren van pfSense NAT Port Forward regels via de `pfsensible.core` collectie.

Deze role maakt het mogelijk om tijdelijke of permanente port forwarding regels op pfSense op een herbruikbare en idempotente manier te beheren.

---

# Doel

Deze role werd ontworpen om tijdelijke remote toegang mogelijk te maken tot systemen achter pfSense.

Voorbeelden:

- tijdelijke SSH toegang tot een interne server
- bootstrap toegang voor Tailscale installatie
- tijdelijke HTTPS toegang tot interne webservices
- remote troubleshooting
- initiële serverconfiguratie

De role ondersteunt zowel het aanmaken als verwijderen van regels.

---

# Functionaliteiten

- NAT Port Forward regels beheren
- automatische gekoppelde firewall rule (`associated_rule: pass`)
- ondersteuning voor TCP en UDP
- configureerbare WAN poort
- configureerbare interne bestemming
- volledig idempotent
- herbruikbaar ontwerp via defaults en vars

---

# Vereisten

## Ansible Collection

Installeer de vereiste collectie:

```bash
ansible-galaxy collection install pfsensible.core
```

Of via een `requirements.yml` bestand:

```yaml
collections:
  - name: pfsensible.core
```

Installeren:

```bash
ansible-galaxy install -r requirements.yml
```

---

# Role Structuur

```text
roles/
└── pfsense_portforward
    ├── defaults
    │   └── main.yml
    ├── tasks
    │   └── main.yml
    └── README.md
```

---

# Variabelen

## Defaults (`defaults/main.yml`)

```yaml
pfsense_portforward_interface: wan
pfsense_portforward_protocol: tcp

pfsense_portforward_wan_port: 2222

pfsense_portforward_destination_ip: 192.168.1.10
pfsense_portforward_destination_port: 22

pfsense_portforward_source: any

pfsense_portforward_description: Temporary Port Forward

pfsense_portforward_state: present
```

---

# Variabelen Uitleg

| Variabele | Beschrijving |
|---|---|
| `pfsense_portforward_interface` | Interface waarop de rule actief is |
| `pfsense_portforward_protocol` | Protocol (`tcp` of `udp`) |
| `pfsense_portforward_wan_port` | Externe WAN poort |
| `pfsense_portforward_destination_ip` | Interne bestemming |
| `pfsense_portforward_destination_port` | Interne poort |
| `pfsense_portforward_source` | Toegestane source (`any` of specifiek subnet/IP) |
| `pfsense_portforward_description` | Beschrijving van de regel |
| `pfsense_portforward_state` | `present` of `absent` |

---

# Voorbeeld Configuratie

## `group_vars/firewall.yml`

```yaml
ansible_user: admin
ansible_port: 22

ansible_become: false

ansible_python_interpreter: /usr/local/bin/python3.11

pfsense_portforward_interface: wan
pfsense_portforward_protocol: tcp

pfsense_portforward_wan_port: 2222

pfsense_portforward_destination_ip: 192.168.1.13
pfsense_portforward_destination_port: 22

pfsense_portforward_source: any

pfsense_portforward_description: Temporary bootstrap SSH access
```

---

# Playbook Voorbeeld

## Rule Aanmaken

```yaml
---
- name: Configure bootstrap port forward
  hosts: firewall
  gather_facts: true

  roles:
    - pfsense_portforward
```

---

## Rule Verwijderen

```yaml
---
- name: Remove bootstrap port forward
  hosts: firewall
  gather_facts: true

  vars:
    pfsense_portforward_state: absent

  roles:
    - pfsense_portforward
```

---

# Werking

De role configureert een NAT port forward op pfSense met een automatische gekoppelde firewall rule.

Voorbeeld:

```text
WAN:2222 → 192.168.1.13:22
```

Hierdoor wordt externe SSH toegang tijdelijk mogelijk gemaakt naar een interne server.

---

# Testen

Na het uitvoeren van de playbook:

```bash
ssh user@<pfsense-wan-ip> -p 2222
```

Voorbeeld:

```bash
ssh user@10.0.92.120 -p 2222
```

---

# Security Aanbeveling

Deze role is bedoeld voor tijdelijke toegang.

Aanbevolen workflow:

1. tijdelijke port forward openen
2. veilige overlay oplossing installeren (bv. Tailscale)
3. port forward opnieuw verwijderen

Zo blijven er geen permanente WAN-openingen actief.

---

# Idempotentie

De role is volledig idempotent.

- eerste run → `changed`
- volgende runs → `ok`

Er worden geen dubbele regels aangemaakt.

---

# Gebruikte Module

Deze role gebruikt:

- `pfsensible.core.pfsense_nat_port_forward`

Documentatie:

- https://galaxy.ansible.com/ui/repo/published/pfsensible/core/

---

# Auteur

Project: Keycloak Infrastructure as Code Platform

Doel:
Veilige authenticatie-infrastructuur automatiseren met Ansible en pfSense.