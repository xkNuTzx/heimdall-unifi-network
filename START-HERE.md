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

## Dashboard version

These files share selected Network panels from the original YAML dashboard. The owner's current HEIMDALL dashboard uses a later JavaScript custom-card implementation, which is not part of this repository. Follow this guide for the shared YAML panels; it does not install the current complete HEIMDALL interface.

## Before you start

Use a copy of these files; keep the downloaded originals unchanged.

1. On the GitHub repository select **Code > Download ZIP**. On Windows right-click the ZIP and select **Extract All**; on macOS double-click it. Open the extracted folder.
2. Sign in to your own Home Assistant and UniFi console as a user allowed to configure them. The instructions below act on your devices, not the devices of the person who shared this repository.
3. Read this guide on GitHub if your text editor does not display Markdown formatting. Code blocks are text to copy; do not copy the surrounding triple-backtick markers.
4. Locate Home Assistant's installation type and configuration directory: **Settings > System > Repairs > three-dot menu > System information**. Record them in your private worksheet.
5. For Home Assistant OS, create a backup in **Settings > System > Backups** and confirm it completed. Keep a separate copy of configuration.yaml, secrets.yaml and any dashboard files you will edit. For Container, back up its mounted configuration directory using your existing host backup method.
6. Do not proceed to file editing until you can find the folder that already contains configuration.yaml. In this guide that folder is called /config. An editor may label the same folder /homeassistant. Do not create an extra config folder inside it.

### Terms used in these instructions

| Term | Meaning here |
| --- | --- |
| Management IP | The address used to reach the gateway or switch itself; find it by selecting the device in UniFi Network > Devices. |
| Community string | A separate SNMP v2c access credential chosen/configured in UniFi. It is not your UniFi login password. |
| Secret key | A lookup name in Home Assistant, such as udm_snmp_community; this name is different from the credential value. |
| Entity ID | Home Assistant's exact identifier, for example sensor.usw_port_1_in_bytes. A display name is not necessarily its ID. |
| OID / ifIndex | An SNMP metric identifier / the final interface index used in the queried tables. |
| Terminal | The command window on your own computer. The SNMP commands below are not Home Assistant YAML. |
| Package | A backend Home Assistant YAML file; it belongs under the configured package loader, not in a dashboard card. |
| Resource | The browser module registration that lets Home Assistant load custom:button-card. |

If your installation or menus differ, give your AI assistant the version and a redacted screenshot of that specific screen. It must resolve that difference before asking you to continue; it must not invent a menu or address.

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

## 3. Connect the integration, then configure COMMUNITY

### 3.1 UniFi Network integration

If the integration is already connected and shows your devices, keep it. Otherwise open **Home Assistant > Settings > Devices & services > Add integration**, search for **UniFi Network**, and follow its setup form.

Use your controller's address and a supported **local UniFi account**. Its username/password are separate from SNMP. The [official integration guide](https://www.home-assistant.io/integrations/unifi/#local-user) describes current account creation; menus and available roles depend on your console. Do not substitute a cloud-only SSO login or invent a local account if your management setup prevents one. Resolve account access before continuing with native-dependent metrics.

To create a local account where your console supports it: open the console's **People** page, choose **Add New Person** (older versions: Create New), select the administrator/account type, enter a dedicated local username and password, and select **Local Account Only**. Use a custom role limited to the needed Network monitoring access; Home Assistant documents a broader Full Admin/Full Management role for full integration functionality, but these cards themselves are read-only. OS/Control Plane privileges are not needed by these panels. If the role names differ, use the linked official guide for your version and confirm the intended permissions before saving. Keep these login credentials local and separate from the SNMP community.

Confirm that your gateway and switch appear in the integration's device list. A successful SNMP test alone will not create these native entities.

### 3.2 Choose or retrieve your SNMP community in UniFi

The word **COMMUNITY** in the commands is a placeholder. Replace it locally with the SNMP community configured on the target device. It is not a username, Wi-Fi name, Home Assistant secret key, or your normal UniFi login password.

