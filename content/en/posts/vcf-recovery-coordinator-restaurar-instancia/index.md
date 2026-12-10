---
title: "VCF 9.1 instance restore with VCF Recovery Coordinator and the credentials change"
description: "VCF Recovery Coordinator in VCF 9.1: restore a full instance from backup with PowerShell, prerequisites and backing up the credentials database."
date: 2026-12-10T13:58:18+01:00
translationKey: "vcf-recovery-coordinator-restaurar-instancia"
image: "diagrama.png"
tags: [VMware, VCF, Backup, Ransomware, PowerShell]
---

Complete failure, ransomware or datastore corruption: for those three scenarios, VCF 9.1 has a guide to rebuild the entire instance from backup.

The VCF Instance Backup and Restore guide covers the management domain and workload domains, either manually or with PowerShell. The part I find most important is VCF Recovery Coordinator.

What it is: a PowerShell UI that walks you through the recovery from start to finish as a single workflow. You install the VCF.RecoveryCoordinator module and launch it with Start-VCFRecoveryCoordinator.

How it works:

- Pick the recovery type, the plan and the data source: the SDDC Manager backup, or an extracted-data file from an earlier run.
- It reads the SDDC Manager data and lists the domains or clusters you can recover. You select the one you need.
- Provide your variables (load a file or fill them in the UI) and review the ordered task list before hitting Run Plan.
- It only includes the tasks that apply and sequences them to minimize recovery time, running them in parallel wherever possible.
- With answer files, it can run unattended through the steps that would normally need a decision from you.
- You watch it live: one embedded PowerShell console per thread, where you also answer any prompts, plus a timestamped advisories log.
- If something fails, it stops. You fix it and carry on.
- Save & Exit stores the session and Resume picks it up again, so a long recovery doesn't have to happen in one sitting.

Prerequisites worth preparing now: Windows 2022 or later (16 GB RAM recommended), PowerShell 7.5.x, OVF Tool, OpenSSL, and the VCF.PowerCLI (9.1.0 or later), Posh-SSH 3.0.8 and VCF.RecoveryCoordinator modules.

What it won't do for you:

- Since VCF 9.1.1, the SDDC Manager backup no longer includes the credentials database. Back it up with the credentials API and store it somewhere safe.
- Schedule backups for VCF Management Services and VCF Automation, or you'll be missing data.
- Keep your low-level design documentation current: diagrams, vmnic-to-switch-port mappings, IPs, each vCenter's configuration… It's mandatory for manual recovery and still useful with the Coordinator.

![Diagram of the VCF 9.1 instance recovery workflow with VCF Recovery Coordinator](diagrama.png)

![VCF Recovery Coordinator PowerShell interface showing the recovery task plan](fb0dd80e-b6d6-4619-8fdd-f2dfba533995.original.webp)

Check your backup plan against this guide, and have the machine you'd run the Coordinator from ready before you need it.

Has anyone tried it in a lab yet?

Source: [techdocs.broadcom.com](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/fleet-management/-vmware-cloud-foundation-instance-recovery.html)
