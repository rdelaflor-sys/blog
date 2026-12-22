---
title: "Continuous vSphere hardening with Security Posture Management and Salt in VCF 9.1"
description: "Security Posture Management and Salt in VCF 9.1: how to assess, review and remediate ESX host and vCenter hardening continuously and safely."
date: 2026-12-22T09:37:12+01:00
translationKey: "hardening-vsphere-continuo-vcf-9-1"
image: "diagrama.png"
tags: [VMware, VCF, vSphere, Hardening, Security]
---

How do you prove today that your ESX hosts and vCenter still meet the hardening guide? If the answer is "a spreadsheet and a script we run now and then", you're not alone.

![Diagram of the assess, review and remediate cycle of Security Posture Management and Salt on ESX hosts and vCenter in VCF 9.1](diagrama.png)

It's a very common pattern. The vSphere Security Configuration Guide gets downloaded, reviewed once and applied where possible, and the result lives in a spreadsheet. Then come upgrades, new hosts and the quick fix during an incident, and nobody checks again until the next audit.

The guide isn't the problem. The method is: a point-in-time snapshot of something that changes every week.

In VCF 9.1, Security Posture Management and Salt change the approach:

- Assess: host and vCenter configuration is compared against a hardening baseline on a regular schedule, not once a year.
- See: what fails and where, all in one place instead of scattered across CSVs and personal scripts.
- Remediate: Salt enforces the desired state on whatever is non-compliant when you decide, or automated through the API.

For operations teams, the question shifts from "are we OK?" to "what do we do about what changed?". Settings like SSH, Lockdown Mode, syslog or NTP no longer depend on someone remembering to check them after a patch.

My advice: start with detect and alert only. Watch the real state for a few weeks and separate justified exceptions from actual mistakes. Then start remediating in stages, and automate it through the API once you trust it, starting with the lowest-risk settings.

What usually holds teams back isn't the tooling. It's the fear that an automatic fix breaks something in production, and the question of who owns that change. That's solved with process, not more scripts.

How do you check it today, and how often? Which setting do you see lost most often after an upgrade? Would you auto-remediate or just alert?

The official documentation explains how to assess and remediate with Security Posture Management: https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/security-and-compliance/security-posture-management/compliance-assessment-and-reporting-using-security-posture-`management.html`

And if you want to see the Salt API behind it, there's an NTP example on the VCF blog: https://blogs.vmware.com/cloud-foundation/2026/11/25/using-the-salt-api-behind-vcf-security-posture-management/
