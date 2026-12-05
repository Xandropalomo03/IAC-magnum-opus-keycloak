# pfsense_portforward

Maakt of verwijdert één NAT port forward op pfSense, met een automatisch gekoppelde pass-regel. In dit
project opent de rol tijdelijk SSH naar de toekomstige Tailscale subnet router en sluit die toegang weer
na de bootstrap. Terug naar de [hoofd-README](../../README.md).

## Bestanden

| Bestand | Inhoud | Gebruikt door |
|---|---|---|
| `tasks/main.yml` | Preflight, daarna `pfsensible.core.pfsense_nat_port_forward` met `associated_rule: pass` | `playbooks/pfsense_portforward.yml`, `playbooks/tailscale_router.yml`, `playbooks/totaal.yml` |
| `tasks/preflight.yml` | Controleert interface, protocol, poorten, doel-IP en state | `main.yml` |
| `defaults/main.yml` | Standaardwaarden (zie hieronder) | de rol |

## Variabelen

| Variabele | Standaard | Doel |
|---|---|---|
| `pfsense_portforward_interface` | `wan` | Interface van de regel |
| `pfsense_portforward_protocol` | `tcp` | `tcp`, `udp` of `tcp/udp` |
| `pfsense_portforward_wan_port` | `2222` | Poort op het WAN-adres |
| `pfsense_portforward_destination_ip` | `192.168.1.13` | Interne bestemming |
| `pfsense_portforward_destination_port` | `22` | Interne poort |
| `pfsense_portforward_source` | `any` | Toegelaten bron |
| `pfsense_portforward_description` | `Temporary bootstrap SSH access` | Beschrijving, ook gebruikt om de regel terug te vinden |
| `pfsense_portforward_state` | `present` | `present` om aan te maken, `absent` om te verwijderen |

`defaults/main.yml` zet daarnaast verbindingsvariabelen voor pfSense (`ansible_user`, `ansible_port`,
`ansible_become`, `ansible_python_interpreter`), dezelfde als in `inventories/lab/group_vars/firewall/main.yml`.

## Gebruik

Openen en sluiten gebeurt in hetzelfde playbook (`playbooks/tailscale_router.yml`): eerst met de
standaard-state, aan het einde opnieuw met `pfsense_portforward_state: absent`.

## Uitbreiden

Een andere tijdelijke forward is een andere set variabelen. De rol beheert één regel per aanroep.

## Tests

Er zijn geen tests. `preflight.yml` valideert de invoer.

## Bekende beperkingen

- `pfsense_portforward_source` staat standaard op `any`: zolang de regel bestaat, is de SSH-poort van de
  doelhost vanaf elk adres bereikbaar.
- Mislukt de bootstrap halverwege, dan blijft de port forward staan tot de verwijderstap opnieuw draait.
- Verbindingsvariabelen in `defaults/main.yml` horen normaal in de inventory.

Zie ook: [pfsense_initialize](../pfsense_initialize/README.md), [tailscale_router](../tailscale_router/README.md).
