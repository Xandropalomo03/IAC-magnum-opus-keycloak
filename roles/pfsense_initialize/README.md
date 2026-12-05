# pfsense_initialize

Zet de basisinstellingen van een pfSense-firewall via de collection `pfsensible.core`: hostname, domein,
DNS-servers, tijdzone, packages, host-aliassen en de DNS resolver. Terug naar de [hoofd-README](../../README.md).

## Bestanden

| Bestand | Inhoud | Gebruikt door |
|---|---|---|
| `tasks/main.yml` | Importeert `preflight`, `setup`, `packages`, `aliases`, `dns_resolver` | `playbooks/pfsense_initialize.yml`, `playbooks/pfsense_portforward.yml`, `playbooks/totaal.yml` |
| `tasks/preflight.yml` | Controleert hostname, domein, DNS-servers, tijdzone, packages en aliassen | `main.yml` |
| `tasks/setup.yml` | `pfsense_setup` voor hostname/domein, DNS-adressen en tijdzone | `main.yml` |
| `tasks/packages.yml` | Installeert elk item uit `pfsense_packages` | `main.yml` |
| `tasks/aliases.yml` | Een `host`-alias per item uit `pfsense_host_aliases` | `main.yml` |
| `tasks/dns_resolver.yml` | `pfsense_dns_resolver` met forwarding en DNSSEC-instelling | `main.yml` |
| `defaults/main.yml` | Standaardwaarden (zie hieronder) | de rol |

## Vereisten op pfSense

SSH moet aan staan en de control node moet pfSense kunnen bereiken. De inventory gebruikt
`/usr/local/bin/python3.11` als interpreter en `ansible_become: false`
(`inventories/lab/group_vars/firewall/main.yml`).

## Variabelen

| Variabele | Standaard | Doel |
|---|---|---|
| `pfsense_hostname` | `pfsense` | Hostname |
| `pfsense_domain` | `lab.local` | Domein |
| `pfsense_dns_servers` | `1.1.1.1`, `9.9.9.9` | DNS-servers (niet leeg) |
| `pfsense_timezone` | `Europe/Brussels` | Tijdzone |
| `pfsense_packages` | `pfSense-pkg-pfBlockerNG-devel`, `pfSense-pkg-System_Patches`, `pfSense-pkg-acme`, `ntopng`, `suricata`, `iperf` | Te installeren packages |
| `pfsense_host_aliases` | `[]` | Items met `name`, `address`, `description` |
| `pfsense_dns_resolver_enabled` | `true` | Resolver aan (`present`) of uit (`absent`) |
| `pfsense_dns_resolver_forwarding` | `true` | Forwarding-modus |
| `pfsense_dns_resolver_dnssec` | `false` | DNSSEC |

In dit project zet `inventories/lab/group_vars/firewall/main.yml` aliassen voor de proxy-, Keycloak-,
database- en DNS-server.

## Uitbreiden

Nieuwe pfSense-instellingen passen als extra takenbestand met een module uit `pfsensible.core`, plus een
`import_tasks` in `main.yml` en een controle in `preflight.yml`.

## Tests

Er zijn geen tests. `preflight.yml` valideert de invoer.

## Bekende beperkingen

- De stappen voor DNS-adressen en tijdzone hebben `changed_when: false`, dus een echte wijziging wordt
  daar niet als `changed` gemeld.
- `packages.yml` gebruikt de generieke module `package`, zonder `pfsensible.core`.
- `preflight.yml` controleert bij aliassen alleen `name` en `address`, terwijl `aliases.yml` ook
  `description` gebruikt.

Zie ook: [pfsense_portforward](../pfsense_portforward/README.md).
