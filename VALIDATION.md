# Validation of sharing bundle

28 December 2026

## Recipient bundle v1.1

Added START-HERE.md, AI-SETUP-PROMPT.txt and LOCAL-DETAILS.example.md. Updated the detailed guide's entry instructions. Verified all nine YAML files are byte-for-byte unchanged from the previous sharing bundle. The recipient instructions include targeted read-only SNMP commands, local observations and the entity inventory template. They introduce no extra integrations or dashboard functionality.

## Completed checks

- Traced all template references in the three supplied Network sections.
- Included exactly four template definitions; no inheritance or other template dependencies remain.
- Confirmed all file-based include targets exist.
- Compiled all 15 JavaScript expressions in the extracted templates to check syntax.
- Checked explicit backend references and dynamically constructed traffic-rate references against package-produced sensor names.
- Identified all 60 external native UniFi entity dependencies in ENTITY-MAPPING.csv.
- Counted 193 package sensor names and 111 SNMP sensors.
- Scanned shipped YAML for personal names, camera/person entities, location prefixes, cabled overrides, remote URLs, actual host addresses and literal SNMP community values. No such disclosures found.
- Confirmed monitoring hosts remain placeholders and SNMP community fields use !secret.
- Preserved the uploaded three card sections and two monitoring package contents; extracted only the used template blocks and added installation scaffolding.

## Limits

These are dependency, text and JavaScript syntax checks. A YAML parser was unavailable in this execution environment, so this report does not claim full YAML parsing, Home Assistant schema validation or frontend rendering validation.

Run Home Assistant's configuration check before restarting. Verify native entity IDs, permissions, SNMP responses, interface identity, direction and physical-link behavior on the recipient's own equipment. The dashboard has not been deployed or tested live here.

Known inherited display limitations are documented in USER-GUIDE.md, including idle ports appearing OFF and unavailable traffic being treated as zero.

## Installation clarity review — 28 December 2026

Expanded the recipient workflow to cover community creation/reuse and matching values, secrets.yaml lookup names, computer-side tool installation, result directories, configuration-folder discovery, file access, native entity enabling, worksheet use, safe YAML merges, frontend resource registration, configuration checking and rollback. Added expected outcomes and failure actions.

Clarified current Settings > Tools paths with older Developer Tools labels. Preserved the repository owner's README wording about the recipient's (your) hardware. Updated only documentation, the AI instructions, the blank local worksheet and comments/placeholder wording in secrets.example.yaml; all seven runtime YAML files are unchanged.

The read-only SNMP commands were reviewed against the numeric OID families used by the supplied packages. Shell commands, menus and device behavior still require execution/verification in the recipient's own environment. No claim is made that every firmware exposes the same settings or metrics. This review does not substitute for a Home Assistant configuration check or physical port validation.


## UI-managed installation simplification

Removed the separate frontend dashboard-registration route from configuration.example.yaml and the installation guides. dashboard/network_dashboard.yaml is now a self-contained, paste-ready UI dashboard with the same four template definitions and three shared Network sections. The two monitoring packages and the four original component/template source files are unchanged. The mapping worksheet now includes the combined file in every native entity reference row. Configuration examples, instructions and AI prompt now describe only backend package loading and UI dashboard/resource editing.
