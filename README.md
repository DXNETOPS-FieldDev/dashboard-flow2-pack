# Flow2 Pack

NetFlow/IPFIX conversation and protocol dashboards for DX NetOps Performance Center flow data (OData4), via the Infinity datasource: overview, conversations, conversation detail, group conversations and top protocols by interface group.

> **Generated repository.** This repo is built by [netops-dashboard-factory](https://github.com/DXNETOPS-FieldDev/netops-dashboard-factory) from curated dashboards in netops-dashboard-studio. Do not edit it directly — changes are overwritten on the next release. Open an issue instead.

**Version:** 1.0.2 · **Targets:** enterprise, portal · **Technologies:** netflow, pc-odata4

## Dashboards

| Dashboard | Screenshot | Description |
|---|---|---|
| [Network Flow Overview](docs/netflow-overview.md) | [View](docs/Dashboard-Gallery.md#netflow-overview) | Traffic mix and top talkers, filterable by protocol, source and destination |
| [Network Flow Conversations](docs/netflow-conversations.md) | [View](docs/Dashboard-Gallery.md#netflow-conversations) | Which source/destination pairs carry the traffic |
| [Network Flow Conversation Detail](docs/netflow-conversation-detail.md) | [View](docs/Dashboard-Gallery.md#netflow-conversation-detail) | Everything about one conversation, both directions |
| [Network Flow Group Conversations](docs/netflow-group-conversations.md) | [View](docs/Dashboard-Gallery.md#netflow-group-conversations) | Traffic between two PC groups |
| [Top Protocols by Interface Group](docs/netflow-top-protocols.md) | [View](docs/Dashboard-Gallery.md#netflow-top-protocols) | Protocols dominating a set of interfaces, with click-to-filter |

Each dashboard links to its guide in [`docs/`](docs/); the importable JSON is in [`dashboards/`](dashboards/).

## Requirements

- **Grafana** >=12.0.0
- **Plugin:** Infinity (`yesoreyeram-infinity-datasource`) >=3.0.0
- **Datasource `${DS_PC_ODATA4}`** — DX NetOps PC OData4: Infinity datasource for Performance Center OData4, base URL ending at /pc/odata4/api (e.g. <scheme>://<portal-host>/pc/odata4/api). NetOps Portal's built-in 'NetOps OData for Default Tenant' datasource already has this form.

## Verified with

| Component | NetOps Portal (embedded Grafana) | Enterprise Grafana |
|---|---|---|
| Pack | 1.0.2 | 1.0.2 |
| DX NetOps | 25.4.12 | 25.4.12 |
| Grafana | 12.4.2 | 12.4.12 |
| Infinity plugin (`yesoreyeram-infinity-datasource`) | 3.6.0 | 4.1.1 |

Verified:

- **NetOps Portal (embedded Grafana)** (2026-12-09): install, rendering, data, links between dashboards, drill-down to Performance Center, embedded view and re-install.
- **Enterprise Grafana** (2026-12-09): install with deploy.py, rendering, data, links between dashboards, drill-down to Performance Center and re-install.

## Known limitations

- Top Protocols: an Interface Group uses only its first 250 flow interfaces. A group with no flow interfaces shows no data, on purpose.
- Top Protocols: the Protocol dropdown is a fixed list of protocol names.
- Top Protocols: the "Interfaces & Protocols" table headers read "Device C" and "Interface C" (cosmetic).
- Group Conversations needs flow between two managed devices; it is empty where there is none.
- Flow byte totals are summed as `Bytes mul 1.0 with sum`. The OData4 `Bytes` property is a 32-bit integer, so a plain sum wraps negative above 2 GiB; the dashboards avoid that, but any other client of the API can still get wrong totals.
- Performance Center keeps only about one hour of raw flow history (`defaultRateTimeIntervalSecs`, default 3600), so a time range wider than that shows only the last hour.

## Create the datasource

Do this once per Grafana, before installing. If your Grafana already has a datasource of the right type that reaches the same system, skip it and use that one.

1. Open the Grafana you are installing into: for Enterprise Grafana its own address; for NetOps Portal the embedded Grafana (Performance → Grafana Dashboards).
2. Go to Connections → Data sources → Add new data source.
3. Choose the type named below, enter the settings, then Save & test.
4. The name is yours to choose. The installer picks the only matching datasource, or asks which one.

### DX NetOps PC OData4 (`${DS_PC_ODATA4}`)

Type: **Infinity** (plugin `yesoreyeram-infinity-datasource`; install it from Connections → Add new connection if it is missing).

| Setting | Value |
|---|---|
| URL | `https://<portal-host>/pc/odata4/api` (add `:<port>` if your Portal does not use 443) |
| Authentication | Basic authentication: a NetOps Portal user that can read the data, and its password |
| Allowed hosts | `https://<portal-host>` |
| Health check (optional) | enable the custom health check, URL `/getSchemaVersion()` |

- On the NetOps Portal's own Grafana the built-in **NetOps OData for Default Tenant** datasource already has this form. Use it, and skip this section.
- The URL must end at `/pc/odata4/api`: the dashboards' queries start after it. The installer refuses a datasource whose URL does not.

## Install

Download the latest release zip (or clone this repo), then follow the steps for your target.

**Keep every dashboard's UID unchanged.** Grafana addresses a dashboard by its UID, and every link from one dashboard to another
(drill-downs included) uses that UID; Grafana has no variable for another dashboard's UID, so a changed UID breaks
the links. Both installers below keep the UIDs. If you import by hand, leave the UID field on Grafana's import screen
as it is. Datasources are different: they are chosen per install through the `${DS_*}` inputs.

### Enterprise Grafana

Needs the Infinity plugin, an Infinity datasource for Performance Center whose URL ends at
`/pc/odata4/api`, and a Grafana service-account token (or a user) with Editor or Admin rights.
Python 3.9+, no extra packages.

```sh
python3 deploy/deploy.py
```

It asks for the Grafana address (the host is enough: `https://grafana.example.com`) and a token, or a user and
password if you press Enter at the token. It checks Grafana, the plugin and the datasource, and stops with a plain
message if anything is wrong, before it changes anything. Then it installs. Re-running is safe: folders are reused
and dashboards are updated in place.

When the Grafana has exactly one matching datasource the installer picks it. Options:

- `--dry-run`: show the plan and change nothing. `--check`: check only.
- `--datasource "<name>"`: use this datasource when more than one fits.
- `--insecure`: skip TLS verification (a self-signed certificate). Or set `SSL_CERT_FILE` to your CA bundle.

To run it without questions, set `GRAFANA_URL` and `GRAFANA_SERVICE_ACCOUNT_TOKEN` (or `GRAFANA_USER` and
`GRAFANA_PASSWORD`) first. The folder tree comes from `deploy/folder-map.json`.

Manual alternative: Grafana UI → Dashboards → New → Import → upload a file from `dashboards/`. Grafana
prompts for each `${DS_*}` input. Keep the UID shown on that screen unchanged.

### NetOps Portal (Grafana on NODE)

The installer is included in this repository: `deploy/portal/netops-dashboard-util.sh`. It needs `bash`, `curl`
and `python3`, and network access to the Portal. Run everything from the folder you unzipped (or cloned):

```sh
# 1. The Portal connection. Edit the new file: set TARGET_TYPE=netops-grafana, PORTAL_HOST, PORTAL_USER and
#    PORTAL_PASSWORD (and PORTAL_PORT / SSO_PORT if your Portal doesn't use 8182 / 8382).
cp deploy/portal/dashboard-connection.properties.example dashboard-connection.properties

# 2. The datasource map: name the Portal datasource to map to.
cp deploy/datasource-map.example.json datasource-map.json    # edit the value

# 3. Check the connection, then install.
deploy/portal/netops-dashboard-util.sh --batch list
DATASOURCE_MAP_FILE=datasource-map.json deploy/portal/netops-dashboard-util.sh --batch import \
  deploy/folder-map.json dashboards

# 4. When you are done, end the session.
deploy/portal/netops-dashboard-util.sh logout
```

The installer reads `deploy/folder-map.json` + `dashboards/` and remaps `"${DS_PC_ODATA4}"` using your map.
NetOps Portal's built-in "NetOps OData for Default Tenant" datasource is the one to map to. Re-running is safe:
dashboards are updated in place. `dashboard-connection.properties` holds your password; it is git-ignored.
Edit the existing lines of that file (don't add a second copy of a setting), and don't also export the same
`PORTAL_*` variables in your shell: the installer then stops with exit code 1 and prints nothing.
The installer's own manual is `deploy/portal/README.md`.

## Repository layout

```
pack.json                           resolved manifest (dashboards, requirements, source commit)
dashboards/<slug>.json              dashboard JSON with ${DS_*} inputs
deploy/folder-map.json              folder tree (used by deploy.py and the Portal installer)
deploy/datasource-map.example.json  datasource map template
deploy/deploy.py                    Enterprise Grafana installer
deploy/portal/                      NetOps Portal installer (netops-dashboard-util.sh), config example and manual
docs/<slug>.md                      per-dashboard guide
docs/Dashboard-Gallery.md           screenshots and descriptions
docs/screenshots/<slug>.png         dashboard screenshots
```

## License

See [LICENSE](LICENSE). `deploy/portal/` contains the NetOps Portal dashboard importer (`netops-dashboard-util`), included unmodified with its author's permission; it is not covered by the MIT License.

## Support

Open an issue on this repository.
