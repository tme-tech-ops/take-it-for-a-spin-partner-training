# Dell Automation Platform (DAP) "Take It For a Spin" Hands-On Training

## Student Module Guide

### About This Guide

This guide accompanies the instructor-led DAP hands-on session for Partners, ISVs (Independent Software Vendors), and GSIs (Global Systems Integrators). Each module follows the same pattern: your instructor explains the topic, demonstrates it, and then you complete the steps yourself.

Use this guide alongside the instructor's walkthrough. It does not cover everything discussed in class and is not intended for use on its own.

The modules run in a simulator built from a live DAP environment, so the screens and workflows match the real product.

The training covers the DAP Portal (Home, Assets, Catalog, Identity Management), the Orchestrator Dashboard, Orchestrator Administrator settings (System Settings, Entitlement, Security, Plugins, Support, Proxy Servers, Updates), multi-asset Inventory & Infrastructure (Private Cloud, Edge, AI, Storage, Network, External Connection, Free Pool), the Blueprints Catalog, end-to-end blueprint deployment, and deployment monitoring. Special emphasis is placed on PowerStore storage onboarding and lifecycle management, PowerEdge onboarding, External Connection options (vCenter/Import to NativeEdge), and the Dell Private Cloud plugin showcase via vSphere.

### Revisions

| Version | Date | Description |
| --- | --- | --- |
| 0.1 | 04-Aug-2026 | Initial draft |
| 0.2 | 04-Aug-2026 | Retargeted for Partners, ISVs, and GSIs; updated abstract and "What's next" section |
| 0.3 | 11-Aug-2026 | Added PowerStore health check and OS update steps to Module 4 (now Infrastructure Inventory) |
| 0.4 | 28-Aug-2026 | Swapped Module 2 (Infrastructure Inventory) and Module 3 (Identity Management) order |
| 0.5 | 28-Aug-2026 | Renamed Module 2 to "Orchestrator Administrator" with expanded tab coverage; added simulator note to abstract |
| 0.6 | 28-Aug-2026 | Added student prerequisites with link to Partner-Access-Demo-Center.pdf; added module guide placement note |
| 0.7 | 28-Aug-2026 | Added PowerStore and PowerEdge onboarding prerequisites to Module 1 (now Platform Overview) |
| 0.8 | 28-Aug-2026 | Added External Connection, PowerStore Manager link, and Dell Private Cloud plugin demonstration to Module 4 (now Inventory & Infrastructure) |
| 0.9 | 28-Aug-2026 | Replaced specific vCenter connection name with a generic vSphere reference |
| 1.0 | 08-Oct-2026 | Updated for accuracy against the latest releases |
| 1.1 | 09-Oct-2026 | Restructured modules into parts; added module overview, key terms, note-taking tables, and checkpoint questions; tightened wording |
| 1.2 | 15-Oct-2026 | Reconciled module structure with Instructor guide: split Module 1 into separate Platform Overview and Orchestrator Dashboard modules; renumbered to 7 modules to align with Instructor agenda |
| 1.3 | 08-Dec-2026 | Updated for the DAP 2.1.1.3 simulator: Portal Home headings and cards, Orchestrator Administration menu, Network chip, PowerStore versions and side panel, blueprint and deployment columns, `DPC_vSphere_Cluster_Deploy` wizard pages, Blueprint Assist in the Studio desktop |

### Disclaimer

The information in this publication is provided "as is." Dell Inc. makes no representations or warranties of any kind with respect to the information in this publication, and specifically disclaims implied warranties of merchantability or fitness for a particular purpose.

This is a simulated environment populated with placeholder data for demonstration purposes only. The data does not reflect actual pricing or configurations and should not be used as such. Changes you make in the simulator (creating, updating, or deleting items) do not alter the baseline data.

© 2026 Dell Inc. or its subsidiaries. All Rights Reserved. Dell, EMC, Dell Technologies and other trademarks are trademarks of Dell Inc. or its subsidiaries. Other trademarks may be trademarks of their respective owners.

---

## Before the Session

