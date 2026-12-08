# Network Flow Conversation Detail

*Contributed by Dane (NetOps team).*

## Purpose

> **Purpose:** Shows all traffic between one source and destination, in both directions.
>
> **Value:** Identify what applications and protocols make up a single conversation and how it trends over time.

## What this answers

"Everything about one conversation, in both directions": total traffic and flows, each
direction separately, the conversation and application tables, protocol share, and bandwidth
and protocol over time — for the pair picked in **Source** and **Destination**.

## Requirements

- **Grafana** >=12.0.0
- **Plugin:** Infinity (`yesoreyeram-infinity-datasource`) >=3.0.0
- **Datasource `${DS_PC_ODATA4}`** — DX NetOps PC OData4: Infinity datasource for Performance Center OData4, base URL ending at /pc/odata4/api (e.g. <scheme>://<portal-host>/pc/odata4/api). NetOps Portal's built-in 'NetOps OData for Default Tenant' datasource already has this form.

## Identity

- uid: `curated-netflow-conversation-detail`
- file: `dashboards/netflow-conversation-detail.json`
