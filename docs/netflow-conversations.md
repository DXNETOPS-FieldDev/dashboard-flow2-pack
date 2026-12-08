# Network Flow Conversations

*Contributed by Dane (NetOps team).*

## Purpose

> **Purpose:** Ranks source/destination pairs, sources, destinations and destination ports by traffic.
>
> **Value:** Identify which conversations carry the traffic and their contribution to bandwidth consumption.

## What this answers

"Which source/destination pairs carry the traffic?" A top-conversations table, top sources,
top destinations and top destination ports, and traffic and flow count over time — filterable by
**Protocol**, **Talkers** and **destination**.

## Requirements

- **Grafana** >=12.0.0
- **Plugin:** Infinity (`yesoreyeram-infinity-datasource`) >=3.0.0
- **Datasource `${DS_PC_ODATA4}`** — DX NetOps PC OData4: Infinity datasource for Performance Center OData4, base URL ending at /pc/odata4/api (e.g. <scheme>://<portal-host>/pc/odata4/api). NetOps Portal's built-in 'NetOps OData for Default Tenant' datasource already has this form.

## Identity

- uid: `curated-netflow-conversations`
- file: `dashboards/netflow-conversations.json`