- Read [Partner-Access-Demo-Center.pdf](../docs/Partner-Access-Demo-Center.pdf) for instructions on accessing and navigating Dell Demo Center.
- Make sure you have a Dell Demo Center account. If not, create one at `https://democenter.dell.com/` before the session.

---

## Accessing the Module

1. Go to `https://democenter.dell.com/` and click **Customer Sign In**.
2. Sign in with your Demo Center account.
3. Open the DAP "Take It For a Spin" room using the URL your instructor provides.
4. From the list of Hands-On Labs, launch the lab your instructor specifies.

The lab opens on the DAP Portal **Home** page. A tab strip runs along the top of the lab:

| Control | What it does |
| --- | --- |
| **Portal / Orchestrator** tab | The DAP Portal, and the Orchestrator when you open it from the Portal. Most modules happen here. |
| **Desktop** tab | A simulated Windows workstation with a terminal, Visual Studio Code, and shortcuts to other consoles. |
| **Sites** tab | A view of the physical estate and FIDO Device Onboarding. |
| **SaaS / On-Premises** switch | Shows the SaaS or On-Premises experience. Leave it on **SaaS** unless your instructor says otherwise. |
| **Populated / Empty** switch | Shows a populated estate or an empty one. Leave it on **Populated**. |

Your instructor will orient you within the lab environment.

---

## Module Overview

| Module | Topic | Hands-on time |
| --- | --- | --- |
| 1 | Platform Overview (Home, Assets, Catalog, Identity Management cards) |
| 2 | Orchestrator Dashboard |
| 3 | Orchestrator Administrator (System Settings, Entitlement, Security, Plugins, Support, Proxy Servers, Updates) |
| 4 | Inventory & Infrastructure deep dive |
| 5 | Blueprints Catalog |
| 6 | Deploy a Blueprint (guided lab) |
| 7 | Monitor & Manage Deployments |

### Key Terms

| Term | Meaning |
| --- | --- |
| **Portal** | The DAP entry point for Assets, Catalog, and Identity Management |
| **Orchestrator** | Where inventory, blueprints, and deployments are managed day to day |
| **Blueprint** | A deployable automation package that defines infrastructure or software and how to install it |
| **Offer Blueprint** | A blueprint for a specific product or configuration that you deploy directly |
| **Utility Blueprint** | A blueprint that sets up or maintains shared infrastructure, such as onboarding, node restore, or VM import |
| **Deployment** | An instance of a blueprint, created when you deploy it |
| **Free Pool** | Servers that are online and ready for provisioning but not yet assigned to a cluster |
| **External Connection** | A connection to an existing external platform, such as Kubernetes or vCenter |

---

## Module 1: Platform Overview (Home, Assets, Catalog, Identity Management cards)

**Goal:** Orient yourself to the DAP Portal landing page and its three pillars.

1. Start on the Portal **Home** page, where the lab opens.
2. Under **Explore the Portal**, locate the three pillar cards:

   | Card | Purpose |
   | --- | --- |
   | **Assets** | Onboard and monitor all of your Dell hardware from a centralized location |
   | **Catalog** | Access a curated library of validated blueprints and plugins |
   | **Identity Management** | Manage users and user access for the Portal and Orchestrator |

   You may also see **Licenses** and **Tag Library** cards in the same section.

3. Below them, under **Manage Your Infrastructure**, note the **Orchestrator** card. You will use it in Module 2.
4. Follow along as your instructor walks through the Catalog, Identity Management, and Asset onboarding.

**Onboarding prerequisites to note:**

- **PowerStore:** A dedicated local PowerStore account with the Storage Administrator role, and TLS trust with the PowerStore management certificate.
- **PowerEdge:** Servers are onboarded as individual assets. The Orchestrator or an Orchestrator Proxy needs network connectivity to each server's iDRAC. The exception is FIDO Device Onboarding (FDO), which your instructor will cover.

**Checkpoint**

- Locate all three pillar cards (Assets, Catalog, Identity Management).
- Find the **Orchestrator** card under **Manage Your Infrastructure**.

---

## Module 2: Orchestrator Dashboard

**Goal:** Read platform health at a glance from the Orchestrator Dashboard.

