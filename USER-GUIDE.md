# UniFi Network dashboard — installation and adaptation guide

Recipient bundle v1.1 • 28 December 2026

Begin with START-HERE.md for the recipient workflow and AI-SETUP-PROMPT.txt for the copy-and-paste assistant prompt. This file is the detailed technical reference.

## Source and current dashboard

The supplied Network sections come from the owner's original YAML dashboard. The later/current HEIMDALL dashboard was converted to a JavaScript custom-card implementation and is not distributed in this bundle. This repository contains selected YAML panels, not every section of either complete dashboard. JavaScript expressions inside button-card templates do not make this the later JavaScript dashboard.

## What this contains

This is a standalone sharing bundle for the WAN summary, UDM port panel and USW port panel. It contains only four Network-related button-card templates, extracted from the supplied dashboard. It excludes other views, family details, cameras, Wi-Fi names and personal device inventories.

The uploaded monitoring packages and three card sections are preserved. The bundle adds a YAML dashboard wrapper, the four template definitions, configuration examples and a complete native-entity mapping worksheet. The setup uses Home Assistant's UniFi Network integration, SNMP and custom:button-card. JavaScript expressions already present inside button-card YAML remain.

**Scope and compatibility:** the shared setup is a UDM Pro plus a USW-24-PoE with 24 copper ports and two SFP ports. Verify your interface mappings, entity IDs and firmware behavior before using the supplied configuration. Test that each device serves the required OIDs before loading its package.

## Architecture and data model

| Layer | Supplied implementation | Contract / limitation |
| --- | --- | --- |
| Raw inputs | SNMP IF-MIB counters and operational state; native UniFi Network speed, PoE, resource and latency entities | SNMP and native integration are separate data paths and can fail independently. |
| Normalization | Counter derivatives in bytes per second; WAN/uplink templates in decimal Mbit/s | B/s × 8 / 1,000,000 = Mbit/s. Source counters use total_increasing. |
| Canonical objects | Gateway, switch, physical port, WAN and uplink | Each port has a physical label, verified ifIndex, counter pair, speed and optional operational state / PoE. |
| Meaning / abstraction | WAN download/upload and rolling peaks; port activity heuristic in the existing template | The current port presentation does not provide a reliable canonical physical-link state. |
| Presentation contract | Numeric speed in Mbit/s, PoE in W, status 1=up where trustworthy, byte derivatives in B/s | Unknown and idle are not fully distinguished by the inherited presentation logic. |
| Composition | Three grid sections and exactly four shared templates | Layout is composed only after source mapping and validation. |

This release documents the existing design rather than redesigning it. Per-port cards still consume raw operational state and native integration entities, and some meaning is calculated in button-card. That is an architectural limitation of this extracted v1, not a fully normalized port abstraction. Do not use its LIVE/OFF labels for automation or incident detection. A later version can move link, freshness, speed normalization and activity into separate YAML template entities.

### Canonical port record to establish for your installation

For every visible port, record: device, physical port number/name, SNMP ifIndex, input/output counter entities, rate entities, negotiated-speed entity, optional operational-state entity, optional PoE entity, and whether the operational-state source has been verified against the physical cable. The mapping worksheet supplies the native entities referenced by these cards; the following section supplies the source ifIndex assumptions.

## Bundle files and destinations

| Bundle path | Copy to | Purpose |
| --- | --- | --- |
| packages/udm_monitoring.yaml | /config/packages/udm_monitoring.yaml | UDM SNMP, derivatives, WAN Mbit/s, rolling WAN peaks, recorder exclusions |
| packages/usw_monitoring.yaml | /config/packages/usw_monitoring.yaml | USW SNMP, derivatives, uplink Mbit/s, rolling uplink peaks, recorder exclusions |
| dashboard/network_dashboard.yaml | /config/dashboard/network_dashboard.yaml | Complete independent Network dashboard |
| dashboard/network_templates.yaml | /config/dashboard/network_templates.yaml | Only the four templates used by the Network cards |
| dashboard/wan.yaml | /config/dashboard/wan.yaml | WAN summary, latency, CPU and memory cards |
| dashboard/udm_ports.yaml | /config/dashboard/udm_ports.yaml | UDM physical port grid |
| dashboard/usw_ports.yaml | /config/dashboard/usw_ports.yaml | USW physical port grid |
| configuration.example.yaml | Merge into configuration.yaml | Package loader and dashboard registration |
| secrets.example.yaml | Merge into secrets.yaml | Dummy SNMP community entry |
| ENTITY-MAPPING.csv | Keep locally as a worksheet | Every native entity used by the supplied sections |

