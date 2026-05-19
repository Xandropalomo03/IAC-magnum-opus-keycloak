# DNS Role

## Beschrijving

De `dns` role installeert en configureert een BIND9 DNS-server voor het Magnum Opus-project.

De role voorziet:

- installatie van BIND (`named`)
- configuratie van DNS listen addresses
- configuratie van query permissies
- configuratie van DNS forwarders
- beheer van DNS zones
- beheer van DNS records
- validatie van DNS configuratie
- firewall configuratie
- bescherming tegen OpenSSH/OpenSSL package mismatches

Binnen dit project wordt de DNS-server gebruikt voor interne naamresolutie van infrastructuurcomponenten zoals:

- Keycloak
- PostgreSQL
- reverse proxy
- toekomstige services

De role is herbruikbaar gemaakt via variabelen zodat meerdere zones en records eenvoudig beheerd kunnen worden.

---

## Structuur

```text
roles/dns/
├── defaults
│   └── main.yml
├── handlers
│   └── main.yml
├── README.md
├── tasks
│   ├── config.yml
│   ├── install.yml
│   ├── main.yml
│   ├── validate.yml
│   └── zone.yml
└── templates
    ├── named.conf.j2
    └── zone.j2
```

---

## Functionaliteit

### 1. Installatie van BIND

De role installeert de benodigde BIND pakketten.

Voor AlmaLinux/RHEL systemen worden onder andere volgende pakketten geïnstalleerd:

- bind
- bind-utils

Voorbeeld:

```yaml
- name: Install bind packages
  ansible.builtin.dnf:
    name:
      - bind
      - bind-utils
    state: present
```

---

### 2. Bescherming tegen OpenSSH/OpenSSL mismatch

Tijdens eerdere deployments ontstond een probleem waarbij OpenSSH binaries niet compatibel waren met bijgewerkte OpenSSL libraries.

De role bevat daarom een safeguard die OpenSSH packages synchroniseert met de huidige repositories.

Voorbeeld:

```yaml
- name: Ensure OpenSSH packages are updated
  ansible.builtin.dnf:
    name:
      - openssh
      - openssh-clients
      - openssh-server
    state: latest
    update_only: true
```

Dit voorkomt problemen zoals:

```text
OpenSSL version mismatch
```

en zorgt ervoor dat SSH bereikbaar blijft na package updates.

---

### 3. DNS service beheer

De role:

- activeert `named` bij boot
- start de service automatisch

Dit gebeurt via systemd.

Voorbeeld:

```yaml
- name: Enable and start named
  ansible.builtin.service:
    name: named
    state: started
    enabled: true
```

---

### 4. Configuratie van listen addresses

De role configureert op welke IP-adressen de DNS-server luistert.

Voorbeeld:

```yaml
dns_listen_addresses:
  - 127.0.0.1
  - 192.168.1.13
```

Dit zorgt ervoor dat de DNS-server zowel lokaal als via het interne netwerk bereikbaar is.

---

### 5. Configuratie van query permissies

De role configureert welke netwerken DNS queries mogen uitvoeren.

Voorbeeld:

```yaml
dns_allowed_query_networks:
  - 127.0.0.1
  - 192.168.1.0/24
  - 100.64.0.0/10
```

Hierdoor kunnen:

- localhost
- interne infrastructuur
- Tailscale clients

DNS queries uitvoeren.

---

### 6. Configuratie van DNS forwarders

Externe DNS queries kunnen doorgestuurd worden naar publieke resolvers.

Voorbeeld:

```yaml
dns_forwarders:
  - 1.1.1.1
  - 8.8.8.8
```

Hierdoor kan de DNS-server ook externe domeinen resolven.

---

### 7. Configuratie van DNS zones

De role beheert DNS zones via templates.

Voorbeeld:

```yaml
dns_zone_name: lab.local
```

De zone wordt automatisch toegevoegd aan `named.conf`.

---

### 8. Configuratie van DNS records

DNS records worden dynamisch gegenereerd via variabelen.

Voorbeeld:

```yaml
dns_records:
  - name: auth
    type: A
    value: 192.168.1.11

  - name: db
    type: A
    value: 192.168.1.12

  - name: dns
    type: A
    value: 192.168.1.13
```

Hierdoor ontstaan records zoals:

```text
auth.lab.local
db.lab.local
dns.lab.local
```

---

### 9. Validatie van configuratie

De role valideert automatisch:

- `named.conf`
- DNS zonebestanden

Voorbeelden:

```yaml
- name: Validate named.conf
  ansible.builtin.command:
    cmd: named-checkconf
```