1. Under **Manage Your Infrastructure**, click the **Orchestrator** card. The Orchestrator opens in the same tab.
2. Review each area of the Dashboard:
   - **Alerts (last 24 hours):** Counts by severity (Critical, Error, Warning, Information). Click a count to open the matching alerts.
   - **Events:** A running log of Orchestrator activity.
   - **Infrastructure and Deployments:** Rings showing asset states (Online, Processing, Disconnected, Maintenance, Updating) and deployment states (Completed, In Progress, Cancelled, Failed).
   - **Rules and Tags:** Two tabs, **Rules** and **Resource Tags**. Rules may be empty in the lab environment.
3. Click **View All** next to **Events** to open the full log, then return to the Dashboard.

**Checkpoint**

- How many assets are Online?
- How many deployments are Completed?

---

## Module 3: Orchestrator Administrator (System Settings, Entitlement, Security, Plugins, Support, Proxy Servers, Updates)

**Goal:** Learn where the Orchestrator's key administrative settings live.

1. In the Orchestrator's left navigation, expand **Administration** (the gear icon).
2. Your instructor will step through each menu. Use the table below to note what the key menus are for:

   | Menu | What it is used for |
   | --- | --- |
   | **Entitlement** | |
   | **Plugins** | |
   | **Support** | |
   | **Proxy Servers** | |
   | **Updates** | |

3. Open the remaining menus (**System Settings**, **Security**, **Hardware Enablement Kits**, **NativeEdge Policies**) and identify the purpose of each.

> **Note:** The gear icon at the top right of the Portal opens the **Portal** Settings (Identity Management, Entitlement, Audit Log, Tag Library), which are separate from the Orchestrator's Administration menus. **Proxy Servers** appears in the SaaS experience only.

**Checkpoint:** Which menu would you use to:

- Check license status?
- Install or update a plugin?
- Configure security settings?
- Gather information for a support case?

---

## Module 4: Inventory & Infrastructure Deep Dive

**Goal:** Filter onboarded infrastructure by type, drill into a host, and review a PowerStore storage cluster.

### Part A: Filter the Inventory

1. In the left navigation, expand **Inventory** and select **Infrastructure**.
2. Click each filter chip and watch how the grid changes: **All**, **Private Cloud**, **Edge**, **AI**, **Storage**, **Network**, **External Connection**, **Free Pool**.
3. Select **Network** and note the PowerSwitch switches.
4. Select **External Connection** and note the Kubernetes and vCenter connections.
5. Select **Free Pool**. These servers are online and ready for provisioning but not yet assigned to a cluster.

### Part B: Drill Into a Host

6. Select **Private Cloud**. The clusters include VMware Cloud Foundation (VCF), VMware vSphere, Nutanix, Red Hat OpenShift, and Azure Local.
7. Click the expand arrow (`>`) next to a cluster (for example, `demo-ntx01`) to show its member hosts, including service tags and device models.
8. Click a host's name to open its details page in the Orchestrator. Review its tabs, then return to the **Infrastructure** grid.
9. Click a cluster's row and locate the **Launch Dell Private Cloud** link. It opens the cluster's native management console (for example, Prism for Nutanix or the vSphere Client for VMware). Your instructor will demonstrate it.

### Part C: Review PowerStore Storage

10. Select **Storage** and click the row of a PowerStore system (for example, `demo-powerstore01`) to open its side panel.
11. Note the model, the status, and the **Current OS Version** (`demo-powerstore01` runs PowerStoreOS 3.6.1.2).
12. Click **Run Health Check** and note the available checks: the **Pre-Update Health Check (PUHC)** and any installed **Health Check packages**. The PUHC must pass before the OS update can be applied.
13. Click **Update** and review **Available Updates**. Note which PowerStoreOS release is offered (`demo-powerstore01` is offered 4.4.0.0).
14. Locate the **PowerStore Manager** link in the side panel. It opens the native PowerStore management interface.

**Instructor demonstration:** Your instructor will show the Dell Private Cloud plugin in vSphere, covering the **Dashboard**, **System**, **Hosts**, **Physical View**, **Settings**, **Updates** (with **Compliance**, including zero-day patching), **Security**, and **Support** views. All Dell Private Cloud outcomes provide the same views, so administration is consistent across platforms.

