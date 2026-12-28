# Start here: install your UniFi Network dashboard

Recipient instructions • Bundle v1.1 • 28 December 2026

This package shares an existing Home Assistant Network dashboard: gateway ports, switch ports, WAN traffic and the related telemetry cards. It is based on a UDM Pro and USW-24-PoE. Your device addresses, interface indexes and Home Assistant entity IDs must be checked locally.

**Follow this order: collect your inputs → ask your AI assistant to adapt the files → validate one port → install and verify the panels.**

## What you have received

| File / folder | Use |
| --- | --- |
| START-HERE.md | Follow these recipient instructions first. |
| AI-SETUP-PROMPT.txt | Copy this entire prompt into your AI assistant. |
| LOCAL-DETAILS.example.md | Fill out a local copy with your equipment and observations. |
| USER-GUIDE.md | Detailed installation, mapping, limitations, troubleshooting and rollback reference. |
| ENTITY-MAPPING.csv | Match each source native entity to your own entity ID. |
| packages/ | Two backend SNMP monitoring packages. |
| dashboard/ | Three Network card sections, their four template definitions and an independent YAML dashboard wrapper. |
| configuration.example.yaml | Merge example for package loading and dashboard registration. |
| secrets.example.yaml | Dummy secret entry; enter your real community locally. |
| VALIDATION.md | What was checked and what requires checking on your equipment. |

The YAML is a starting configuration, not a universal device discovery system. Do not install it unchanged with placeholder addresses.

## 1. Start your AI chat session

Upload the sanitized YAML and documentation, or the ZIP if your AI assistant can inspect it. If it cannot inspect ZIP files, extract the archive on your own computer and upload its files.

Paste the complete contents of AI-SETUP-PROMPT.txt. Your AI assistant should help you work through the steps below using your own equipment. Keep USER-GUIDE.md available for detailed instructions.

## 2. Record your local environment

Copy LOCAL-DETAILS.example.md to a private working file and record:

- Gateway and switch models, device firmware and UniFi Network version.
- Home Assistant version.
- The operating system on the computer where you will run SNMP queries.
- Gateway and switch management addresses.
- The physical port connected to the internet.
- The physical switch uplink port.
- Whether the UniFi Network integration is connected.
- Whether custom:button-card is installed and its registered resource URL.

Use consistent placeholders if you do not want to share management addresses with your AI assistant. For example, GATEWAY_IP and SWITCH_IP. Enter actual addresses into the finished YAML locally. Never enter passwords or community strings in the worksheet you upload.

## 3. Prepare the existing integrations and SNMP access

In your own Home Assistant, connect the built-in UniFi Network integration using its supported local account method. Confirm it exposes your gateway and switch. Install custom:button-card if not already present and register its module once. The detailed guide explains resource loading.

On your UniFi devices, enable SNMP v2c using your own read-only community. Allow your test computer and Home Assistant to reach each management address on UDP 161. Verify each device independently; a working switch does not prove the gateway supports the same OIDs.

Store the community locally. Keep the actual value out of your AI chat.

## 4. Prepare snmpwalk on your own computer

Use Net-SNMP's snmpwalk utility from a computer on a network that can reach the devices. You do not need to SSH into the gateway, and you do not need to install snmpwalk inside Home Assistant.

Tell your AI assistant your operating system and ask it to confirm the appropriate installation steps and executable path. Typical routes are:

| Computer | Tool route |
| --- | --- |
| macOS with Homebrew | Install the net-snmp formula. If snmpwalk is not on PATH, use the executable under the formula's bin directory. |
| Ubuntu / Debian | Install the snmp package, which supplies snmpwalk. |
| Windows | Use Net-SNMP in an existing WSL Linux environment, or an appropriate local Net-SNMP installation. PowerShell alone does not supply snmpwalk. |

Check that the chosen executable runs before querying the devices. The commands below assume its name is available as snmpwalk; otherwise use the full executable path.

## 5. Collect six targeted tables from each device

On your computer create two folders: gateway and switch. Open your terminal in the gateway folder first.

Replace DEVICE_IP with your gateway's management address and COMMUNITY with your actual read-only community **locally**. The filled-in commands contain a credential; keep them and terminal history private.

Run these commands:

```sh
snmpwalk -v2c -c "COMMUNITY" -On -t 3 -r 1 DEVICE_IP .1.3.6.1.2.1.31.1.1.1.1 > ifname.txt
snmpwalk -v2c -c "COMMUNITY" -On -t 3 -r 1 DEVICE_IP .1.3.6.1.2.1.2.2.1.2 > ifdescr.txt
snmpwalk -v2c -c "COMMUNITY" -On -t 3 -r 1 DEVICE_IP .1.3.6.1.2.1.2.2.1.8 > operstatus.txt
snmpwalk -v2c -c "COMMUNITY" -On -t 3 -r 1 DEVICE_IP .1.3.6.1.2.1.31.1.1.1.15 > highspeed.txt
snmpwalk -v2c -c "COMMUNITY" -On -t 3 -r 1 DEVICE_IP .1.3.6.1.2.1.31.1.1.1.6 > in-octets.txt
snmpwalk -v2c -c "COMMUNITY" -On -t 3 -r 1 DEVICE_IP .1.3.6.1.2.1.31.1.1.1.10 > out-octets.txt
```

Then open the terminal in the switch folder and repeat all six commands using the switch address and its community. Keep the two result sets separate. Record any terminal errors as well: error messages may not be captured by these output-file redirects.

