# HEIMDALL — UniFi Network dashboard
![Downloads](https://img.shields.io/github/downloads/xkNuTzx/heimdall-unifi-network/total)

Home Assistant YAML for a WAN summary and physical port panels, shared from an existing UDM Pro and USW-24-PoE setup.

**Start with [START-HERE.md](START-HERE.md).** It walks you through SNMP community setup, installing the tools, gathering interface/entity mappings, placing files and checking the result before use.

## Which dashboard version is shared?

This repository shares selected **Network sections from my original YAML dashboard**, together with their SNMP monitoring packages and required button-card templates.

My current HEIMDALL dashboard was subsequently converted to a **JavaScript custom-card implementation**. That later dashboard is not included here. Installing this repository reproduces the shared YAML Network panels, not the complete original dashboard or the current JavaScript layout.

The JavaScript expressions embedded in the supplied button-card YAML are part of the original card configuration; they are not the later standalone HEIMDALL JavaScript dashboard.

## Original YAML preview

![Original YAML Network panels](network-preview.png)

The original YAML view showing the shared WAN summary and UDM/USW port panels. The surrounding header and spacing are reference styling; the bundle contains the selected panels and their required templates. Layout depends on screen width. Values shown are from the source installation.

## Included

- WAN download/upload rates and rolling 24-hour peaks.
- UDM Pro and USW-24-PoE port grids with traffic, speed and optional PoE.
- Existing latency, CPU and memory cards.
- Two SNMP monitoring packages and four Network-only button-card templates.
- A recipient guide, [AI setup prompt](AI-SETUP-PROMPT.txt), [entity-mapping worksheet](ENTITY-MAPPING.csv) and configuration examples.

## Requirements

Home Assistant, its built-in UniFi Network integration, SNMP v2c access to the monitored devices, and custom:button-card. Verify your device support, interface indexes, WAN direction and entity IDs; the source configuration is not automatic discovery.

The supplied YAML contains placeholders for device addresses and references a locally configured secret. Enter your actual credentials only in your own Home Assistant installation.

## Get started

1. Download or clone the repository.
2. Follow [START-HERE.md](START-HERE.md).
3. If using an AI assistant, provide the supplied files and [AI-SETUP-PROMPT.txt](AI-SETUP-PROMPT.txt).
4. Collect the targeted SNMP tables and relevant native entities from your own devices.
5. Adapt and validate the backend, then paste dashboard/network_dashboard.yaml into a new UI-managed dashboard's raw editor. No frontend dashboard registration in configuration.yaml is needed.

See [USER-GUIDE.md](USER-GUIDE.md) for detailed file destinations, configuration merges, troubleshooting and rollback.

## Files

| Path | Purpose |
| --- | --- |
| packages/ | Backend SNMP, rate and statistics sensors |
| dashboard/ | Paste-ready UI dashboard plus original sections and four templates |
| START-HERE.md | Recipient workflow and local SNMP checks |
| AI-SETUP-PROMPT.txt | Copy-and-paste assistant instructions |
| ENTITY-MAPPING.csv | Blank worksheet for mapping native entities |
| LOCAL-DETAILS.example.md | Blank worksheet for local equipment details |
| configuration.example.yaml | Configuration merge example |
| secrets.example.yaml | Dummy SNMP secret example |
| VALIDATION.md | Completed static checks and validation limits |

## Known limitations

An idle connected port can appear OFF because the existing template uses traffic activity for its display. OFF is not verified physical disconnection. Missing traffic data can also resemble zero. These labels should not drive link-failure automations.

The panels are based on the source equipment's layout. Port mappings and native sensor availability need local verification. Full limitations are documented in [USER-GUIDE.md](USER-GUIDE.md).

## Validation

The sharing bundle has passed dependency checks, template-expression syntax checks and a privacy scan. It has not been validated live against the recipient's (your) hardware. Run Home Assistant's configuration check and verify a representative port before relying on the complete display. See [VALIDATION.md](VALIDATION.md).

## Reporting a problem

Include the relevant sanitized YAML, Home Assistant and device versions, the expected behavior and the observed behavior. Review attachments for personal names and credentials before sharing them.

Keep secrets.yaml, tokens, passwords, full backups, complete integration diagnostics, filled-in local worksheets and unreviewed SNMP results private.
