# Network Flow Overview

*Contributed by Dane (NetOps team).*

## Purpose

> **Purpose:** Shows the traffic mix by protocol, application and talker, filterable by protocol, source and destination.
>
> **Value:** Identify what is consuming bandwidth and who is generating it.

## What this answers

"What is the traffic mix, and who is talking?" Protocol share (pie), top talkers, total
bandwidth in/out, traffic by protocol and by application over time, and an application stats
table — all from `flowconversationmfs`, filterable by **Protocol**, **Talkers** (source IP) and
**destination**.

## Requirements

- **Grafana** >=12.0.0
- **Plugin:** Infinity (`yesoreyeram-infinity-datasource`) >=3.0.0
- **Datasource `${DS_PC_ODATA4}`** — DX NetOps PC OData4: Infinity datasource for Performance Center OData4, base URL ending at /pc/odata4/api (e.g. <scheme>://<portal-host>/pc/odata4/api). NetOps Portal's built-in 'NetOps OData for Default Tenant' datasource already has this form.

## Identity

- uid: `curated-netflow-overview`
- file: `dashboards/netflow-overview.json`
