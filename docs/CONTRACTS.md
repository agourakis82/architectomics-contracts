# Architectomics Contracts v0

This repository holds the semantic core of Architectomics.

## Current Implemented Surface

The first bootstrap contract file is `sounio/src/topology_contracts.sio`.

It defines:

- domain classes for bacteria, plasmids, viruses, organelles, and eukaryotic chromosomes
- topology classes for circular and linear genome units
- operator-space classes for circular DNA, linear DNA, and architecture-aware workflows
- intervention classes for the first counterfactual genome architecture scenarios
- admissibility checks tying topology to operator spaces and interventions

## Current Design Intent

The first version keeps the contract layer intentionally small:

- circular topology may use circular-DNA operators and architecture-aware operators
- linear topology may use linear-DNA operators and architecture-aware operators
- architecture-aware operators are allowed for both topologies because they are annotation-conditioned rather than purely geometric

## Initial Intervention Semantics

- `SHIFT_ORIGIN`
  - valid only for circular units
- `INVERT_SEGMENT`
  - valid for circular and linear units
- `REPLICHORE_SWAP`
  - valid only for circular units
- `LINEARIZE`
  - valid only for circular units
- `CIRCULARIZE`
  - valid only for linear units

## Immediate Next Contracts

1. Add architecture-state contracts for ori/ter proxies and annotation confidence.
2. Add shared wire schemas for platform and model repositories.
3. Add intervention provenance and simulation-run contracts.
