---
title: "Talking to VCF Operations from Claude with an MCP server, step by step"
description: "How to connect VCF Operations 9.1 to an AI assistant with a community MCP server, read-only and with TLS verification on."
date: 2026-12-22T12:26:28+01:00
translationKey: "mcp-vcf-operations-claude"
image: "diagrama.png"
tags: [VMware, VCF, VCF Operations, MCP, AI, Home lab]
---

I wanted to ask my VCF Operations things in plain language: which alerts I have, which host is short on memory, how much capacity I have left.

VCF 9.1.1 already includes an AI assistant, as a Tech Preview. But it works with Google Gemini or with models in VCF Private AI Services, and it needs VCF Management Services. That doesn't fit in my lab.

The alternative is an MCP server. Here is how I set it up.

## What MCP is, in two lines

MCP (Model Context Protocol) is a standard way to give tools to an AI model. The MCP server translates: the model asks for "the list of alerts" and the server calls the VCF Operations API.

The model doesn't get into your environment. It can only use the tools the server offers.

![Diagram: Claude Code talks to the MCP server, which talks to the VCF Operations API](diagrama.png)

## What I used

- VCF Operations 9.1.2, in my home lab.
- [VMware-Aria](https://github.com/vmware-skills/VMware-Aria) 2.5.0, a community project under the MIT license. **It is not from VMware or Broadcom.**
- Claude Code as the client. Any client that speaks MCP will do.
- A Linux PC that can reach VCF Operations on port 443.

There are other projects. I picked this one because it knows the 9.1 API and has a read-only mode.

My screenshots are partly in Spanish, but the commands and menus are the same.

## Step 1. A read-only user

This is the most important step. The real limit is set by the account's permissions, not by the AI.

In VCF Operations: **Operate > Administration > Control Panel > Access Control**. I create a local account, `mcp-lectura` ("lectura" means "read"), and leave "Require password change at next login" unchecked.

![Creating the mcp-lectura user in Access Control](capturas/01-usuario.png)

Further down, in **Assign Roles and Scope**, the **ReadOnly** role and the **All Objects** scope.

![ReadOnly role assigned to all objects](capturas/02-rol.png)

## Step 2. Install the MCP server

I use [uv](https://docs.astral.sh/uv/), an installer for Python programs. I didn't know it before. It puts each tool in its own folder, without sudo and without touching the system's Python.

If you don't have it, install it like this:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

And then, the MCP server:

```bash
uv tool install vmware-aria==2.5.0
```

You don't need to download anything from GitHub first. `uv` gets the ready-made package from PyPI, the public Python package index, along with everything it needs. GitHub is where you can see the code and the documentation. I pin the version so I know what I'm running.

![Installing vmware-aria with uv](capturas/03-instalacion.png)

## Step 3. Trust the certificate, don't disable it

VCF Operations comes with a certificate signed by its own CA. The easy way is to turn verification off, but then you send your username and password to whoever answers. Better to save that CA:

```bash
mkdir -p -m 700 ~/.vmware-aria
openssl s_client -connect vcfops.lab.lan:443 -showcerts </dev/null 2>/dev/null \
  | awk '/BEGIN CERT/{n++} n==2' | sed -n '/BEGIN/,/END/p' > ~/.vmware-aria/vcfops-ca.pem
```

The second certificate in the chain is the CA. Compare the fingerprint with the one your browser shows before trusting it:

```bash
openssl x509 -in ~/.vmware-aria/vcfops-ca.pem -noout -subject -fingerprint -sha256
```

Important: use the name (FQDN) that appears in the certificate.

## Step 4. Configure the connection

```bash
export SSL_CERT_FILE=~/.vmware-aria/vcfops-ca.pem
vmware-aria init
```

The wizard asks for a name, the server, the user and the password. You don't see the password as you type it. It is stored in `~/.vmware-aria/.env`, readable only by my user, but **encoded, not encrypted**: one more reason for the account to be read-only.

![The vmware-aria init wizard with a working connection](capturas/04-init.png)

It failed the first time for me, with a 401: I had entered the user in the wizard before creating it in VCF Operations. The table clearly shows that it's a user error, not a connectivity one.

![First attempt: the network answers but authentication fails with a 401](capturas/04b-error-401.png)

## Step 5. Test it without AI

Before adding the AI, I check that the data is coming through:

```bash
vmware-aria doctor
vmware-aria alert list
```

![Output of vmware-aria doctor, everything on PASS](capturas/05-doctor.png)

If this fails, the problem is the network, the certificate or the permissions, not the model.

## Step 6. Connect it to Claude Code

```bash
claude mcp add vmware-aria -s user \
  -e SSL_CERT_FILE=$HOME/.vmware-aria/vcfops-ca.pem \
  -- $HOME/.local/bin/vmware-aria mcp --expose read
```

The project has 46 tools: 36 read and 10 write. With `--expose read`, only the 36 read tools are offered. This is the second barrier; the first one is the read-only account.

Inside Claude Code, `/mcp` should show the server with 36 tools:

![The MCP server connected in Claude Code with 36 tools](capturas/06-claude.png)

## Step 7. Ask

I open a new Claude Code session and ask.

**"Which active alerts do I have, and which one do I look at first?"**

It found 8 alerts and told me to start with the CPU of my NUC. That's the physical host, and the two nested ESXi hosts of the vSAN cluster run on top of it. In its view, the other five alerts from today most likely come from there.

It saves me going through them one by one. But "most likely" isn't enough for me, so I keep asking.

![Question about the active alerts and Claude's answer, in Spanish](capturas/07-alertas.png)

**"Why is there contention? Check it with metrics"**

This is where it won me over. It looked at the host and its VMs one by one and came back with this:

- The NUC has 2 cores and 10 powered-on vCPUs.
- CPU demand averages 98%. Even when quiet, it doesn't drop below 89%.
- The peaks, up to 160%, are caused by esx01 and esx02.
- Memory is not the cause.

What it couldn't know was what was going on in those hosts, and it told me so. It was me, starting some test VMs with so little memory that they kept rebooting.

For me, that's how the work is split: the AI gathers the data in under a minute and I add the context.

**"Cancel that alert"**

It couldn't. It told me the server offers it no write tools. And even if it did, it still couldn't: the same operation against the API with that user returns a 403.

### Always double-check

I compared the number with the host's chart in VCF Operations: 160.32% at 11:28. It matches what Claude told me.

![CPU demand of the NUC in VCF Operations](capturas/08-contraste.png)

## What to keep in mind

- **Your data leaves.** If you use a cloud model, the names, IPs and alerts it looks up travel to the provider. That's fine for me in a lab. In a company, ask first.
- **It's a community project.** No Broadcom support. Before installing it I asked Claude to review the code: it only connects to the server you configure.
- **The AI can be wrong.** Check in the UI before you touch anything.

## What's next

I want to repeat this with a local model, so nothing leaves my house. The MCP server will be the same; what changes is who asks.

Have you tried it yet? What would you ask your VCF Operations?

---

More information:

- AI Assistant for VCF 9.1.1, by William Lam: https://williamlam.com/2026/09/vcf-9-1-1-enabling-the-the-new-ai-assistant-for-vcf-in-vcf-operations.html
- VMware-Aria project: https://github.com/vmware-skills/VMware-Aria
