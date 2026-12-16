---
title: "Chained upgrades in VKS 3.8: upgrade Kubernetes up to N+3 in a single request"
description: "Chained upgrades in VKS 3.8: how to upgrade Kubernetes up to three minor versions in one request, with pre-checks and add-ons updated at each step."
date: 2026-12-16T16:57:15+01:00
translationKey: "chained-upgrades-vks-3-8-kubernetes"
image: "diagrama.png"
tags: [VMware, VCF, VKS, Kubernetes]
---

Kubernetes ships a new minor release roughly every four months. Leave a cluster alone for a year and it's three versions behind. In large environments, catching up becomes a project of its own.

![Diagram of a chained upgrade in VKS 3.8: successive Kubernetes version hops with add-on updates after each one](diagrama.png)

Every hop is a separate upgrade: plan, test, get a maintenance window, wait for the nodes to be replaced, check everything is healthy, then start again. Three versions behind means doing it three times.

VKS 3.8 brings chained upgrades: you pick the target release and VKS handles the rest from a single request.

- It works out the intermediate hops and runs them in order (up to N+3, no minor versions skipped).
- It upgrades the VKS add-ons after every hop.
- Before changing anything, it validates the path, the cluster template and the add-ons, and flags anything that could block a node drain, like a PodDisruptionBudget with no allowed disruptions.
- It stops if an add-on is unhealthy.

If you run lots of clusters or struggle to get maintenance windows, that's one planned request instead of a chain of projects.

What doesn't change: compatibility of your applications and third-party operators is still on the platform team, so a rehearsal outside production is still a must.

The blog has a demo going from 1.35 to 1.37: https://blogs.vmware.com/cloud-foundation/2026/12/14/chained-upgrades-in-vmware-vsphere-kubernetes-service-3-8/

Source: [www.youtube.com](https://www.youtube.com/watch?v=ItialHpsDkY)

Source: [techdocs.broadcom.com](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/release-notes/vks-release-notes.html)
