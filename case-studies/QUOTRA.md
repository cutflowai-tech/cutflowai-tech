# Quotra — Connectivity and Service Monitoring

## The problem

An office using multiple internet connections needs a single, honest view of line status, recent performance, service messages, and uncertainty. A dashboard must not claim that a service is healthy when the available evidence is incomplete or contradictory.

## What I built

I implemented a protected monitoring dashboard with periodic measurements, upload and download history, line-level status, stability records, and message-derived service context. A local collector sends measurements outward to a protected service, avoiding unnecessary inbound access to the office network.

## Tools and capabilities demonstrated

- Network and service monitoring
- Secure outbound collection
- Time-series dashboard behavior
- Background services and automated health checks
- Message ingestion through authenticated webhooks
- Operational pause and recovery controls

## Controls

Missing intervals remain visibly missing instead of being invented. Message-based interpretations use bounded rules, preserve the original message for review, distinguish tests from real events, and state uncertainty when direct measurements conflict with service notifications.

## Status

Private operational system. Network details, endpoints, identifiers, and deployment configuration remain private.