**Checkpoint**

- Name at least three of the seven infrastructure categories.
- What is a Free Pool asset?
- What types of External Connection are listed?
- Where is the PowerStore Manager link?
- Where do you find PowerStore health status and OS update information?

---

## Module 5: Blueprints Catalog

**Goal:** Tell Offer Blueprints and Utility Blueprints apart before deploying one.

1. In the left navigation under **Inventory**, select **Blueprints**.
2. On the **Offer Blueprints** tab, review the grid columns: Name, Status, Revision, Type, Deployment Type, Revision Date, Deployments, Created By, Created, Tags.
3. Look at the **Type** column. It shows who validated each blueprint: **Dell Validated**, **ISV Validated**, **Studio** (built with Dell Automation Studio), or **Not Dell Validated**.
4. Open the **Utility Blueprints** tab. These set up or maintain shared infrastructure, such as onboarding, node restore, or VM import. They have their own **Deploy** button, and the **Parent Revision** column shows which revision they belong to.
5. Return to the **Offer Blueprints** tab. You will deploy one of these in Module 6.

**Checkpoint**

- What is the difference between an Offer Blueprint and a Utility Blueprint?
- Find an Offer Blueprint whose Type is **Dell Validated** and one whose Type is **Studio**.

---

## Module 6: Deploy a Blueprint (guided lab)

**Goal:** Deploy a blueprint end to end using the Deploy wizard, and watch it run.

1. On the **Offer Blueprints** tab, select the blueprint your instructor assigns (for example, `DPC_vSphere_Cluster_Deploy`) and click **Deploy**.
2. **Deployment Name:** A name is filled in automatically. Change it if you like, and make a note of it for Module 7. Click **Next**.
3. **Input pages:** The inputs are split across one page per group. For `DPC_vSphere_Cluster_Deploy` these are **DPC License**, **Storage**, **Network Services**, **Artifact Source**, **VMware vCenter**, **Hosts**, **Dell Private Cloud VM**, and **Virtual Network**. Every input is already filled in. Required fields are marked with `*`; hover over the `ⓘ` icon next to a field for its description. Leave the values unless your instructor tells you otherwise, and click **Next** on each page.
4. Review the **Summary** and click **Deploy**.
5. Open the new deployment and select **Logs**. Follow the log output while it runs. The execution graph appears when the execution finishes.

**Checkpoint:** Your deployment appears in the Deployments list. Its status shows **Deployed** or **In Progress**, depending on the target and the simulation.

---

## Module 7: Monitor & Manage Deployments

**Goal:** Read deployment status and trace a failed deployment to the step that caused it.

1. Go to **Inventory > Deployments**.
2. Find your deployment by name.
3. Review the columns: Name, Target, Created, Status, Drift, Blueprint Name, Revision, Type, Deployments (number of sub-deployments), Last Updated, Tags.
   - **Status** shows values such as Deployed, In Progress, Failed Install, and Uninstalled.
   - **Drift** shows whether the deployed resources still match the blueprint: Drifted, No Drift, or Not Scanned.
   - **Revision** shows which blueprint version the deployment used.
4. Click your deployment's name to open its Logs and review its execution graph.

**Checkpoint**

- What is your deployment's current status?
- Which blueprint and revision was it deployed from?

---

## Summary

You have completed the DAP hands-on session and worked through the core workflow:

**Platform Overview > Orchestrator Dashboard > Orchestrator Administrator > Inventory & Infrastructure > Blueprints Catalog > Deploy > Monitor & Manage Deployments**

### What's Next?

- **Partners:** Product-specific deployment scenarios, plus customer demo and positioning guidance.
- **ISVs:** Authoring and publishing your own blueprints with Blueprint Assist, and versioning your Catalog listing. You can try Blueprint Assist in this lab: open the **Desktop** tab and follow **Instructions.txt** on the desktop. It starts by installing Blueprint Assist from the Downloads folder, then connects the `dap-bpa` CLI to the Orchestrator.
- **GSIs:** Day-2 operations (updates, drift detection, reinstall), RBAC and multi-tenant standardization, and automation with Rules and Tags.
