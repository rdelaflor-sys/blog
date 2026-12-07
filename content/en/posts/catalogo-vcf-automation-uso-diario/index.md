---
title: "VCF Automation: from a demo catalog to one teams use every day"
description: "VCF Automation: going from a demo to a catalog teams use every day, with complete VMs, Day-2 actions and blueprints with Salt, Ansible and Terraform."
date: 2026-12-07T13:33:09+01:00
translationKey: "catalogo-vcf-automation-uso-diario"
image: "diagrama.png"
tags: [VMware, VCF, VCFAutomation, NSX, PlatformEngineering]
---

A VCF Automation demo impresses right away. Getting teams to request their machines from the catalog every day is a different story.

![Diagram of a VCF Automation blueprint with VMs, Salt, Ansible, Terraform and NSX in a single request](diagrama.png)

After the first demo, what usually slows things down isn't the tool. It's everything the VM is missing to be useful. If it comes out without formatted disks or backup, monitoring and security agents, and you still need tickets for the IP address, the firewall rules and the final configuration, the catalog is just a shop window.

My advice is to start with a single catalog item: the VM people request most, but complete. Formatted disks, agents installed and Day-2 actions (extend a disk, resize) from the same portal. If that saves days of waiting, the value speaks for itself.

The next step is going from a VM to the whole application. And one thing is worth making clear: Salt, Ansible and Terraform aren't run separately after the deployment. VCF Automation has integrations with all three, and each one is added as another component inside the application's blueprint, linked to its VMs. Whoever orders from the catalog makes a single request, and the configuration is part of the deployment itself.

- Salt (SaltStack): open source, with a VMware version that adds a GUI. In the blueprint, the Salt component installs the minion on the VM, applies the state files (OS, agents) and keeps it in its defined state, with no uncontrolled changes.
- Ansible: both open source Ansible and Ansible Automation Platform are supported. The component is linked to the VM and runs the playbooks you already have for the middleware or the app.
- Terraform: a Terraform configuration stored in Git becomes one more resource in the blueprint, next to the VMs, for teams that already define their infrastructure as code.
- NSX: IP addresses are assigned at deploy time and firewall rules are created with the app itself, based on the security groups defined in the same blueprint. No network ticket, no firewall ticket.

The result: someone requests a three-tier app from the catalog and gets its VMs configured, with IP addressing and firewall rules in place, ready to use. It all comes from one blueprint, not from several tools chained together by hand.

Then comes GitOps, so blueprints are versioned and reviewed as code, and Service Management integration, so approvals and changes follow the usual process across the whole fleet.

Infrastructure alone can't do it. Security, networking, operations, the application teams who'll use it and whoever owns ITSM need to be involved from day one. Every integration has an owner, and without them the catalog never gets past the demo.

What was the first thing you published in your catalog? And what's already inside your blueprints: Salt, Ansible or Terraform?