1. Open your UniFi console, select the correct site, then open the **Network** application.
2. Open **Settings > CyberSecure > Traffic Logging**, then the **SNMP** section, as described in [Ubiquiti's instructions](https://help.ui.com/hc/en-us/articles/33502980942615-SNMP-Monitoring-in-UniFi-Network). On older versions use Settings search for SNMP. If you cannot find it, have your AI assistant check your actual Network version rather than guessing.
3. If SNMP is already used by another monitoring system, reuse its configured read-only community if you are authorized to do so. Changing it would also require updating those other pollers.
4. If you are configuring it for the first time, enable **v1/v2c** and choose your own long random community. For straightforward command quoting, use at least 20 random letters and digits, generated and kept locally. Do not use the factory default public.
5. Enter that value in the community field and apply/save the changes. Use read-only access where a permission option is exposed.
6. Record the value in your private password manager or local secrets file, not in the worksheet you will upload.
7. Check the gateway and switch independently. Controller settings do not guarantee both devices expose the required tables. If only SNMP v3 is available, stop: the supplied v2c configuration needs an explicit adaptation.

**Expected result:** you know which community value each target is configured to accept. The characters and letter case must match exactly. There must be no accidental leading/trailing spaces.

### 3.3 Use the SAME value in all three places

| Place | What goes there |
| --- | --- |
| UniFi SNMP v1/v2c community field | Your chosen actual SNMP community value |
| snmpwalk command after -c | The same value, replacing COMMUNITY inside the double quotes |
| Home Assistant secrets.yaml | The same value assigned to udm_snmp_community |

The key udm_snmp_community is just Home Assistant's label for looking up that value. **Do not put the text udm_snmp_community after -c unless that literally is the community you configured.**

In the configuration directory containing configuration.yaml, open the existing secrets.yaml. If it does not exist, create a plain-text file named exactly secrets.yaml beside configuration.yaml. Add this entry without deleting existing secrets:

```yaml
# Replace the quoted placeholder LOCALLY with the value configured in UniFi.
udm_snmp_community: "REPLACE_WITH_YOUR_UNIFI_SNMP_COMMUNITY"
```

Leave this line in the supplied monitoring packages as written:

```yaml
community: !secret udm_snmp_community
```

Do not put quotes around the entire !secret expression. Do not create an include for secrets.yaml: Home Assistant resolves the lookup automatically. This keeps the value separate from the shared YAML; it does not encrypt the secrets file.

Both supplied packages use udm_snmp_community. If your gateway and switch accept different communities, keep the gateway entry, add a second actual value locally, and replace every community reference in usw_monitoring.yaml:

```yaml
# Additional entry in secrets.yaml, only if the switch has a different value.
usw_snmp_community: "REPLACE_WITH_YOUR_SWITCH_SNMP_COMMUNITY"
```

```yaml
# In every SNMP sensor in usw_monitoring.yaml in that case:
community: !secret usw_snmp_community
```

For switch commands, use the switch's actual value. A separate key name alone does not change the community configured on the switch.

### 3.4 Allow the two polling sources to reach the devices

Your test computer and Home Assistant are separate polling sources. Each needs network access to each target on **UDP 161**. If they are on different VLANs, have the network administrator allow those specific source-to-target queries and replies. A successful ping or web login does not prove UDP 161 is reachable.

Keep SNMP v2c on trusted networks; its community is not encrypted in transit. Do not expose UDP 161 to the internet. Keep actual values out of GitHub, screenshots and the AI chat.

## 4. Install and check snmpwalk on YOUR computer

Run queries from a computer that can reach the management addresses. You do not need to SSH into the gateway or install these tools in Home Assistant.

Choose only your operating-system section. If you have no permission to install software, ask your own computer administrator; do not bypass that restriction.

### macOS

1. Open **Applications > Utilities > Terminal**.
2. Run the following to check whether a usable copy already exists:

```sh
snmpwalk -V
```

3. If a version is printed, continue. If the command is missing, use [Homebrew's official installation instructions](https://brew.sh/) if Homebrew is not already installed, then run:

```sh
brew install net-snmp
```

4. Homebrew's copy may not be on the normal command path. Enable it for this Terminal session and check it:

```sh
export PATH="$(brew --prefix net-snmp)/bin:$PATH"
snmpwalk -V
```

Repeat the export line in a new Terminal session if necessary. [Formula reference](https://formulae.brew.sh/formula/net-snmp).

### Ubuntu / Debian

Open Terminal and run:

```sh
sudo apt update
sudo apt install snmp
snmpwalk -V
```

The sudo password is your computer's local login password, not the SNMP community. Typed password characters may not be shown. Package-manager questions may require confirmation. **Expected result:** snmpwalk prints a version. You need the client tools, not a new snmpd server.

### Windows

PowerShell by itself does not provide snmpwalk. One supported route is Ubuntu under Windows Subsystem for Linux (WSL); the SNMP commands then run inside Ubuntu.

1. If Ubuntu under WSL is already installed, open **Ubuntu** from Start and use the Ubuntu commands above.
2. Otherwise follow [Microsoft's WSL installation guide](https://learn.microsoft.com/en-us/windows/wsl/install). On a supported Windows 10/11 computer its standard install command, run in an administrator PowerShell window, is:

```powershell
wsl --install -d Ubuntu
```

3. Restart Windows if instructed. Open Ubuntu and finish its first-run local username/password setup.
4. In the **Ubuntu window**, run the Ubuntu package commands above. Do not paste apt commands into PowerShell.
5. If WSL installation is unsupported or restricted on your computer, stop and have your AI assistant help select a suitable local SNMP client instead of assuming these commands will work.

Do not enable Windows' SNMP Service merely to run these queries; the task needs a client utility on the test computer.

### Create result folders and open the right working directory

In the macOS Terminal or Ubuntu/WSL shell used for snmpwalk, run:

```sh
mkdir -p "$HOME/heimdall-snmp/gateway" "$HOME/heimdall-snmp/switch"
cd "$HOME/heimdall-snmp/gateway"
pwd
```

**Expected result:** pwd ends with heimdall-snmp/gateway. Your first six output files will be written there. Later, use the following before running the switch queries:

```sh
cd "$HOME/heimdall-snmp/switch"
pwd
```

To view the current result folder, run **open .** on macOS, **explorer.exe .** from Ubuntu/WSL on Windows, or open the printed path in your Linux file manager. Open .txt results with a plain-text editor.

## 5. Collect six targeted tables from each device

Use the gateway result directory created in section 4. Run pwd to check that you are in that directory before writing the first six files.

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

Then run cd "$HOME/heimdall-snmp/switch" in the same terminal and repeat all six commands using the switch address and its community. Keep the two result sets separate. Record any terminal errors as well: error messages may not be captured by these output-file redirects.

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

### Read the result before proceeding

A successful interface-name result resembles the following **illustration only**:

```text
.1.3.6.1.2.1.31.1.1.1.1.3 = STRING: eth0
```

Here 3 is an example ifIndex, not a proven physical port number. Your names and indexes can differ. Numeric OIDs avoid requiring you to install MIB definition files.

| Result | What to do next |
| --- | --- |
| Several OID/value rows | Keep them and continue with the remaining tables. |
| Timeout / no response | Check target IP, v2c setting, exact community, UDP 161 path and device support. A wrong community can also cause a timeout. |
| No Such Object / No Such Instance / no supported rows | Report the exact output; verify that this device exposes that table. Do not turn the error into zero. |
| An empty output file | Check the terminal for errors; the redirects above do not capture all errors. |
| Valid counters all zero | Generate traffic on the intended interface, then compare snapshots. |
| Command not found | Complete the tool installation/path check in section 4. |

Do not enter your gateway IP as the switch target unless that really is the switch's own management address. Replace DEVICE_IP and COMMUNITY in **every** command before running it. Leave the numeric OID unchanged at this discovery stage. Keep the quotes around the credential, but do not include the placeholder word COMMUNITY or quotes as part of the actual value.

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

In Home Assistant open **Settings > Tools > Template** (older versions: Developer Tools > Template), paste the following into the template editor, and copy its rendered result:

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

### Find, enable and copy the actual IDs

1. In **Settings > Devices & services > Entities**, filter to the UniFi Network integration.
2. Include disabled entities in the table filters. Find the relevant device/port speed or PoE entity.
3. Open that entity's settings and enable it if it exists but is disabled. Save; wait for the integration to populate it. If the entity does not exist, report that instead of creating a made-up ID.
4. Copy its **Entity ID** from the settings. To inspect a loaded entity's state and unit, use **Settings > Tools > States** (called Developer Tools > States on older versions).
5. Use a port's negotiated speed entity, not its current bandwidth or a client's link speed. Device CPU/memory should refer to the gateway/switch, not the Home Assistant host.
6. Latency and other source-specific metrics may not be available on your installation. These packages do not create them. Your assistant must map a real equivalent or explicitly remove its card; it must not add another integration automatically.

Open ENTITY-MAPPING.csv with a spreadsheet application or plain-text editor. Keep the example_entity_id column intact; put the corresponding real ID in your_entity_id. Each referenced_in cell lists the files needing that replacement. Replace the full ID in all those files, including variables and triggers_update.

Only send the relevant sensor IDs and units to your assistant. Do not send a full States dump or change a state in Tools as a substitute for fixing the source.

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

## 9. Place files, merge configuration and validate

### 9.1 Open your real Home Assistant configuration folder

For **Home Assistant OS**, use an existing file editor. If you need one, open **Settings > Apps > Install app**, select **File editor**, install/start it and open its web interface. Older releases call Apps "Add-ons". Locate the directory containing configuration.yaml; File editor may call it /homeassistant while Home Assistant calls it /config.

For **Home Assistant Container**, edit the host directory mounted as /config in your existing container configuration. A folder on your laptop is not that mounted directory unless you have connected it through an established share/editor. If you cannot identify the mount, have your assistant resolve it from your own redacted deployment configuration first.

Use a plain-text editor, not a word processor. Create directories with the editor/file manager's create-folder function. Use its upload function to transfer a file from the extracted working copy, or create a file with exactly the stated name and paste its entire contents. Save each file. Check that an editor has not added .txt to a .yaml filename.

### 9.2 Copy only the adapted runtime files

| Source | Destination relative to your configuration folder |
| --- | --- |
| packages/udm_monitoring.yaml | packages/udm_monitoring.yaml |
| packages/usw_monitoring.yaml | packages/usw_monitoring.yaml |
| dashboard/network_dashboard.yaml | dashboard/network_dashboard.yaml |
| dashboard/network_templates.yaml | dashboard/network_templates.yaml |
| dashboard/udm_ports.yaml | dashboard/udm_ports.yaml |
| dashboard/usw_ports.yaml | dashboard/usw_ports.yaml |
| dashboard/wan.yaml | dashboard/wan.yaml |

Create packages and dashboard if absent; merge into existing folders rather than replacing them. Copy individual files, not the enclosing GitHub download folder. Keep the four dashboard includes beside network_dashboard.yaml. If files with these names already exist, back them up and resolve the overlap before overwriting them.

Keep documentation, example files, worksheets and SNMP output on your computer; they do not need to be copied into Home Assistant.

Search both monitoring files for 192.168.X.X. Replace all occurrences in the UDM file with the gateway management address, and all in the USW file with the switch management address. The placeholder must not remain as a live host value.

### 9.3 Merge backend and dashboard registration

Open your existing configuration.yaml. Find homeassistant and lovelace at the left margin. Add only missing child entries; do not create a second top-level key. Leave existing default_config, automations, themes and other settings intact.

For a configuration with no existing homeassistant or lovelace sections, these are complete new blocks:

```yaml
homeassistant:
  packages: !include_dir_named packages

lovelace:
  dashboards:
    unifi-network:
      mode: yaml
      title: UniFi Network
      icon: mdi:network
      show_in_sidebar: true
      filename: dashboard/network_dashboard.yaml
```

If those sections already exist, this example shows how to **preserve** their existing children while adding the new ones. Use your own existing values; do not copy the illustrative existing-home entry:

```yaml
homeassistant:
  name: Existing home
  packages: !include_dir_named packages

lovelace:
  resource_mode: storage
  dashboards:
    unifi-network:
      mode: yaml
      title: UniFi Network
      icon: mdi:network
      show_in_sidebar: true
      filename: dashboard/network_dashboard.yaml
```

If packages or dashboards are themselves loaded by an include, or packages is an inline mapping, keep that method and have the assistant show the merge in that included file/mapping. Do not replace an existing loader with the example. Use spaces, not tabs; indentation is meaningful. A line starting with # is a comment.

Check secrets.yaml using section 3.3. The actual value belongs there, not in the shared monitoring files. Do not copy secrets.example.yaml over your complete secrets.yaml.

### 9.4 Install and register button-card

If custom:button-card already works in another dashboard, reuse its existing resource registration.

Otherwise either install button-card through an already configured HACS, or use this manual route without installing HACS:

1. Open [the official button-card releases](https://github.com/custom-cards/button-card/releases).
2. Expand the chosen stable release's Assets and download the built **button-card.js** asset. Do not use Source code (zip).
3. Create www inside your Home Assistant configuration folder if absent, then copy the asset to **www/button-card.js**. This is the Home Assistant folder, not a www folder beside the ZIP on your laptop.
4. If www was newly created, restart Home Assistant after the configuration check below before testing its URL.
5. Register **/local/button-card.js** as a **JavaScript module**. With storage-managed resources, go to **Settings > Dashboards > three-dot menu > Resources > Add resource**; some versions need Advanced mode in your user profile to show this. With YAML-managed resources, add the entry under the existing lovelace resources list as shown in USER-GUIDE.md. Do not switch resource modes or replace other resources just to add one module.
6. For HACS use its actual registered URL instead; do not register the same module twice.

Opening your own Home Assistant address followed by /local/button-card.js should return JavaScript, not a 404 page or login HTML. A successful URL alone does not register the module.

### 9.5 Check, restart and inspect the first port

1. Save all files.
2. Open **Settings > Tools > YAML**, then **Check configuration** under Check and restart. Older versions use Developer Tools > YAML. If you cannot find it, sign in as an administrator and check the current menu label for your installed version.
3. If validation fails, do not restart. Fix the reported file/line and check again. Missing secrets, duplicate keys and indentation are common causes.
4. After a successful check, use the Home Assistant restart option. Restart Home Assistant itself; a full host reboot is not required for these packages.
5. After it comes back, inspect one raw counter and its derivative under **Tools > States**, giving it several five-second polls to produce a rate. Confirm the exact generated entity IDs before assuming the cards are wrong.
6. Open **UniFi Network** from the sidebar. If absent, check the lovelace dashboard registration and restart result.
7. Verify that one known connected port shows the correct source, negotiated speed and optional PoE value. Validate traffic while a transfer runs. Do not use an idle OFF label as proof of disconnection.
8. Expand verification to the other ports and WAN, using the detailed guide's validation table. The backend configuration check does not validate all frontend templates or physical mappings.

For later dashboard-file edits, open the dashboard menu and use its configuration **Refresh** action. For frontend module changes, reload dashboard resources and refresh the browser. They are different operations.

### 9.6 If installation fails

Read **Settings > System > Logs** for backend failures. Remove secrets from any excerpt before sharing it. For missing button-card/template errors, check the resource URL, type, dashboard-root template include and file placement.

If Home Assistant still opens, restore the backed-up configuration blocks, move only these newly added packages out of the loaded packages folder, check configuration and restart. If it does not open, restore the backed-up files using the same editor/share/host file access you established before installation, or your normal backup recovery route. Do not remove a package loader or resource needed by other configurations.

### Success criteria

A controlled transfer changes the intended counters; derived WAN rates use B/s × 8 / 1,000,000; directions match upload/download; native speed/PoE mappings are real; the panel opens without missing-resource/template errors. Peaks describe samples collected since installation, up to 24 hours, and do not invent prior history.

## Completion checklist

- [ ] The same actual community is configured in UniFi, the relevant commands and local secrets.yaml.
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


- [Home Assistant configuration files](https://www.home-assistant.io/docs/configuration/)
- [Home Assistant secrets](https://www.home-assistant.io/docs/configuration/secrets/)
- [Home Assistant OS common tasks](https://www.home-assistant.io/common-tasks/os/)
- [Homebrew Net-SNMP](https://formulae.brew.sh/formula/net-snmp)
- [Ubuntu SNMP tools](https://packages.ubuntu.com/noble/snmp)
- [Microsoft WSL installation](https://learn.microsoft.com/en-us/windows/wsl/install)

See USER-GUIDE.md for detailed configuration references and rollback.