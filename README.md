# architectomics-contracts

Sounio-first contracts, topology semantics, operator invariants, and epistemic schemas for Architectomics.

## Status

This repository is the initial bootstrap scaffold.
It now holds the first committed Sounio contract surface for the live `Architectomics` organization.

## Purpose

`architectomics-contracts` is the semantic core of the program.

It is responsible for:

- defining topology-aware operator spaces
- encoding admissible transforms and intervention semantics
- declaring proof-heavy invariants for genome architecture workflows
- versioning schemas used by the platform, models, and benchmarks

## Planned Layout

- `sounio/` formal contracts and executable kernel definitions
- `schemas/` canonical JSON and table schemas
- `docs/` semantic specifications and migration notes

## Initial Bootstrap

The first implemented contract pass lives in:

- `sounio/src/topology_contracts.sio`

It establishes the initial contract surface for:

- genome-domain classes used across platform and model layers
- genome topology classes
- operator-space admissibility
- intervention admissibility

Quick verification command:

```bash
cd sounio
souc check src/topology_contracts.sio
souc run src/topology_contracts.sio
```

## Next Steps

1. Encode topology-specific transform contracts beyond admissibility checks.
2. Add architecture-state contracts for landmark confidence and intervention provenance.
3. Version the first shared evidence and simulation schemas.