Do not put dashboard YAML into packages. Do not put configuration examples or secrets examples inside a directory loaded by include_dir_named. Do not overwrite an existing configuration.yaml or secrets.yaml with an example.

## 1. Prepare dependencies

For explicit account setup, tool installation and file access, follow START-HERE.md sections 3, 4 and 9 first. For current Home Assistant releases, Tools is under Settings; older versions call it Developer Tools.

1. Back up the relevant configuration and your existing dashboard.
2. Install the built-in **UniFi Network** integration for your controller. This is configured through Home Assistant's integration setup, not through legacy YAML. Use its supported local account method; a cloud SSO login is not a substitute.
3. Use a local account that exposes the required monitoring entities. Entity availability depends on firmware and permissions. The required speed, PoE, resource and latency entities are listed in ENTITY-MAPPING.csv.
4. Install **button-card** through HACS, or download its released button-card.js from the official repository into /config/www/button-card.js. Do not copy repository source code in place of the built release.
5. Register that file once as a JavaScript module resource. If already registered and loading, leave its registration alone.

For a manually downloaded file and YAML-managed resources, merge this under your existing lovelace key, retaining all other resources and dashboards:

```yaml
lovelace:
  resource_mode: yaml
  resources:
    - url: /local/button-card.js
      type: module
```

If switching resource_mode from storage to yaml, migrate all existing resource registrations first. Otherwise keep resource_mode as storage and register the module in the dashboard Resources settings. For HACS, use the path HACS actually registered, commonly /hacsfiles/button-card/button-card.js. The filename and URL must match exactly; hyphens and underscores are different.

No bar-card, ApexCharts, card-mod, history-graph or other custom frontend package is used by these three sections. Roboto Mono is a font preference with monospace fallback, not a required font download.

## 2. Enable and verify SNMP

