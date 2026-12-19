# Laptop observability stack

Docker Compose stack for monitoring the `agent` laptop:

- **Grafana** – dashboards and UI (anonymous read-only access enabled, admin/admin for editing)
- **Prometheus** – scrapes host metrics from node_exporter (30 day retention)
- **node_exporter** – host CPU, memory, disk, network, temperatures, and battery metrics

## Access

- Over Tailscale: <http://100.67.97.29:3000/>
- Locally: <http://localhost:3000/>

The home dashboard is **Laptop Battery**. Use the dashboard search (or the link
in the top bar) to open **Node Exporter Full** (grafana.com dashboard ID 1860).

From a shell on the laptop:

```bash
battery    # prints charge, status, energy, power estimate, and Grafana URL
```

## Dashboards

- `Laptop Battery` – custom dashboard using `node_power_supply_*` and `node_hwmon_*`
  metrics: charge gauge, AC state, energy/voltage, charge and power history,
  status timeline, and battery details. It also flags inconsistent ACPI battery
  telemetry.
- `Node Exporter Full` – homelab host dashboard from
  <https://grafana.com/grafana/dashboards/1860>.

Dashboard JSON lives in `grafana/dashboards/` and is provisioned automatically.

### Battery telemetry issue (resolved by EC cold reset)

The EC/firmware had wedged and reported `100%`, `Discharging`, `power_now=0`,
`energy_now == energy_full` (38 Wh), `voltage_now=7.6 V`, and `cycle_count=0`
(`acpi -b`: "discharging at zero rate - will never fully discharge"). A full
poweroff followed by holding the power button for 30 seconds reset the EC and
restored the gauge. If the gauge gets stuck like this again, repeat the cold EC
reset. The dashboard's `ACPI Battery Sensor Health` panel and the `battery` CLI
warn if it recurs.

### Slow EC gauge refresh and live battery estimate

This Haier S424's ACPI DSDT (`H_EC`) reads `BAT0` from EC RAM 0x80-0x93:
`B1RC` (remaining mAh), `B1CR` (present current), `B1FV` (voltage), `B1FC`
(full capacity), and `B1ST` (status). The EC firmware only refreshes the
charge/current fields every ~1.5-2.5 hours, in ~8-9% (~3-3.4 Wh) steps;
`B1CR`/`power_now` sits at a constant 11.4 W. The only battery field updating
live is the unused `B1VT` register at 0x91 (terminal voltage, changes every
~2s), and it is not used by `_BST`, so Linux/Prometheus only see the stale
charge value. Linux itself is not caching it: `battery.cache_time` is 1000 ms.

Because the firmware exposes no live charge counter, the dashboard's
`Battery Charge (live)` gauge and the `battery` CLI compute a live percentage
from Prometheus: anchor to the latest firmware `capacity`, advance it with the
5h linear-regression discharge trend since the last firmware change, clamp to
0-100, and re-anchor whenever the EC refreshes. When charging or when the
firmware has not changed for 6h, they fall back to the raw reading. Backtested
against local history, this tracks the real trajectory with ~0.7% mean error
(max ~2.6%). The `Raw ACPI Charge Reading` panel still shows the unmodified
firmware steps.

## Alerting

Grafana provisions alert rules and Telegram delivery from
`grafana/provisioning/alerting/`:

- `rules.yml` - 10 rules in folder `Laptop Alerts` (battery <20%/<10%,
  charger unplugged, stuck battery gauge, CPU >90°C/>100°C, disk >90%/>95%,
  RAM >90%, node_exporter down). The stuck-gauge rule requires 6h because the
  EC only refreshes discharging battery values every ~2-3h, which otherwise
  causes false firing/resolving notifications.
- `notification-policies.yml` - sends matching alerts to the `Telegram` contact
  point. The `Зарядка отключена` route repeats every 8h; other alerts repeat
  every 4h.
- `contact-points.yml` - Telegram contact point using `$TELEGRAM_BOT_TOKEN` and
  `$TELEGRAM_CHAT_ID`. Real values live in the local `.env` file (gitignored;
  see `.env.example`). Recreate Grafana after changing `.env`:
  `docker compose up -d --force-recreate grafana`.

Reload alerting provisioning after editing these files:

```bash
curl -u admin:admin -X POST http://127.0.0.1:3000/api/admin/provisioning/alerting/reload
```

## Operations

```bash
cd ~/grafana
docker compose up -d          # start
docker compose ps             # status
docker compose logs -f        # logs
docker compose pull && docker compose up -d   # update images
docker compose down           # stop (data volumes are kept)
```

Prometheus is available at <http://localhost:9090> and raw node_exporter metrics
at <http://localhost:9100/metrics> (both bound to localhost only).

## Files

- `docker-compose.yml` – stack definition and Tailscale/localhost port bindings
- `prometheus/prometheus.yml` – scrape configuration
- `grafana/provisioning/` – datasource and dashboard providers
- `grafana/dashboards/` – provisioned dashboard JSON
- `bin/battery` – quick status script (symlinked as `~/.local/bin/battery`)

If the Tailscale IP changes, update the `100.67.97.29:3000:3000` port binding in
`docker-compose.yml` and run `docker compose up -d`.
