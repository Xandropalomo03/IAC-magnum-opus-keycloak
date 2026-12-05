# tailscale_router

Maakt van een Linux-host een Tailscale subnet router: zet IPv4- en IPv6-forwarding aan en installeert en
configureert Tailscale via de externe rol `artis3n.tailscale.machine`. Welke routes worden geadverteerd,
staat niet in deze rol maar in `tailscale_args` in de inventory. Terug naar de [hoofd-README](../../README.md).

## Bestanden

| Bestand | Inhoud | Gebruikt door |
|---|---|---|
| `tasks/main.yml` | Importeert `forwarding` en, als `tailscale_router_manage_tailscale` aan staat, `tailscale` | `playbooks/tailscale_router.yml`, `playbooks/totaal.yml` |
| `tasks/forwarding.yml` | `net.ipv4.ip_forward` en `net.ipv6.conf.all.forwarding` op 1 via `ansible.posix.sysctl` | `main.yml` |
| `tasks/tailscale.yml` | `include_role: artis3n.tailscale.machine` | `main.yml` |
| `meta/main.yml` | Geen afhankelijkheden | - |
| `defaults/main.yml` | Standaardwaarden (zie hieronder) | de rol |

## Rol in de bootstrap

```mermaid
sequenceDiagram
    participant C as Control node
    participant P as pfSense
    participant R as dns (subnet router)
    participant T as Tailscale
    C->>P: pfsense_portforward: WAN 2222 naar R:22
    C->>R: tailscale_router via P:2222
    R->>T: join met tag router, adverteert 192.168.1.0/24 en exit node
    C->>T: artis3n.tailscale.machine met --accept-routes
    C->>R: ping via het interne adres
    C->>P: pfsense_portforward met state absent
```

## Variabelen

| Variabele | Standaard | Doel |
|---|---|---|
| `tailscale_router_enable_ipv4_forwarding` | `true` | IPv4-forwarding aanzetten |
| `tailscale_router_enable_ipv6_forwarding` | `true` | IPv6-forwarding aanzetten |
| `tailscale_router_manage_tailscale` | `true` | Tailscale installeren via de externe rol |

De variabelen voor `artis3n.tailscale.machine` komen uit de inventory. In dit project zet
`inventories/lab/group_vars/linux/main.yml`:

- `tailscale_authkey` uit de vault-variabele `vault_tailscale_auth_key`;
- `tailscale_tags: [router]`;
- `tailscale_args` met `--advertise-routes=192.168.1.0/24` en `--advertise-exit-node`.

## Uitbreiden

Een ander subnet of geen exit node is een aanpassing van `tailscale_args` in de inventory, niet van de rol.
Een andere host als router is een andere `hosts:` in het playbook.

## Tests

Er zijn geen tests. Het bootstrap-playbook test achteraf met `ansible.builtin.ping` of alle hosts in `linux`
bereikbaar zijn.

## Bekende beperkingen

- De rol opent zelf geen firewallpoorten.
- Automatische goedkeuring van de route en exit node hangt af van de Tailscale-ACL buiten deze repo
  (zie de [hoofd-README](../../README.md#automatische-route-goedkeuring-in-tailscale)).

Zie ook: [pfsense_portforward](../pfsense_portforward/README.md).
