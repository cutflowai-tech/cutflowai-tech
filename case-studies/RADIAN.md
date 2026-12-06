# Radian — AI Usage and Budget Visibility

## The problem

AI usage can be difficult to understand when API accounts, consumer subscriptions, local tools, projects, budgets, and alerts all expose different data and limitations.

## What I designed

I produced a documentation-first product and architecture for a private dashboard that consolidates provider signals without pretending the providers offer equivalent capabilities. The design includes provider adapters, attribution rules, immutable raw snapshots, project budgets, alerts, freshness indicators, and a least-privilege local collector for signals that are not available through cloud APIs.

## Tools and capabilities demonstrated

- Product requirements and architecture planning
- Provider capability analysis
- API and adapter contracts
- Budget, metric, and alert design
- Data provenance and confidence indicators
- Security, testing, deployment, and delivery planning

## Controls

Every signal carries freshness and confidence context. Provider capabilities must be revalidated through contract tests before implementation or production use.

## Status

Planning and contracts only. No production implementation is claimed.

