# Top Protocols by Interface Group

*Contributed by Dane (NetOps team).*

## Purpose

> **Purpose:** Ranks protocols by flows and volume across a group of interfaces, with click-to-filter.
>
> **Value:** Identify the protocols dominating a set of interfaces.

## What this answers

"Which protocols dominate a set of interfaces?" Protocol share, top protocols by flows and by
volume, conversations by host, protocol traffic over time, and interfaces × protocols — for the
**Interface Group** picked. Clicking a protocol filters the page to it; *Clear Protocol Filter*
resets.

## Requirements

- **Grafana** >=12.0.0
- **Plugin:** Infinity (`yesoreyeram-infinity-datasource`) >=3.0.0
- **Datasource `${DS_PC_ODATA4}`** — DX NetOps PC OData4: Infinity datasource for Performance Center OData4, base URL ending at /pc/odata4/api (e.g. <scheme>://<portal-host>/pc/odata4/api). NetOps Portal's built-in 'NetOps OData for Default Tenant' datasource already has this form.

## Identity

- uid: `curated-netflow-top-protocols`
- file: `dashboards/netflow-top-protocols.json`
