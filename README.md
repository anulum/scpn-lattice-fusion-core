<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN Lattice Fusion Core — README
-->

# SCPN Lattice Fusion Core

![A host crystal lattice is paired with an illustrative diffraction pattern.](docs/assets/repo_header.png)

[![CI](https://github.com/anulum/scpn-lattice-fusion-core/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-lattice-fusion-core/actions/workflows/ci.yml)
[![CodeQL](https://github.com/anulum/scpn-lattice-fusion-core/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-lattice-fusion-core/actions/workflows/codeql.yml)
[![Pre-commit](https://github.com/anulum/scpn-lattice-fusion-core/actions/workflows/pre-commit.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-lattice-fusion-core/actions/workflows/pre-commit.yml)
[![Security audit](https://github.com/anulum/scpn-lattice-fusion-core/actions/workflows/security-audit.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-lattice-fusion-core/actions/workflows/security-audit.yml)
[![Docs](https://github.com/anulum/scpn-lattice-fusion-core/actions/workflows/docs.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-lattice-fusion-core/actions/workflows/docs.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/anulum/scpn-lattice-fusion-core/badge)](https://scorecard.dev/viewer/?uri=github.com/anulum/scpn-lattice-fusion-core)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24958192.svg)](https://doi.org/10.5281/zenodo.24958192)
[![License: AGPL-3.0-or-later](https://img.shields.io/badge/License-AGPL--3.0--or--later-blue.svg)](LICENSE)
[![Commercial license available](https://img.shields.io/badge/Commercial_license-available-success.svg)](mailto:protoscience@anulum.li?subject=SCPN%20Lattice%20Fusion%20Core%20Commercial%20License)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)

Governed device-family repository for lattice-confinement fusion research
within the SCPN Reactor Systems Research Group. This repository is the
designated owner of device-level truth for the namespaced extension
configuration `scpn.reactor_systems:lattice_confinement_fusion` of the
SCPN Phase Orchestrator reactor registry (release `1.1.0`, prepared by the
group as a namespaced extension of the 32 built-in configurations and
carried in the family map as a pending release until the orchestrator
lands it).

**Evidence maturity: `architecture_only`.** No reactor capability is
implemented: the repository holds the device boundary, its ecosystem
contracts, the device-owned CONTROL adapter specification and the
validation tooling that enforces the truthfulness of that state. The
capability and claim inventories are empty and verified by the domain
validator.

## Scope

This repository owns, for the lattice-confinement device family:

- the device boundary: plant and experiment truth, exposure lifecycle, and
  configuration policy for systems in which hydrogen isotopes are loaded at
  high density into a metal lattice (deuterated erbium, titanium and
  similar hydrides), the lattice's conduction and shell electrons screen
  the Coulomb barrier, and a small fraction of the fuel is made hot by an
  external driver — in the only reproduced experiments on file,
  photoneutrons and photodissociated deuterons from bremsstrahlung above
  the deuteron photodissociation threshold (NASA Glenn, 2020);
- host-lattice and loading semantics as device truth: metal and
  stoichiometry, loading ratio, temperature and hydride state; driver
  declarations (electron-beam endpoint energy, photon spectrum, dose and
  exposure geometry); screening-potential declarations as inputs with
  their published ranges, never as claims;
- diagnostic semantics, reference frames, and clock identity declarations
  (neutron and gamma spectrometry around an exposure, counting windows,
  activation cool-down);
- actuator-response model boundaries and the declared safety envelope
  (radiation, activation, hydride handling);
- the device-owned CONTROL adapter specification;
- the binding to the SCPN Phase Orchestrator reactor registry (release
  `1.1.0`, digest
  `6741f25892d81b24aa621ee4f56b5e785e8323eca6ccf9d9009ce2c8e53f4912`);
- the machine-readable domain manifest `reactor-domain.json` and the derived
  Studio portfolio descriptor (integration state `not_federated`).

## Explicit exclusions

- **Accelerator beam-on-target reaction kinematics**:
  `SCPN-BEAM-TARGET-CORE`. The lattice family's projectiles are secondary
  particles produced inside a cold dense fuel by a photon driver, not a
  beam-defined kinematics.
- **Muon-catalysed fusion**: `SCPN-MUON-FUSION-CORE`.
- **Fission blankets and hybrid plant systems**:
  `SCPN-FUSION-FISSION-HYBRID-CORE`.
- **Thermal plasma confinement of every kind**: the magnetic, inertial and
  magneto-inertial device families of the group.
- **Solver mathematics and validation evidence**: `SCPN-FUSION-CORE` until
  an exact surface passes the reactor family migration gate; no solver code
  exists in, or was copied into, this repository.
- **Typed signal semantics and comparability**: `SCPN-PHASE-ORCHESTRATOR`
  (review-only output; never actuation).
- **Control admission and action formation**: `SCPN-CONTROL` is the sole
  software authority that forms an admitted `ControlAction`.
- **Machine protection**: independent systems retain the final veto.
- **Portfolio presentation, identity, entitlement, and execution gating**:
  `SCPN-STUDIO`.

## Non-claims

This repository is not machine-ready, not safety-certified, and not
reactor-ready. It contains no implemented solver, no controller, no
benchmark result, no experimental correlation, no dataset, and no
deployable artefact, and no parameter describes or validates any real
apparatus. No anomalous or unexplained nuclear process is declared: the
only physics this family declares is the screened tunnelling of
driver-produced hot projectiles in a cold deuterated lattice as published
in the sources it cites, and every future model carries that statement.
Host-metal, loading and driver choices are configuration facets, not
separate claims. No capability has reached any evidence-maturity state.

## Architecture

The five-surface boundary and the position of this repository in the SCPN
ecosystem are defined in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) and
fixed by
[`docs/adr/0001-repository-boundary.md`](docs/adr/0001-repository-boundary.md).
The threat model is in [`docs/THREAT_MODEL.md`](docs/THREAT_MODEL.md); the
CONTROL adapter contract is in
[`docs/CONTROL_ADAPTER_SPECIFICATION.md`](docs/CONTROL_ADAPTER_SPECIFICATION.md).

## Validation

Every gate currently active in this repository is listed in
[`VALIDATION.md`](VALIDATION.md). The local sequence is:

```bash
make lint        # ruff check, ruff format --check, pydoclint
make typecheck   # mypy --strict and basedpyright
make test        # pytest with 100 % statement and branch coverage on tools/
make validate    # domain manifest, descriptor, inventory, and workflow checks
make links       # strict documentation site and its internal links
make changelog   # change fragments render
make preflight   # the full fail-closed gate sequence
```

## Security

See [`SECURITY.md`](SECURITY.md) for the supported states and the private
reporting route (<protoscience@anulum.li>).

## Licensing

AGPL-3.0-or-later for the public repository, with a commercial licence
available (see [`NOTICE.md`](NOTICE.md)). Licence texts are under
[`LICENSES/`](LICENSES/); machine-readable licensing metadata follows
REUSE 3.x (`REUSE.toml`).

## Citation

Citation metadata is provided in [`CITATION.cff`](CITATION.cff). Every release
is archived on Zenodo under the concept DOI
[10.5281/zenodo.24958192](https://doi.org/10.5281/zenodo.24958192), which always
resolves to the latest version. The source archive of version 0.1.0 has the
version DOI [10.5281/zenodo.24958193](https://doi.org/10.5281/zenodo.24958193).

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/anulum_logo.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-10-19. Requests for permission: contact the
rightsholder through the contact listed in this repository.
