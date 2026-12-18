---
title: "VMSA-2026-0013 and 0012: patching vSphere Supervisor, VKS, VKr and DSM"
description: "VMSA-2026-0013 on vSphere Supervisor and VKS: inventory, ownership, workaround and upgrade order for VKr and DSM during the Christmas change freeze."
date: 2026-12-18T12:07:15+01:00
translationKey: "vmsa-2026-0013-parchear-supervisor-vks"
image: "diagrama.png"
tags: [VMware, VCF, vSphere, Kubernetes, VKS]
---

Two critical VMSAs during the Christmas change freeze, and one of them, 0013, has no patch yet, only a workaround. Here's how I'd prioritise 0012 and 0013.

![Diagram of vCenter, Supervisor, VKS, VKr and DSM and the order in which they are upgraded](diagrama.png)

ESX and vCenter patching is a well-oiled process. Supervisor, VKrs and DSM fall into a gap: infra thinks they belong to the platform team, the platform team thinks they belong to infra. Meanwhile, nobody patches them with the same urgency. And if nobody clearly owns them, nobody applies a workaround either.

What I'd check this week:

1. Inventory. Supervisor version, VKS version, the VKr of every cluster, and DSM. If it's not in the inventory, it's not in any patch cycle and it won't get a workaround.

2. A named owner. Who owns each component, and who decides when it gets upgraded? If the answer is «it depends», nobody does.

3. It's not a vCenter. Patching vCenter means updating an appliance. Upgrading Supervisor or a VKr means rolling node updates, and that affects the apps: replicas, PodDisruptionBudgets, and capacity for the new nodes. Talk to the app teams first.

4. Order. Read the VMSA first: affected versions, the workaround, and fixed versions once they exist. For 0013, the workaround is what you can apply today. When the patch ships, check the Interoperability Matrix and go: vCenter if required, Supervisor, VKS, then VKrs one cluster at a time, non-production first. DSM per its own docs.

5. Checks. Before: Supervisor and cluster health, spare capacity for the rolling update, backups. After: node and application status, not just «upgrade completed». Same with the workaround: confirm it's in place in every affected environment and that nothing broke.

6. Two critical VMSAs (0012 and 0013) during the Christmas change freeze. It doesn't have to be all or nothing. Look at real exposure: who can reach those interfaces? Apply the workarounds each VMSA provides and request a scoped exception for what's most exposed. With 0013 there's no patch to wait for, so the workaround is what goes into that exception. Anything you defer needs a written risk acceptance and a date.

And don't let the workaround become the permanent fix: when the 0013 patch ships, plan it like any other upgrade.

A change freeze is there to protect stability, not to keep a critical vulnerability open without anyone deciding to.

Who owns the Supervisor in your environment?

VMSA-2026-0013: https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/40167