Follow [START-HERE.md section 3](START-HERE.md#3-connect-the-integration-then-configure-community) for the full community setup. It explains how to find the UniFi setting, choose/reuse the value, apply it, put the same value after -c, and store it in secrets.yaml. No prior understanding of COMMUNITY is required.

### The value and the lookup name are different things

| Item | Meaning |
| --- | --- |
| UniFi community field | The actual credential accepted by the target device |
| COMMUNITY in snmpwalk commands | Placeholder to replace locally with that actual value |
| udm_snmp_community | Home Assistant lookup name for the value in secrets.yaml |
| !secret udm_snmp_community | Instruction to Home Assistant to read that lookup; not text sent literally as the community |

Create or open secrets.yaml beside configuration.yaml. Merge this entry, replacing the quoted value locally:

```yaml
udm_snmp_community: "REPLACE_WITH_YOUR_UNIFI_SNMP_COMMUNITY"
```

The supplied monitoring files already use the following expression. Keep it unquoted:

```yaml
community: !secret udm_snmp_community
```

The two packages share that key. If your devices have different communities, add usw_snmp_community locally and change **every** SNMP community reference in usw_monitoring.yaml to !secret usw_snmp_community. Use the switch's actual community in switch queries.

secrets.yaml is a plain-text local file; !secret separates credentials from shareable configuration but does not encrypt them. Keep it out of the repository and AI chat. Never replace the complete file with the example.

In each monitoring package replace **every** 192.168.X.X host placeholder with the appropriate target management IP. Confirm the computer and Home Assistant can each query UDP 161. Verify gateway and switch responses independently. Enabling a controller setting is not proof that either device serves the required tables. Keep v2c on trusted networks.

### Confirm physical interface mappings

| Source object | Source ifIndex | Source interpretation |
| --- | --- | --- |
| UDM SFP+ 1 | 3 | Active WAN in the supplied WAN templates |
| UDM RJ45 port 9 | 4 | Separate physical RJ45 WAN port |
| UDM SFP+ 2 | 5 | Other SFP+ port |
| UDM LAN ports 1 through 8 | 14 through 21 | eth0 through eth7 in the source setup |
| USW copper ports 1 through 24 | 1 through 24 | Source switch mapping |
| USW SFP 1 / SFP 2 | 25 / 26 | Source switch uplinks |

These values are examples to verify, not universal Ubiquiti constants. Identify interfaces using these OID families:

| Meaning | OID prefix; append .IFINDEX |
| --- | --- |
| Interface name | 1.3.6.1.2.1.31.1.1.1.1 |
| Interface description | 1.3.6.1.2.1.2.2.1.2 |
| Operational state | 1.3.6.1.2.1.2.2.1.8 |
| 64-bit input byte counter | 1.3.6.1.2.1.31.1.1.1.6 |
| 64-bit output byte counter | 1.3.6.1.2.1.31.1.1.1.10 |
| Interface speed, Mbit/s | 1.3.6.1.2.1.31.1.1.1.15 |

Use an SNMP browser/walk tool, or temporarily add this YAML package to inspect one candidate index. Change the trailing index to investigate others. This example queries the gateway and requires its own private secret:

```yaml
# /config/packages/snmp_probe.yaml — temporary diagnostic only
sensor:
  - platform: snmp
    name: Network Probe Interface Name
    unique_id: network_probe_interface_name
    host: !secret udm_snmp_host
    community: !secret udm_snmp_community
    version: 2c
    scan_interval: 30
    baseoid: 1.3.6.1.2.1.31.1.1.1.1.3
```

Add udm_snmp_host with your management address to secrets.yaml if using this probe. Remove the probe package after mapping. A name alone does not prove physical port identity: correlate counters with a controlled transfer and, for a safe spare LAN port, an unplug/replug check. Do not unplug your management connection, WAN, HA uplink or a critical device to test.

When an index differs, change only the index suffix in each affected baseoid, keeping the meaning of its prefix. For a UDM port this includes input, output and operational-state OIDs. For a USW port it includes all three raw sensors. Do not perform global numeric replacement. Repeat checks after upgrades if readings change.

## 3. Choose the correct WAN and uplink directions

The supplied WAN download/upload templates read udm_sfp1_in_bps / udm_sfp1_out_bps. If your internet enters through RJ45 port 9 instead, change both the availability expression and state expression in the two UDM WAN templates:

| WAN metric | Replacement source for RJ45 port 9 |
| --- | --- |
| UDM WAN Download Mbps | sensor.udm_wan9_in_bps |
| UDM WAN Upload Mbps | sensor.udm_wan9_out_bps |

For example:

```yaml
availability: "{{ has_value('sensor.udm_wan9_in_bps') }}"
state: >
  {{ (states('sensor.udm_wan9_in_bps') | float(0) * 8 / 1000000) | round(2) }}
```

Use the out_bps source for upload. For SFP+ 2, use the udm_sfp2 equivalents. Update descriptive comments too.

The switch uplink templates use usw_sfp_1_in_bps / usw_sfp_1_out_bps. Change both availability and state references if the uplink is SFP 2 or a copper port. Input means traffic entering that switch interface; output means leaving it. WAN input usually means internet download at the external WAN interface, but a LAN uplink can have the opposite perspective. Validate with a one-direction transfer. The per-port arrows always mean device TX/output and RX/input.

This bundle does not select an active failover WAN or aggregate WANs/LAGs. Use one verified interface for v1.

## 4. Load the monitoring packages

Copy the two monitoring files into /config/packages, preserving their names. Merge this into the existing homeassistant block:

```yaml
homeassistant:
  packages: !include_dir_named packages
```

If packages are already loaded through another method, use that existing loader. Do not create duplicate top-level homeassistant keys, or load the same package twice.

Check configuration using Home Assistant's configuration validation before restarting. Restart Home Assistant after adding/changing the SNMP packages. Allow several polling intervals for counters and derivatives to populate.

These packages already create WAN/uplink statistics sensors. Do not also recreate them as UI helpers. Existing entities with the same name or unique_id can cause reuse or suffixes; verify actual IDs instead of assuming them.

## 5. Map native UniFi entities

Open ENTITY-MAPPING.csv. Its 60 rows cover every native integration entity referenced by the supplied card sections: 11 gateway speeds, 26 switch speeds, 16 PoE power sensors, four CPU/memory sensors and three latency sensors.

For each row, record your corresponding actual entity ID in your_entity_id. Then replace the example ID in every listed file, including variables and triggers_update. Use exact replacements for the full entity ID. Do not edit the entity registry's storage files.

Port speed entities may be disabled initially. Enable the matching port entities in the UniFi Network integration where available. Choose the port's negotiated speed, rather than its current traffic rate. Map CPU and memory to the gateway and switch entities from UniFi Network. CPU/memory _2 suffixes in this bundle are source-installation artifacts, not a requirement.

If a metric is unsupported:

- No PoE: remove that port's poe_entity variable and corresponding PoE triggers_update entry.
- No latency: remove the unavailable latency card(s) from wan.yaml.
- No CPU/memory: remove only the affected resource card(s).
- No native speed: do not invent a constant speed. The current template may display PATCHED with activity and no usable speed; adapt the normalized model later for reliable speed semantics.
- No gateway SNMP: remove the UDM package, UDM panel, and WAN throughput/peak cards. Keep any independently available native metrics and verified switch panel.

The source layout only supplies PoE badges for copper ports 1–16, matching its switch. A different PoE model needs additional PoE mappings and variables; power is not inferred from the port number.

### Sensor-name traps in this bundle

Home Assistant entity IDs are based on names/registry history; unique_id is not the entity ID.

- Name "UDM LAN1 Operational Status" normally becomes sensor.udm_lan1_operational_status, even though its unique_id ends in oper_status.
- Name "USW SFP 1 In Bytes" normally becomes sensor.usw_sfp_1_in_bytes; its unique_id has sfp1 without the extra underscore.
- Names containing Bps in this bundle mean **bytes per second**, despite the lower-case bps in entity IDs.
- Keep the package-produced entity names unchanged for a fresh install unless you update every downstream reference.

## 6. Install the independent YAML dashboard

[START-HERE.md section 9](START-HERE.md#9-place-files-merge-configuration-and-validate) gives the concrete file-copy, existing-key merge, resource, configuration-check and restart steps. Follow that sequence rather than replacing your whole configuration with the example.

Copy the entire dashboard folder to /config/dashboard. Merge the following under your existing lovelace block:

```yaml
lovelace:
  dashboards:
    unifi-network:
      mode: yaml
      title: UniFi Network
      icon: mdi:network
      show_in_sidebar: true
      filename: dashboard/network_dashboard.yaml
```

Preserve existing resources and dashboard entries. The registration key unifi-network contains a hyphen intentionally. Validate and restart after first registration.

The wrapper includes the templates as a dictionary under button_card_templates, and includes the three sections from the same directory. There are exactly four definitions: heimdall_section_title, heimdall_metric, udm_port_status and udm_port_traffic_strip. No other template definitions are needed.

Do not paste an include directive into a storage-managed dashboard's raw editor expecting file expansion. For that alternative, copy the **contents** of network_templates.yaml under one dashboard-root button_card_templates key, then insert the card-section contents into the view. The supplied standalone YAML dashboard avoids that ambiguity.

Refresh the YAML dashboard configuration after changing included files. If the frontend module changed, reload resources / refresh the browser as well. The 13-column switch grid is intentionally wide; reduce columns in usw_ports.yaml for smaller screens. That changes the physical-looking port arrangement, not telemetry.

## 7. Validate before relying on the display

| Check | Expected result | Failure points to |
| --- | --- | --- |
| Raw counter during traffic | Numeric, increasing byte count on the intended physical interface | SNMP target/community/firewall/OID |
| Rate after a transfer starts | in_bps/out_bps becomes positive after updates | Derivative source IDs, polling or wrong interface |
| WAN numeric conversion | 125,000,000 B/s corresponds to 1,000 Mbit/s | Double conversion or wrong source unit |
| Direction test | WAN download rises on controlled internet download | Wrong direction / WAN mapping |
| Native speed | Known 1 Gbit link reports 1000 Mbit/s | Wrong sensor, disabled entity or unsupported port |
| PoE | Numeric W for a powered port, where available | Wrong entity / unsupported sensor |
| Cable test on spare USW LAN port | Operational state changes 1 to 2 and returns | Port mapping / untrustworthy source |
| Idle connected port | Counters may stop changing and rate may reach zero | Expected; not proof the cable is absent |
| Rolling peak | Reflects recorded samples since installation, up to 24 hours | Source history, duplicate helpers or recorder exclusions |
| UI templates | No missing-template or JavaScript-template errors | Resource loading, dictionary location or incompatible frontend |

Check actual sensor states and attributes in Developer Tools before debugging card styling. Start with one port; scale to the whole grid only after its source and direction are correct. Do not judge correctness solely by a green tile.

## Important limitations of the preserved v1

1. **OFF means no detected traffic in this template, not proven physical disconnection.** Its hasTraffic test gates LIVE/PATCHED/speed. Even an up USW operational sensor does not keep an idle tile active when numeric traffic is zero.
2. **Missing telemetry can look like zero.** The template defaults missing traffic states to 0, and uses an OR test for availability. Missing/partial data can therefore produce a grey tile rather than an explicit unavailable warning.
3. **status_entity is not actually read by udm_port_status.** The UDM cards pass it and list it in triggers_update, but it does not determine their link label. The USW cards pass link_entity, which is only used as a fallback when rate values are nonnumeric. Treat UDM LAN IF-MIB up values cautiously: the source notes that these can stay up with no physical link.
4. **PATCHED is a heuristic label.** It means activity with no usable speed or speed below 100 Mbit/s. It does not verify a patch cable; a real 10 Mbit/s link can get this label. Green/blue/yellow are speed styling, not security assessments.
5. **Unknown PoE is shown as "PoE", not an explicit error.** It does not establish that power is available or enabled.
6. **Rates are sampled estimates.** Five-second byte polling, asynchronous sensors and ten-second maximum derivative sub-intervals do not produce packet-level peaks. Polling failures and resets require validation even with total_increasing inputs.
7. **Scope:** the supplied panels cover the UDM Pro ports, USW-24-PoE ports and a single WAN summary.
8. **Layout fidelity:** verify physical port numbering, SFP names and actual port speeds rather than relying on appearance.

The four templates are extracted faithfully so the shared view behaves like the supplied sections. These known issues have not been silently rewritten into a different design.

## Troubleshooting

| Symptom | Check / remedy |
| --- | --- |
| Custom element does not exist: button-card | Check installed release, module resource URL/type, browser cache and duplicate registrations. |
| Template missing | network_templates.yaml must load under dashboard-root button_card_templates, not under a card or homeassistant. |
| Entity not found | Compare actual registry IDs with the worksheet and package names; look for _2 suffixes or old renamed IDs. |
| All counters unavailable | Confirm SNMP responses from that device, community, management address, UDP 161 and OIDs. |
| Switch works, gateway does not | Verify gateway-specific SNMP support; successful switch polling proves nothing about the gateway. |
| Zero traffic while another port is busy | Verify ifIndex against the physical path; a software interface can return valid but irrelevant counters. |
| Idle connected port is OFF | Known inherited activity heuristic, not necessarily a broken installation. |
| Impossible throughput | Confirm 64-bit byte counters, source units, elapsed polling, correct interface and reset behavior. Do not multiply by 8 twice. |
| Peak seems too old or too small | Check the actual statistics sensor and source, time coverage, buffer settings and recorder availability. |
| CPU/memory shows unknown | Enable/map native Network entities; SNMP packages do not create these resource entities. |
| Latency sensor absent | Not created by these packages; map an available existing metric or remove its card. |
| Package merge/configuration error | Remove duplicate keys/loaders and ensure only actual packages are in the included directory. |
| Changes do not show | Refresh dashboard configuration for YAML includes; reload frontend resources separately when appropriate. |

### Recorder and peak history

The packages exclude high-frequency raw counters and most derivatives from Recorder. Keep WAN/uplink Mbit/s source sensors recorded if you want peak restoration/history. Exclusions are merged with your existing recorder configuration; do not replace that configuration wholesale.

The statistics sensors use value_max with max_age of 24 hours. They describe sampled observed peaks, not line-rate capacity. A new installation has no earlier observations. Inspect buffer/time coverage if results look truncated; if you explicitly add sampling_size, ensure it can hold the expected full window (at five-second updates, 17,280 observations/day). Verify the behavior of your installed Home Assistant version instead of assuming a small fixed sample count represents a day.

There are 111 SNMP sensors in the two packages (74 counters at five seconds and 37 operational-state sensors at fifteen seconds), around 17 sensor polls per second before retries. If that is excessive, increase counter intervals to 10 or 15 seconds consistently and choose a max_sub_interval at least as long as the new interval. Slower polling reduces peak resolution.

## Rollback and smaller installations

To undo, remove only the unifi-network dashboard registration, move the two added packages outside the loaded packages directory, validate and restart. Restore backed-up configuration if necessary. Delete the added dashboard files only after removing their references. Do not delete shared package loaders, resources or secrets used by other dashboards.

For a smaller v1, keep one device package and its port section, remove the other section/include and remove WAN cards whose backend is absent. You can omit native-dependent summary cards and PoE badges without changing raw SNMP counters. Do not create dummy values to suppress missing-entity errors.

## Evolution path

**v1:** reproduce this three-section view using verified SNMP interfaces, mapped native entities and documented activity semantics.

**v2:** the same equipment could use YAML-only canonical port entities with explicit link up/down/unknown, rate freshness, negotiated speed, activity and PoE availability. Put thresholds and unit conversion in the backend; make cards consume that presentation contract. This is a possible refinement of the shared setup, not functionality shipped in this bundle.

## Using an AI assistant to adapt the bundle

Give your assistant this guide, the sanitized YAML and a locally completed mapping worksheet with credentials removed. Ask it to replace exact native entity IDs everywhere, verify ifIndex and WAN direction, preserve package dependencies and explain unsupported metrics. Do not ask it to guess entity IDs from your controller model. Keep actual community strings, passwords, tokens, full HA backups and integration diagnostics private.

Suggested request: "Adapt this UniFi Network sharing bundle to the actual entities I provide. Preserve its four Network-only template definitions. Replace entity references consistently in entity, variables and triggers_update. Do not invent missing data. List unresolved hardware/OID assumptions and preserve the documented v1 limitations."

## Sources and verification status

Configuration references checked on 28 December 2026:

- [Home Assistant UniFi Network](https://www.home-assistant.io/integrations/unifi/) — local account, model/permission-dependent entities and native speed sources.
- [Home Assistant SNMP](https://www.home-assistant.io/integrations/snmp/) — YAML SNMP sensor configuration.
- [Home Assistant Derivative](https://www.home-assistant.io/integrations/derivative/) — reset handling and rate calculation.
- [Home Assistant Statistics](https://www.home-assistant.io/integrations/statistics/) — rolling maxima, buffer and history behavior.
- [Home Assistant packages](https://www.home-assistant.io/docs/configuration/packages/) — backend file loading.
- [Home Assistant dashboard configuration](https://www.home-assistant.io/dashboards/dashboards/) — YAML dashboard registration and resource loading.
- [button-card installation](https://custom-cards.github.io/button-card/stable/installation/) and [config templates](https://custom-cards.github.io/button-card/stable/advanced/config-templates/) — frontend dependency and template scope.
- [Ubiquiti SNMP monitoring](https://help.ui.com/hc/en-us/articles/33502980942615-SNMP-Monitoring-in-UniFi-Network) — compatible devices and SNMP settings.

The bundle is an extraction of the supplied sanitized files, plus installation scaffolding and this guide. Static validation is recorded in VALIDATION.md. It has not been deployed to the recipient's Home Assistant or tested against their equipment. Hardware, permissions, native entity availability and physical interface mappings remain installation-specific.