| Output | Meaning |
| --- | --- |
| ifname.txt | Interface names paired with their ifIndex. |
| ifdescr.txt | Interface descriptions to help identify them. |
| operstatus.txt | Reported interface operational state. |
| highspeed.txt | Reported interface speed in Mbit/s. |
| in-octets.txt | 64-bit receive byte counters. |
| out-octets.txt | 64-bit transmit byte counters. |

The last number in each returned OID is the ifIndex used to join the tables. It is not necessarily the front-panel port number.

Review outputs for personal interface names/descriptions before sharing them. Provide the relevant six tables for each device to your AI assistant, labelled gateway or switch. Do not send a full SNMP walk, filled-in command history, secrets.yaml or unrelated system tables.

If a query times out, or reports an unsupported object, tell your AI assistant the exact error. A valid zero counter is a different result. Stop and resolve SNMP access/support before trying to compensate in dashboard YAML.

## 6. Confirm physical interface identity and direction

Tell your AI assistant which ports you believe are the WAN and switch uplink. Interface names alone are not enough evidence.

1. Keep your first counter snapshots.
2. Start a controlled internet download through a known client. While it runs, capture fresh counter snapshots using the two commands below.
3. Repeat with an upload, saving separate filenames or using a separate folder.
4. Note the time interval and which counters increased.

```sh
snmpwalk -v2c -c "COMMUNITY" -On -t 3 -r 1 DEVICE_IP .1.3.6.1.2.1.31.1.1.1.6 > in-octets-after.txt
snmpwalk -v2c -c "COMMUNITY" -On -t 3 -r 1 DEVICE_IP .1.3.6.1.2.1.31.1.1.1.10 > out-octets-after.txt
```

Run this comparison for each device you need to map. Your AI assistant should compare changes over the elapsed time, not interpret the cumulative counters themselves as a rate.

If physical link status still needs confirmation, use a safe spare LAN port for an unplug/replug observation and re-query operstatus. Keep WAN, management, Home Assistant uplinks and critical connections connected.

Record your findings. Some gateway LAN status entries may stay up with no cable; that source then cannot prove physical link state.

## 7. Collect your native Home Assistant entities

In Home Assistant open Developer Tools > Template and run:

```jinja
{% for entity_id in integration_entities('unifi') | sort %}
{% if entity_id.startswith('sensor.') %}
{{ entity_id }} | unit={{ state_attr(entity_id, 'unit_of_measurement') }}
{% endif %}
{% endfor %}
```

This inventories sensor IDs and units from the UniFi Network integration. It does not create or enable entities.

From the result, give your AI assistant the relevant gateway/switch port speed, PoE, CPU, memory and WAN latency entities. Remove unrelated personal client names before uploading it. Enable required disabled entities where available. If the output is empty, first confirm the UniFi Network integration is configured and has loaded successfully.

Have your AI assistant complete ENTITY-MAPPING.csv with your real entity IDs. The included worksheet contains 60 native references in the original panels; your available equivalents depend on your devices. Missing metrics should be explained, not fabricated.

## 8. Have your AI assistant prepare the adapted files

Before installing anything, require:

- A physical port / ifIndex / source-entity mapping based on your evidence.
- Correct WAN and switch-uplink sources and traffic directions.
- Your actual native entity IDs substituted everywhere, including triggers_update.
- Placeholder addresses or your locally supplied addresses, with credentials behind !secret.
- Complete YAML files, destinations and merge instructions.
- An explanation of unsupported metrics and exactly which cards are omitted, if any.
- Preservation of the existing four templates and the documented v1 behavior.

Use USER-GUIDE.md for file placement, package loading and dashboard registration. Merge into your existing configuration rather than replacing it. Enter your community in your own secrets.yaml. The two supplied packages share udm_snmp_community unless you deliberately change the switch reference to a separate secret.

## 9. Validate and install

Back up your configuration. Validate the adapted backend configuration before restarting Home Assistant.

First establish one representative port: verify its counters, derived traffic rate, native speed, direction and PoE reading where applicable. Then expand validation to the complete gateway and switch panels.

Check the WAN download/upload values against your controlled transfers. The 24-hour peaks need observations and do not backfill a new installation's missing past data.

Refresh YAML dashboard configuration after changing included card files. Reload frontend resources separately if the button-card resource changed.

**Known v1 behavior:** a connected but idle port can appear OFF. The supplied template uses traffic activity in its display logic; this label is not verified physical disconnection. Keep that limitation in mind when checking the result. The detailed guide lists the other inherited limitations.

## Completion checklist

- [ ] Gateway and switch SNMP tables return valid results.
- [ ] Physical ports, ifIndex values and active WAN/uplink are verified.
- [ ] Native UniFi entity mappings and units are recorded.
- [ ] button-card loads and the four template names resolve.
- [ ] Adapted configuration passes Home Assistant's check.
- [ ] One representative port passes validation before checking both panels.
- [ ] WAN transfer direction and rate conversion are correct.
- [ ] Unavailable metrics and display limitations are understood.
- [ ] Backup and rollback steps are recorded.
- [ ] Your actual secrets remain local.

The package includes everything from the shared setup needed as a starting point. Your own device observations complete the installation-specific information.

## Reference links

- [Net-SNMP snmpwalk](https://www.net-snmp.org/docs/man/snmpwalk.html)
- [Home Assistant SNMP](https://www.home-assistant.io/integrations/snmp/)
- [Home Assistant UniFi Network](https://www.home-assistant.io/integrations/unifi/)
- [button-card installation](https://custom-cards.github.io/button-card/stable/installation/)

See USER-GUIDE.md for detailed configuration references and rollback.