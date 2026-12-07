---
title: "vSphere HA on vSAN clusters: what changes and what I always check"
description: "vSphere HA on vSAN: heartbeat network, isolation address, heartbeat datastores and host isolation response. What I check before production."
date: 2026-12-04T13:09:14+01:00
translationKey: "vsphere-ha-en-clusters-vsan"
image: "diagrama.png"
tags: [VMware, vSAN, vSphere, VCF]
---

With vSAN, vSphere HA doesn't behave the way it does with an array. Keep the defaults and you may find out in production.

![vSphere HA on a vSAN cluster](diagrama.png)

What I always check:

- Network: HA heartbeats run over the vSAN network. To change that network, disable HA first and re-enable it afterwards.
- Isolation address: don't leave the Management gateway. Set `das.isolationaddress0` to an IP that answers on the vSAN network, and `das.usedefaultisolationaddress=false`.
- Heartbeat datastores: the vSAN datastore can't be used. With no other shared storage, HA relies on the network alone.
- Response for Host Isolation: “Power off and restart VMs”. An isolated host loses access to vSAN objects, so its VMs can't keep writing.
- Trigger an isolation before go-live and walk through the whole sequence: what HA does, what vSAN does and where the VMs restart.

Isolation: one host is on its own and can't even reach the isolation address. Partition: groups of hosts that see each other but not the rest.

Which HA setting do you find misconfigured most often?
