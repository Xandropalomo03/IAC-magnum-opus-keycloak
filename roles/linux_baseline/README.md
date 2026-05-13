# Linux Baseline Role

## Beschrijving

De `linux_baseline` role configureert een consistente basisconfiguratie voor Linux-servers binnen het Magnum Opus-project.

De role voert algemene systeemconfiguratie uit zoals:

- installeren van basispakketten
- optioneel uitvoeren van systeemupdates
- configureren van timezone
- configureren van chrony/NTP
- configureren van SELinux
- configureren van firewalld
- openen van noodzakelijke firewall services

Deze role wordt gebruikt als gemeenschappelijke baseline voor alle Linux-machines binnen de infrastructuur, zoals:

- reverse proxy servers
- Keycloak servers
- database servers
- DNS servers

De role is herbruikbaar gemaakt via variabelen zodat verschillende hosts aangepaste configuraties kunnen krijgen zonder de role zelf te wijzigen.

---

# Structuur

```text
roles/linux_baseline/
├── defaults
│   └── main.yml
├── handlers
│   └── main.yml
├── README.md
└── tasks
    ├── chrony.yml
    ├── firewall.yml
    ├── main.yml
    ├── packages.yml
    ├── selinux.yml
    ├── timezone.yml
    └── updates.yml
```

---

# Functionaliteit

## 1. Installatie van basispakketten

De role installeert standaard Linux tools die nodig zijn voor beheer en automation.

Voorbeelden:

- vim
- curl
- wget
- git
- unzip
- python3
- firewalld
- bind-utils

De lijst kan aangepast worden via:

```yaml
linux_baseline_packages:
```

---

## 2. Systeemupdates

De role kan optioneel alle systeemupdates uitvoeren.

Dit gebeurt via:

```yaml
linux_baseline_manage_updates: true
```

Omdat volledige updates veel tijd kunnen nemen tijdens development of testing, kan dit eenvoudig uitgeschakeld worden:

```yaml
linux_baseline_manage_updates: false
```

---

## 3. Timezone configuratie

De role configureert de correcte systeemtimezone.

Voor dit project:

```yaml
linux_baseline_timezone: Europe/Brussels
```

Dit zorgt ervoor dat:

- logs correct zijn
- chrony correct werkt
- certificaten correcte timestamps hebben
- troubleshooting eenvoudiger wordt

---

## 4. Chrony configuratie

Chrony zorgt voor correcte tijdssynchronisatie via NTP.

Correcte tijd is essentieel voor:

- TLS certificaten
- Keycloak tokens
- Kerberos/OAuth/OIDC
- logging
- database consistentie

De role:

- installeert chrony
- activeert de service
- start de service automatisch

---

## 5. SELinux configuratie

SELinux wordt geconfigureerd via:

```yaml
linux_baseline_selinux_state:
```

Mogelijke waarden:

- enforcing
- permissive
- disabled

Voor productie is `enforcing` aanbevolen.

SELinux helpt bij:

- beperken van privilege escalation
- beschermen van services
- containment van compromittering

---

## 6. Firewall configuratie

De role configureert `firewalld`.

### Waarom firewalld?

Omdat dit de standaard firewall is op AlmaLinux/RHEL-systemen.

Voordelen:

- centraal beheer
- idempotent via Ansible modules
- services gebaseerd beheer
- eenvoudiger beheer dan raw nftables/iptables

---

## 7. Firewall services openen

Services worden geopend via:

```yaml
linux_baseline_firewall_services:
```

Bijvoorbeeld:

```yaml
linux_baseline_firewall_services:
  - ssh
  - http
  - https
```

Dit zorgt ervoor dat enkel noodzakelijke services bereikbaar zijn.

---

# Variabelen

## defaults/main.yml

```yaml
linux_baseline_packages:
  - vim
  - curl
  - wget
  - git
  - unzip
  - tar
  - bind-utils
  - python3
  - python3-pip
  - firewalld
  - bash-completion

linux_baseline_timezone: "Europe/Brussels"

linux_baseline_manage_updates: false

linux_baseline_firewalld_enabled: true

linux_baseline_firewall_services:
  - ssh

linux_baseline_selinux_state: enforcing

linux_baseline_chrony_enabled: true
```

---

# Voorbeeld group_vars

## inventories/lab/group_vars/linux.yml

```yaml
linux_baseline_packages:
  - vim
  - curl
  - wget
  - git
  - unzip
  - tar
  - bind-utils
  - python3
  - python3-pip
  - firewalld
  - bash-completion

linux_baseline_timezone: Europe/Brussels

linux_baseline_firewall_services:
  - ssh
```

---

# Voorbeeld playbook

```yaml
---
- name: Configure Linux baseline
  hosts: linux

  roles:
    - linux_baseline
```

---

# Idempotentie

De role gebruikt zoveel mogelijk native Ansible modules:

- ansible.builtin.dnf
- ansible.posix.firewalld
- community.general.timezone
- ansible.posix.selinux
- ansible.builtin.systemd

Hierdoor blijft de role:

- reproduceerbaar
- veilig opnieuw uitvoerbaar
- consistent
- geschikt voor Infrastructure as Code

---

# Gebruik binnen het Magnum Opus-project

Deze role vormt de basislaag voor alle Linux-systemen in de infrastructuur.

De role zorgt ervoor dat:

- alle servers consistent geconfigureerd zijn
- security-basics aanwezig zijn
- netwerktoegang gecontroleerd wordt
- toekomstige roles kunnen vertrouwen op een voorspelbare omgeving

Deze baseline ondersteunt later:

- Keycloak deployment
- reverse proxy deployment
- PostgreSQL deployment
- interne DNS services
- TLS configuratie
- monitoring/logging uitbreiding

---

# Toekomstige uitbreidingen

Mogelijke uitbreidingen:

- auditd configuratie
- fail2ban
- SSH hardening
- unattended security updates
- sysctl hardening
- journald configuratie
- rsyslog forwarding
- node exporter installatie
- podman/docker baseline

---