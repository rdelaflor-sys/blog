---
title: "VMware HyperArmor: virtual patching for ESX hosts until the VMSA patch is deployed"
description: "VMware HyperArmor explained: virtual patching, positive security and SSH MFA on ESX hosts, what they don't cover and why you still apply the VMSA patch."
date: 2026-12-14T14:38:13+01:00
translationKey: "hyperarmor-virtual-patching-no-sustituye-parche"
image: "diagrama.png"
tags: [VMware, VCF, HyperArmor, vSphere, Cybersecurity]
---

“We have HyperArmor now, the patch can wait.” I don't want to hear that when the next critical VMSA comes out. Here's what it does, what it doesn't do, and where it really helps.

![Diagram of VMware HyperArmor on an ESX host: virtual patching, positive security and SSH MFA until the patch is applied](diagrama.png)

What HyperArmor does, in my own words:

- Virtual patching on the ESX host: it intercepts what tries to run in real time and blocks exploitation of the vulnerability, with no host reboot.
- Positive security: an ESX host runs a small, predictable set of processes. HyperArmor uses that as its baseline and blocks any unauthorized executable, script or write.
- MFA for SSH: after the password, it asks for a TOTP code tied to a separate identity. A stolen password is no longer enough to get to the command line.

How I'd explain it to a security lead who doesn't know vSphere: the back door lock is broken and the locksmith can't come until next week. Meanwhile, you put someone at the door with a guest list, and only people on the list get in. That's far better than leaving the door open, but the lock is still broken.

What it doesn't do:

- It doesn't fix the vulnerable code. The flaw is still there; what gets blocked is the way to exploit it.
- It protects the ESX host. If the VMSA hits another component, you need to handle that separately.
- It doesn't replace the other layers: vDefend on the network, VMware Live Recovery for recovery.

Where I see real value:

- The gap between a VMSA being published and the patch being validated and rolled out in production.
- Maintenance windows that are far off or frozen.
- Hosts you can't touch when you'd like to.

To anyone thinking the patch can wait: virtual patching buys you time, but it's not a place to live. Every week unpatched is a bet that nobody finds another path to the same flaw. And with vSphere live patching, when the patch supports it, you can apply it without evacuating VMs, so “I can't take the host down” carries less weight than it used to.

My rule: HyperArmor for the meantime, and the patch as soon as it's validated. Both, not one or the other.

How are your teams approaching this?

Announcement on the VCF blog: https://blogs.vmware.com/cloud-foundation/2026/10/13/proactive-hypervisor-defense-introducing-vmware-hyperarmor/
Getting started, by Stephan McTighe: https://stephanmctighe.com/posts/getting-started-with-vmware-hyperarmor/
HyperArmor 1.0 documentation: https://techdocs.broadcom.com/content/dam/broadcom/techdocs/us/en/pdf/vmware/vcf/hyper-armor/vmware-cloud-foundation-hyperarmor-1-0.pdf