```yaml
- name: Validate DNS zone
  ansible.builtin.command:
    cmd: "named-checkzone {{ dns_zone_name }} /var/named/{{ dns_zone_name }}.zone"
```

Hierdoor worden syntaxfouten gedetecteerd vóór de DNS service herstart wordt.

---

### 10. Firewall configuratie

De role opent automatisch de DNS service in firewalld.

Voorbeeld:

```yaml
- name: Open DNS firewall service
  ansible.posix.firewalld:
    service: dns
    permanent: true
    state: enabled
    immediate: true
```

---

## Variabelen

### defaults/main.yml

```yaml
---
dns_package_name: bind

dns_service_name: named

dns_listen_addresses:
  - 127.0.0.1

dns_allowed_query_networks:
  - 127.0.0.1

dns_forwarders:
  - 1.1.1.1
  - 8.8.8.8

dns_zone_name: lab.local

dns_records: []
```

---

## Voorbeeld group_vars

### inventories/lab/group_vars/dns.yml

```yaml
---
dns_listen_addresses:
  - 127.0.0.1
  - 192.168.1.13

dns_allowed_query_networks:
  - 127.0.0.1
  - 192.168.1.0/24
  - 100.64.0.0/10

dns_forwarders:
  - 1.1.1.1
  - 8.8.8.8

dns_zone_name: lab.local

dns_records:
  - name: auth
    type: A
    value: 192.168.1.11

  - name: db
    type: A
    value: 192.168.1.12

  - name: dns
    type: A
    value: 192.168.1.13
```

---

## Voorbeeld playbook

```yaml
---
- name: Deploy DNS server
  hosts: dns
  become: true

  roles:
    - dns
```

---

## Handlers

### handlers/main.yml

De role bevat handlers voor het herstarten van de DNS service wanneer configuratiebestanden wijzigen.

Voorbeeld:

```yaml
- name: restart dns
  ansible.builtin.service:
    name: "{{ dns_service_name }}"
    state: restarted
```

---

## Templates

### templates/named.conf.j2

```jinja
options {
    listen-on port 53 {
{% for address in dns_listen_addresses %}
        {{ address }};
{% endfor %}
    };

    directory "/var/named";

    allow-query {
{% for network in dns_allowed_query_networks %}
        {{ network }};
{% endfor %}
    };

    recursion yes;

    forwarders {
{% for forwarder in dns_forwarders %}
        {{ forwarder }};
{% endfor %}
    };

    dnssec-validation yes;

    listen-on-v6 { none; };
};

zone "{{ dns_zone_name }}" IN {
    type master;
    file "{{ dns_zone_name }}.zone";
};
```

---

### templates/zone.j2

```jinja
$TTL 86400

@   IN  SOA dns.{{ dns_zone_name }}. admin.{{ dns_zone_name }}. (
        2026051801
        3600
        1800
        604800
        86400
)

@       IN  NS  dns.{{ dns_zone_name }}.

{% for record in dns_records %}
{{ record.name }}    IN    {{ record.type }}    {{ record.value }}
{% endfor %}
```

---

## Idempotentie

De role gebruikt zoveel mogelijk native Ansible modules:

- `ansible.builtin.dnf`
- `ansible.builtin.service`
- `ansible.builtin.template`
- `ansible.builtin.assert`
- `ansible.posix.firewalld`

Hierdoor blijft de deployment:

- reproduceerbaar
- veilig opnieuw uitvoerbaar
- consistent
- geschikt voor Infrastructure as Code

Bij een tweede run zonder wijzigingen wordt verwacht:

```text
changed=0
failed=0
```

---

## Gebruik binnen het Magnum Opus-project

Binnen dit project verzorgt de DNS-server interne naamresolutie voor alle infrastructuurcomponenten.

Voorbeelden:

- auth.lab.local
- db.lab.local
- dns.lab.local

De DNS-server wordt gebruikt door:

- Keycloak
- PostgreSQL
- reverse proxy
- Tailscale clients
- toekomstige services

Door DNS centraal te beheren ontstaat:

- betere beheerbaarheid
- eenvoudigere service discovery
- realistischer enterprise design
- betere schaalbaarheid

---

## Waarom BIND?

BIND is één van de meest gebruikte enterprise DNS-servers.

Voordelen:

- stabiel
- performant
- mature software
- brede ondersteuning
- flexibel
- geschikt voor enterprise omgevingen

---

## Toekomstige uitbreidingen

Mogelijke uitbreidingen:

- reverse DNS zones
- multiple zones
- dynamic inventory generated records
- DNSSEC
- TSIG
- split-horizon DNS
- ACL-based recursion
- automatische serial increment
- monitoring/exporters
- high availability DNS
- container deployment
- Molecule testing
- CI/CD validatie