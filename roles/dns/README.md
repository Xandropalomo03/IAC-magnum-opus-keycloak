# dns

Installeert BIND (`named`) en zet één primaire zone op met records uit de inventory, met forwarders voor
externe namen. De rol is aanwezig, maar staat in `playbooks/totaal.yml` uitgecommentarieerd; ze draait
alleen via `playbooks/dns.yml`. Terug naar de [hoofd-README](../../README.md).

## Bestanden

| Bestand | Inhoud | Gebruikt door |
|---|---|---|
| `tasks/main.yml` | Importeert `preflight`, `install`, `firewall`, `config`, `zone` | `playbooks/dns.yml` |
| `tasks/preflight.yml` | Controleert type en vorm van alle variabelen | `main.yml` |
| `tasks/install.yml` | `bind` en `bind-utils`, OpenSSH-pakketten bijwerken, `named` starten | `main.yml` |
| `tasks/firewall.yml` | firewalld-service `dns` openen | `main.yml` |
| `tasks/config.yml` | `/etc/named.conf` plaatsen; `validate: named-checkconf %s` controleert het bestand vóór het geplaatst wordt | `main.yml` |
| `tasks/zone.yml` | Zonebestand plaatsen; `validate: named-checkzone` controleert het bestand vóór het geplaatst wordt | `main.yml` |
| `templates/named.conf.j2` | Listen-adressen, `allow-query`, recursie, forwarders, de zone | `config.yml` |
| `templates/zone.j2` | SOA, NS, een A-record voor `dns` en de records uit `dns_records` | `zone.yml` |
| `handlers/main.yml` | `restart dns` | `config.yml`, `zone.yml` |
| `meta/main.yml` | Ongewijzigd sjabloon van `ansible-galaxy init` | - |
| `defaults/main.yml` | Standaardwaarden (zie hieronder) | de rol |

## OpenSSH-pakketten

`install.yml` werkt `openssh`, `openssh-clients` en `openssh-server` bij (alleen updates, geen nieuwe
installatie). Dat is een voorzorg tegen een eerder opgetreden mismatch tussen OpenSSH en een bijgewerkte
OpenSSL, waarna SSH niet meer werkte.

## Variabelen

| Variabele | Standaard | Doel |
|---|---|---|
| `dns_package_name` | `bind` | Alleen gecontroleerd in de preflight; `install.yml` installeert vaste pakketnamen |
| `dns_service_name` | `named` | Service die gestart en herstart wordt |
| `dns_listen_addresses` | `["127.0.0.1"]` | `listen-on` (niet leeg) |
| `dns_allowed_query_networks` | `["127.0.0.1"]` | `allow-query` |
| `dns_forwarders` | `1.1.1.1`, `8.8.8.8` | Forwarders (niet leeg) |
| `dns_zone_name` | `lab.local` | Naam van de zone en van het zonebestand |
| `dns_records` | `[]` | Items met `name`, `type`, `value` |

In dit project staan de waarden in `inventories/lab/group_vars/dns_servers/main.yml`.

## Uitbreiden

Een extra record is een extra item in `dns_records`. Een tweede zone vraagt een aanpassing van de
templates en taken, omdat de rol nu precies één zone beheert.

## Tests

Er zijn geen tests. `named-checkconf` en `named-checkzone` valideren de gegenereerde bestanden voordat ze
geplaatst worden; een ongeldig bestand laat de bestaande configuratie staan.

## Bekende beperkingen

- `zone.j2` bevat een vast A-record `dns` naar `192.168.1.13` en een vast serienummer. Een gewijzigde
  zone krijgt dus geen hoger serienummer.
- `named.conf.j2` zet `dnssec-validation no`.

Zie ook: [linux_baseline](../linux_baseline/README.md), [reverse_proxy](../reverse_proxy/README.md).
