# Ritual Sentinel

Public synthetic canary and oracle report console for Ritual Chain.

> The Sentinel watches cheaply. The Oracle speaks when summoned.

Ritual Sentinel is a public, no-user-data MVP concept for observing Ritual Chain execution primitives. In idle mode it shows lightweight health/canary state for hardcoded Ritual primitives. On demand, a user can invoke a Sentinel Report: the system gathers public chain evidence, invokes Ritual's LLM precompile, and publishes a human-readable diagnosis with Ritual-native provenance.

## MVP thesis

This is not a generic uptime dashboard and not a multi-user monitoring SaaS. The MVP monitors a hardcoded public diagnostic ritual that checks whether Ritual-specific primitives are alive:

- Scheduler heartbeat
- HTTP precompile `0x0801`
- LLM precompile `0x0802`
- TEE executor availability
- core system contract presence
- `spcCalls` receipt decoding path
- Sentinel funding/lock state
- report continuity over time

The first public release should avoid user data storage, auth, private targets, alerts, and multi-tenant backend complexity.

## Current status

Spec-first repository. Implementation has not started yet.

See [`docs/RITUAL_SENTINEL_SPEC.md`](docs/RITUAL_SENTINEL_SPEC.md).
