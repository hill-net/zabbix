<h1 align="center">Zabbix - Open Source Infrastructure Monitoring for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-2563eb?style=flat&labelColor=1f2328" alt="Version v1.0"></p>

<p align="center"><i>Zabbix - server monitoring, network monitoring, SNMP polling, availability tracking</i></p>

<p align="center"><img src="./assets/cover.png" alt="Zabbix on Windows, reference page banner" width="100%"></p>

<h2 align="center">🧰 Windows Install Guide</h2>

<p align="center">
  <a href="https://hill-net.github.io/zabbix/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Zabbix

Zabbix is an open source monitoring platform from Zabbix LLC that tracks the health and availability of servers, network devices, and applications in real time. It collects metrics through agents, SNMP, IPMI, and web checks, then triggers alerts against user-defined thresholds.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | 2 cores | 4 cores or more |
| RAM | 4 GB | 8 GB |
| Network | 100 Mbps LAN link | 1 Gbps LAN link |
| Storage | 20 GB free disk | 100 GB SSD |
| Database | MySQL 8.0 or PostgreSQL 13 | PostgreSQL 15 with TimescaleDB |

## Recipes

### Recipe 1: Add a Windows host and link a template

Register a monitored Windows machine so it begins reporting CPU, memory, and disk data.

1. Open **Data collection > Hosts** and click **Create host**.
2. Set **Host name**, assign a **Host group**, and add an interface of type **Agent** with the target IP.
3. In the **Templates** field, type `Windows by Zabbix agent` and select it.
4. Click **Add**, then confirm the host shows an enabled **ZBX** indicator in green.

**Gotcha:** A green ZBX indicator only proves reachability, not that items are collecting; check **Monitoring > Latest data** for fresh timestamps.

### Recipe 2: Trigger an email alert on high CPU

Wire an existing CPU threshold to an email notification action.

1. Go to **Alerts > Actions > Trigger actions** and click **Create action**.
2. Name it, then under **Conditions** add `Trigger severity` is greater than or equal to `Warning`.
3. Open the **Operations** tab, add an operation with **Send message** to **User group: Zabbix administrators**.
4. Save, then test by temporarily lowering a trigger threshold on a test host.

**Gotcha:** The default **Report problems to Zabbix administrators** media type must have SMTP details filled under **Alerts > Media types**, or actions fire silently.
​
### Recipe 3: Poll a switch over SNMPv2

Add a network switch and collect interface traffic counters via SNMP.

1. Open **Data collection > Hosts > Create host** and set the SNMP interface with the device IP and port 161.
2. Fill the **SNMP community** macro `{$SNMP_COMMUNITY}` with the correct read-only string in the host's **Macros** tab.
3. Link the template `Generic by SNMP` or a vendor-specific template.
4. Click **Test** next to the SNMP interface to confirm the device answers before saving.

**Gotcha:** A typo in the community string yields a "Timeout while connecting" error, not an authentication error, so verify the string first.
​
### Recipe 4: Create a custom item with a calculated value

Build a derived metric, such as free disk percentage, from existing collected values.
​
1. Open the target host and go to **Items > Create item**.
2. Set **Type** to `Calculated`, name it `Free disk space on C: in %`, and choose a numeric info type.
3. Enter a formula referencing existing item keys, for example `last(//vfs.fs.size[C:,free])/last(//vfs.fs.size[C:,total])*100`.
4. Set the update interval to `5m` and click **Add**.

**Gotcha:** Calculated items resolve item keys against the same host by default; prefix a key with a host name only when referencing another host.

### Recipe 5: Build a dashboard with a problem widget

Assemble a single screen showing current problems and a traffic graph.

1. Go to **Dashboards > All dashboards > Create dashboard** and name it.
2. Click **Add widget**, choose **Problems**, and set the severity filter to `Warning` and above.
3. Add a second widget of type **Graph (classic)** and pick a host and item for the graph.
4. Drag widgets to arrange them, then click **Save changes**.

**Gotcha:** Dashboards are per-user by default; set the sharing level to **Public** or a user group if other operators need to see it.

### Recipe 6: Export and import a host configuration

Move a configured host between Zabbix instances using YAML.

1. Open **Data collection > Hosts**, tick the checkbox beside the host, and click **Export**.
2. Choose **YAML** and save the generated file.
3. On the target instance, go to **Data collection > Hosts** and click **Import**.
4. Select the YAML file, review the import rules, and click **Import**.

**Gotcha:** The target instance must already contain any linked templates and host groups referenced in the file, or the import skips the host.

## FAQ

### How does Zabbix handle active versus passive agent checks?
Passive checks wait for the server to request data on port 10050. Active checks have the agent connect out to the server, which suits hosts behind NAT or a firewall.

### Can Zabbix monitor Windows services and event logs?
Yes. The Windows Zabbix agent exposes service state and event log keys, and the stock `Windows by Zabbix agent` template includes service discovery and log monitoring items.

### What database backends does the Zabbix server support?
MySQL, MariaDB, PostgreSQL, and SQLite are supported, with TimescaleDB and Elasticsearch available as optional extensions for time-series and history storage.

### How do I silence alerts during planned maintenance?
Create a maintenance period under **Data collection > Maintenance**, assign the affected hosts or groups, and choose whether to collect data without triggering actions.
​
## Notes

Zabbix is a trademark of Zabbix LLC. This page is an independent guide and is not affiliated with or endorsed by Zabbix LLC. Interface labels and menu paths reflect recent Zabbix releases and may differ slightly between major versions.

<!-- m:9f9f285470 -->
