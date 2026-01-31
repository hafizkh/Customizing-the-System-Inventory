# ⚙️ Customising Syscollector Scanning Intervals

A hands-on guide to locating, customizing, and applying Wazuh Syscollector settings — control what gets scanned, how often, and verify results in the dashboard.

[Wazuh Home](https://wazuh.com/?utm_source=ambassadors&utm_medium=referral&utm_campaign=ambassadors%20program) ·
[Wazuh Ambassador Program](https://wazuh.com/ambassadors-program/?utm_source=ambassadors&utm_medium=referral&utm_campaign=ambassadors+program) ·
[Portfolio](https://hafizkh.dev/)

---

## 📑 Table of Contents
- [⚙️ Customising Syscollector Scanning Intervals](#️-customising-syscollector-scanning-intervals)
  - [📑 Table of Contents](#-table-of-contents)
  - [1. Introduction – What is Syscollector](#1-introduction--what-is-syscollector)
  - [2. Benefits of Syscollector](#2-benefits-of-syscollector)
  - [3. Locate and Review Default Configuration](#3-locate-and-review-default-configuration)
  - [4. Set How Often Syscollector Scans](#4-set-how-often-syscollector-scans)
  - [5. Customize and Apply Syscollector Settings](#5-customize-and-apply-syscollector-settings)
  - [6. View Syscollector in the Wazuh Dashboard](#6-view-syscollector-in-the-wazuh-dashboard)
    - [6.1 System Inventory](#61-system-inventory)
    - [6.2 Detailed Inventory View](#62-detailed-inventory-view)
  - [7. Conclusion](#7-conclusion)
  - [📥 Download the Full Tutorial (PDF)](#-download-the-full-tutorial-pdf)
  - [🛰 Follow the Wazuh Weekly Tutorials](#-follow-the-wazuh-weekly-tutorials)
  - [👤 Connect with Me](#-connect-with-me)

---

## 1. Introduction – What is Syscollector

Syscollector is the Wazuh agent module that builds an inventory of each machine: hardware, OS details, installed packages, network ports, and running processes.
By default, it's **enabled**, it **scans on agent start** and then **rescans every hour**. You change all of this in the agent's config. We'll keep it simple and practical.

---

## 2. Benefits of Syscollector

Syscollector helps you:

- Keep an up-to-date record of all software and hardware assets.
- Detect unauthorized or "rogue" applications installed on systems.
- Identify open ports and services that shouldn't be running.
- Feed accurate inventory data to other Wazuh modules like vulnerability detection.

This makes it easier to maintain security compliance and spot anomalies early.

---

## 3. Locate and Review Default Configuration

The Syscollector settings live in the Wazuh **agent** configuration file. The full path of the configuration file is:

```bash
/var/ossec/etc/ossec.conf
```

**Code Snippet 1: Full path of configuration file**

Before customizing the configuration file, it is recommended to back up the config file. We can take a backup using the following command:

```bash
sudo cp /var/ossec/etc/ossec.conf /var/ossec/etc/ossec.conf.bak
```

**Code Snippet 2: Command for backup of config file**

By default, Syscollector is enabled, scans on start, and runs every hour (`1h`). From the config file (`ossec.conf`), look for the following block of code:

```xml
<!-- System inventory -->
<wodle name="syscollector">
  <disabled>no</disabled>
  <interval>1h</interval>
  <scan_on_start>yes</scan_on_start>
  <hardware>yes</hardware>
  <os>yes</os>
  <network>yes</network>
  <packages>yes</packages>
  <ports all="no">yes</ports>
  <processes>yes</processes>
</wodle>
```

**Code Snippet 3: Syscollector block from ossec.conf**

✅ This configuration shows Syscollector is enabled with a 1-hour interval and scanning triggered on agent startup.

---

## 4. Set How Often Syscollector Scans

`<interval>` is the time **between** scans. Valid units: `s` (seconds), `m` (minutes), `h` (hours), `d` (days). The common custom timings are:

```xml
<interval>30m</interval>  <!-- every 30 minutes -->
<interval>6h</interval>   <!-- every 6 hours -->
<interval>1d</interval>   <!-- once per day -->
```

**Code Snippet 4: Time interval of Syscollector**

> **Tip:** If you want to trigger an immediate scan for testing, simply restart the Wazuh agent instead of reducing the interval. The agent automatically scans on start, which is safer and avoids unnecessary resource usage.

---

## 5. Customize and Apply Syscollector Settings

Each of these tags accepts `yes` (collect) or `no` (skip). Defaults are `yes`.

| Tag | Description |
|-----|-------------|
| `<hardware>` | CPU, RAM, disks, etc. |
| `<packages>` | Installed software |
| `<ports>` | Network ports in use |
| `<processes>` | Running processes |

> **Note:** Add `all="no"` to `<ports>` to collect **only listening** ports; `all="yes"` collects **all** ports.

```xml
<!-- System inventory -->
<wodle name="syscollector">
  <disabled>no</disabled>
  <interval>1h</interval>
  <scan_on_start>yes</scan_on_start>
  <hardware>yes</hardware>
  <os>yes</os>
  <network>yes</network>
  <packages>yes</packages>
  <ports all="no">yes</ports>
  <processes>yes</processes>

  <!-- Database synchronization settings -->
  <synchronization>
    <max_eps>10</max_eps>
  </synchronization>
</wodle>
```

**Code Snippet 5: Collect essentials and listening ports**

After editing `ossec.conf`, restart the agent so changes take effect:

```bash
sudo systemctl restart wazuh-agent
```

**Code Snippet 6: Restarting the Wazuh agent**

After restarting the agent, you should soon see fresh Syscollector events arriving on the Wazuh dashboard after the new interval elapses.

---

## 6. View Syscollector in the Wazuh Dashboard

After restarting the Wazuh agent, the updated inventory data can be viewed in the **Wazuh Dashboard**.

### 6.1 System Inventory

The **System Inventory** section displays essential details such as the operating system version, CPU type, memory size, and agent identification data.

It allows administrators to verify the hardware and software configuration of each endpoint and ensure that all monitored systems are properly inventoried.

![System Inventory - Wazuh v4.14](./docs/system-inventory-dashboard.png)
*Figure 1: System Inventory - Wazuh v4.14*

### 6.2 Detailed Inventory View

The **Detailed Inventory View** provides more comprehensive information about installed packages, running processes, and network ports. This view also highlights that **Wazuh version 4.14** introduces new components and improved visualization panels, offering better visibility and easier analysis of endpoint data.

![Detailed Inventory View - Wazuh v4.14](./docs/detailed-inventory-view.png)
*Figure 2: Detailed Inventory view - Wazuh v4.14*

---

## 7. Conclusion

By customizing the Syscollector configuration and reviewing the results in the Wazuh Dashboard, administrators can maintain an accurate and up-to-date inventory of all assets. This helps:

- 🔍 Improve visibility across all endpoints
- 🚨 Detect unauthorized changes early
- 🛡 Support better system management across the network

---

## 📥 Download the Full Tutorial (PDF)

[👉 Download PDF](./Customize%20Syscollector%20inventory.pdf)

---

## 🛰 Follow the Wazuh Weekly Tutorials

This guide is part of the **Wazuh Weekly Tutorials** series to help you implement and understand real security use cases.

---

## 👤 Connect with Me

- [LinkedIn – Hafiz Javid](https://www.linkedin.com/in/hafiz-javid/)
- [Portfolio – hafizkh.dev](https://hafizkh.dev/)
