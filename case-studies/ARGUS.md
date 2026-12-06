# ARGUS — Automated Video Review

## The problem

Video review is slow when briefs, revision requests, frame-level issues, audio problems, and on-screen text must be checked manually across several sources.

## What I built

I designed and implemented an internal review system that accepts a project brief, revision context, video material, and review comments. It separates individual client requests, analyses visual, audio, and text evidence, and presents whether each request appears complete.

The system includes a web interface, authenticated roles, a database, background workers, queued processing, and documented backup and restore procedures. The runtime is private and local by default rather than exposed publicly.

## Tools and capabilities demonstrated

- Multimodal AI-assisted review
- Web application and background-worker coordination
- Structured request extraction and evidence tracking
- PostgreSQL, Redis, containers, and task queues
- Role-based access and operational runbooks
- Backup and restore verification

## Controls

AI findings are treated as review evidence, not unquestionable truth. The system keeps requests separate, exposes the basis for its conclusions, and preserves a human decision point. Publishing or other consequential external actions are disabled by default.

## Status

Implemented as a private internal system. Source, runtime configuration, company data, and project material remain private.

