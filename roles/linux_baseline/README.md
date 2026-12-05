# linux_baseline

Gemeenschappelijke basisconfiguratie voor alle Linux-servers in de groep `linux`: pakketten, optionele
updates, tijdzone, chrony, SELinux en firewalld met per host de open services. Andere rollen rekenen
erop dat deze basis aanwezig is. Terug naar de [hoofd-README](../../README.md).

## Bestanden

| Bestand | Inhoud | Gebruikt door |
|---|---|---|
| `tasks/main.yml` | Importeert de onderstaande taken in volgorde | `playbooks/linux_baseline.yml` |
| `tasks/preflight.yml` | Controleert type en waarde van alle variabelen | `main.yml` |
| `tasks/packages.yml` | Installeert `linux_baseline_packages` met `dnf` | `main.yml` |
| `tasks/updates.yml` | `dnf` update van alle pakketten, alleen als `linux_baseline_manage_updates` aan staat | `main.yml` |
| `tasks/timezone.yml` | Tijdzone via `community.general.timezone` | `main.yml` |
| `tasks/chrony.yml` | Installeert en start `chronyd` | `main.yml` |
| `tasks/selinux.yml` | SELinux-modus met beleid `targeted` | `main.yml` |
| `tasks/firewall.yml` | Installeert en start firewalld, opent services | `main.yml` |
| `handlers/main.yml` | Leeg | - |
| `defaults/main.yml` | Standaardwaarden (zie hieronder) | de rol |

## Variabelen

| Variabele | Standaard | Doel |
|---|---|---|
| `linux_baseline_packages` | `vim`, `curl`, `wget`, `git`, `unzip`, `tar`, `bind-utils`, `python3`, `python3-pip`, `firewalld` | Te installeren pakketten (niet leeg) |
| `linux_baseline_timezone` | `Europe/Brussels` | Tijdzone |
| `linux_baseline_manage_updates` | `false` | Alle updates installeren |
| `linux_baseline_firewalld_enabled` | `true` | firewalld beheren |
| `linux_baseline_firewall_services` | `["ssh"]` | firewalld-services die open moeten |
| `linux_baseline_selinux_state` | `enforcing` | `enforcing`, `permissive` of `disabled` |
| `linux_baseline_chrony_enabled` | `true` | chrony installeren en starten |

In dit project:

- `inventories/lab/group_vars/linux/main.yml` zet de pakketlijst (met `bash-completion` erbij) en de tijdzone.
- `inventories/lab/host_vars/` zet per host de firewalld-services: `proxy_keycloak` (ssh, http, https),
  `database` (ssh, postgresql), `dns` (ssh, dns).

## Uitbreiden

Een nieuwe basisinstelling wordt een nieuw takenbestand in `tasks/`, een `import_tasks` in `main.yml`,
een standaardwaarde in `defaults/main.yml` en een controle in `preflight.yml`.

## Tests

Er zijn geen tests. `preflight.yml` valideert de invoer voordat er iets verandert.

## Bekende beperkingen

- Alleen voor distributies met `dnf`.
- Een wijziging van de SELinux-modus van of naar `disabled` vraagt een herstart; de rol herstart niet.
- `handlers/main.yml` is leeg.

Zie ook: [postgresql](../postgresql/README.md), [keycloak](../keycloak/README.md), [dns](../dns/README.md).
