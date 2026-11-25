[English](README.md) · [简体中文](README.zh-CN.md)

# AWS Lightsail VPS Guide

**Go from a new Linux instance to a service you can operate.**

A field guide for beginners using Lightsail, Ubuntu, SSH keys and systemd. Learn how to check access, confirm a service is healthy, read traffic metrics, and review an AI agent's deployment proposal before running it.

## Start here

| Step | Goal |
| --- | --- |
| [01 · Lightsail and static IP](docs/01-lightsail.md) | Choose an instance and understand the cloud firewall. |
| [02 · SSH access from Windows](docs/02-ssh.md) | Verify the host key and use key-based authentication. |
| [03 · AI-assisted operations](docs/03-ai-server-setup.md) | Break the work into checks, a reviewed change and a rollback. |
| [04 · Historical service setup](docs/04-sing-box-reality.md) · [client notes](docs/05-client-config.md) | Understand the documented service and client setup. |
| [05 · Traffic and troubleshooting](docs/06-traffic.md) · [maintenance checklist](docs/maintenance.md) | Read network counters and investigate failures. |

Detailed walkthroughs are in Chinese. The navigation, architecture and maintenance checklist are bilingual.

## Network and services

```mermaid
flowchart TD
  C[Authorized client] --> F[Lightsail instance firewall]
  F --> U[Ubuntu host firewall]
  U --> S[SSH for administration]
  U --> V[Application service]
  V --> D[systemd status and logs]
  F --> M[Lightsail network metrics]
  U --> L[Host traffic counters]
```

## Scope and reuse

You need your own cloud account, instance and authorized SSH access to follow the guide. Examples use placeholders; private keys, UUIDs, Reality secrets and complete node links do not belong in public documentation. No server configuration, paid resource creation or live connectivity test was performed for this documentation revision. The guide's existence does not establish the current state of its original instance.

The history preserves the initial notes and the completed Chinese-guide summary. This is a historical practice record, not a continuously maintained distribution. Before adapting it, consult the current official documentation for AWS, sing-box and your client.

## Attribution and license

The repository records pasariga's practice and AI-assisted workflow; the referenced platforms and tools remain their respective authors' work. No repository-level license file is present. This README does not assign a new license or supersede upstream software terms.

[Open a documentation issue](https://github.com/pasariga/aws-lightsail-vps-guide/issues/new) if a step has changed. A star helps readers find this guide.
