# reverse_proxy

Installeert Nginx en maakt per item in `reverse_proxy_sites` een virtual host die verkeer doorstuurt naar
een upstream. De rol is aanwezig, maar staat in `playbooks/totaal.yml` uitgecommentarieerd; ze draait
alleen via `playbooks/reverse_proxy.yml`. Terug naar de [hoofd-README](../../README.md).

## Bestanden

| Bestand | Inhoud | Gebruikt door |
|---|---|---|
| `tasks/main.yml` | Importeert `install`, `configure`, `firewall`, `vhosts` | `playbooks/reverse_proxy.yml` |
| `tasks/install.yml` | Nginx installeren, service starten en inschakelen | `main.yml` |
| `tasks/configure.yml` | Map voor vhosts, `default.conf` verwijderen, `nginx.conf` plaatsen met `validate: nginx -t -c %s` | `main.yml` |
| `tasks/firewall.yml` | firewalld-services openen, alleen als firewalld aanwezig is | `main.yml` |
| `tasks/vhosts.yml` | Eén `<server_name>.conf` per site | `main.yml` |
| `templates/nginx.conf.j2` | Hoofdconfiguratie, includeert `reverse_proxy_config_path/*.conf` | `configure.yml` |
| `templates/vhost.conf.j2` | `proxy_pass`, forwarding-headers, HTTP/1.1 en WebSocket-upgrade | `vhosts.yml` |
| `handlers/main.yml` | `validate nginx` (`nginx -t`) en `restart nginx` | `configure.yml`, `vhosts.yml` |
| `defaults/main.yml` | Standaardwaarden (zie hieronder) | de rol |

## Variabelen

| Variabele | Standaard | Doel |
|---|---|---|
| `reverse_proxy_package` | `nginx` | Te installeren pakket |
| `reverse_proxy_service` | `nginx` | Service |
| `reverse_proxy_manage_firewall` | `true` | Firewallservices openen |
| `reverse_proxy_firewall_services` | `http`, `https` | Te openen firewalld-services |
| `reverse_proxy_sites` | `[]` | Items met `server_name`, `upstream_host`, `upstream_port` en optioneel `listen` (standaard 80) |
| `reverse_proxy_config_path` | `/etc/nginx/conf.d` | Map met vhost-bestanden |
| `reverse_proxy_worker_connections` | `1024` | `worker_connections` |

In dit project zet `inventories/lab/group_vars/proxy/main.yml` één site: `auth.lab.local` naar
`127.0.0.1:8080` (Keycloak op dezelfde host).

## Uitbreiden

Een extra site is een extra item in `reverse_proxy_sites`.

## Tests

Er zijn geen tests. De handler `validate nginx` draait `nginx -t` wanneer een vhost wijzigt.

## Bekende beperkingen

- Alleen HTTP; er is geen TLS-configuratie.
- Vhost-bestanden worden pas na het plaatsen gecontroleerd (handler `validate nginx`), omdat een los
  vhost-bestand geen volledige Nginx-configuratie is om met `nginx -t -c` te testen.
- Een verwijderde site uit `reverse_proxy_sites` laat het oude vhost-bestand staan.

Zie ook: [keycloak](../keycloak/README.md), [dns](../dns/README.md).
