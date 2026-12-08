# Network Flow Group Conversations

*Contributed by Dane (NetOps team).*

## Purpose

> **Purpose:** Shows traffic, applications and conversations between two PC groups, in each direction.
>
> **Value:** Identify what traffic flows between two groups of devices, such as sites or tiers.

## What this answers

"What traffic flows between two PC groups?" Pick a **Source group** and a **Destination group**;
the page resolves each group's devices' primary IPs and shows traffic and flows each way, top
applications, conversations with ports, and DSCP/ToS.

## Requirements

- **Grafana** >=12.0.0
- **Plugin:** Infinity (`yesoreyeram-infinity-datasource`) >=3.0.0
- **Datasource `${DS_PC_ODATA4}`** — DX NetOps PC OData4: Infinity datasource for Performance Center OData4, base URL ending at /pc/odata4/api (e.g. <scheme>://<portal-host>/pc/odata4/api). NetOps Portal's built-in 'NetOps OData for Default Tenant' datasource already has this form.

## Identity

- uid: `curated-netflow-group-conversations`
- file: `dashboards/netflow-group-conversations.json`
