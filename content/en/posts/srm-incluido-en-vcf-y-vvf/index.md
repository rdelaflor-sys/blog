---
title: "SRM is now included in VCF and VVF: three ways to replicate and use cases"
description: "SRM is now included in VCF and VVF: the three replication options (vSphere Replication, vSAN, array-based with SRA) and DR use cases."
date: 2026-12-02T17:09:55+01:00
translationKey: "srm-incluido-en-vcf-y-vvf"
image: "diagrama.png"
tags: [VMware, VCF, SRM, DisasterRecovery, vSAN]
---

Since November 2, SRM is no longer sold standalone: it's included in VCF and VVF subscriptions. For many customers, orchestrated DR stops being a "someday project" and becomes something they already own.

SRM (now part of Protection and Recovery) isn't new. It has many years of production behind it in large, demanding environments. What changes is that you no longer need to justify a separate license to use it.

It also fits whatever storage you already run. There are three ways to replicate (see the diagram):

![The three replication options with SRM](diagrama.png)

- Enhanced replication (vSphere Replication): ESX to ESX, no array dependency.
- vSAN native replication: between vSAN ESA clusters, handled by vSAN itself.
- Array-based replication with SRA: SRM orchestrates your array's replication through the vendor's adapter.

Whichever you pick, SRM adds the same layer on top: recovery plans, testing and failover.

The most common use cases:

- Site-to-site DR with recovery plans: boot order, priorities and automated re-IP.
- DR to VMware in the public cloud (Azure VMware Solution, Google Cloud VMware Engine or VMware on AWS) if you already run there. Check each provider's support and versions first.
- Non-disruptive DR tests in an isolated network, with a report ready for auditors.
- Planned datacenter migrations with the same tool.

If you already have an active VCF or VVF subscription, you have two options: wait for 9.1.3 (expected Feb–Apr 2027), which will include the entitlement automatically, or download a term-limited key from the Support Portal today (up to 10,000 protected VMs, expires May 2, 2027). Note: perpetual VCF licenses aren't eligible.

Which workloads would you protect first, and with which replication?

Source: [knowledge.broadcom.com](https://knowledge.broadcom.com/external/article/461219/access-to-vmware-site-recovery-manager-f.html)

*Also published on [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7533921621682774016/).*
