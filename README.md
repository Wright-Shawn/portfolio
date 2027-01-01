I build software and do independent research in South Carolina, as the founder of [Waveframe Labs](https://waveframelabs.org/). My work is about one problem: when an AI system acts, can a person prove what was approved, check that what ran matches the approval, and inspect the evidence afterward?

The answer I build toward is source fidelity. Approved authority should match enforced authority clause by clause, and where meaning is unsupported or unresolved, the system should block rather than guess. The tools below are a reference implementation of that architecture, with real, installable pieces and stated limits, not a plug-and-play product.

[GitHub](https://github.com/Wright-Shawn) · [ORCID](https://orcid.org/0009-0006-6043-9295) · [Publications](https://waveframelabs.org/publications.html) · [LinkedIn](https://www.linkedin.com/in/shawnwright-ai)

## Selected work

### Waveframe Ledger & Ledger Workspace

Ledger turns supported policy language into reviewable, versioned authority, preserving unresolved meaning instead of guessing. Workspace is the local environment where a person reviews and approves that policy clause by clause, signs the approval, and exports evidence another reviewer can verify. Signing authenticates the approver and protects the recorded approval from later edits; it does not by itself prove when the approval happened.

Status: Ledger 0.9.4 and Workspace 0.2.0a6 (alpha) on PyPI. An independent reviewer read the public evaluation package and their feedback led to the shipped signing and cosigning work.

[Ledger source](https://github.com/Waveframe-Labs/Waveframe-Ledger) · [Ledger on PyPI](https://pypi.org/project/governance-ledger/) · [Workspace on PyPI](https://pypi.org/project/waveframe-ledger-workspace/) · [Evaluation walkthrough](https://github.com/Waveframe-Labs/waveframe-ledger-evaluation)

### Waveframe Guard

A Python SDK that checks whether a proposed action is permitted before the protected tool runs. It enforces policy at its wrapped execution boundary, including a per-action spend threshold that blocks over-threshold actions without approval. Actions taken through other paths are outside that boundary, and cumulative spend accounting is not implemented.

Status: 0.19.1 on PyPI.

[Source and documentation](https://github.com/Waveframe-Labs/Waveframe-Guard) · [PyPI](https://pypi.org/project/waveframe-guard/)

### Stamp

A schema-agnostic tool for validating research artifact metadata, with consistent, actionable diagnostics. The current release tightened validation honesty: malformed metadata fails before schema evaluation, and a scan that checks no governed files warns that the pass establishes nothing.

Status: 0.1.2 on PyPI (December 2026), clean install verified.

[Source and documentation](https://github.com/Waveframe-Labs/Waveframe-Stamp) · [PyPI](https://pypi.org/project/waveframe-stamp/)

### CRI-CORE & Contract Compiler

The underlying enforcement components. The compiler translates structured policies into machine-readable contracts, and the kernel evaluates proposed actions against those contracts to produce a deterministic decision.

[CRI-CORE](https://github.com/Waveframe-Labs/CRI-CORE) · [Contract Compiler](https://github.com/Waveframe-Labs/cricore-contract-compiler)

### PDF Forge

A document-building tool that converts Markdown into PDFs with checksums and build records. Optional bundles preserve source materials and assets for later inspection.

*Development project.*

## Evidence

- Four packages published on PyPI: [governance-ledger](https://pypi.org/project/governance-ledger/), [waveframe-ledger-workspace](https://pypi.org/project/waveframe-ledger-workspace/), [waveframe-guard](https://pypi.org/project/waveframe-guard/), and [waveframe-stamp](https://pypi.org/project/waveframe-stamp/).
- A public [evaluation walkthrough](https://github.com/Waveframe-Labs/waveframe-ledger-evaluation) that a reviewer can run cold, with limits stated in the package.
- Independent external review of the Ledger evaluation package, which produced concrete design changes that shipped.
- External interoperability testing against a third-party system, in which a discrepancy was found, confirmed by the vendor, and fixed.

## Research interests

- AI governance, human authority, and accountable autonomous systems
- Reproducibility, provenance, and the reliability of scientific evidence
- Epistemology and AI-assisted research methodology
- Complex systems, information, and emergent behavior

### Research & publications

- [Aurora Workflow Orchestration (AWO)](https://github.com/Waveframe-Labs/Aurora-Workflow-Orchestration): foundational methodology for structuring reproducible AI-assisted research. Maintained as research documentation rather than an active workflow engine.
- [Waveframe Labs publication archive](https://waveframelabs.org/publications.html): research documents, specifications, demonstrations, and links to DOI-backed records.

## About

My professional background is in industrial and warehouse operations. Waveframe Labs is independent work I started in 2025, outside of that job.

I define the requirements, direct the implementation, and decide what gets released. The code is developed with AI assistance, then reviewed, tested, and checked against documented decisions before anything ships. The same standard applies to the claims on this page: what the software does, what it does not do, and where the evidence stops.

I'm open to thoughtful technical feedback, independent evaluation, and research collaboration. If you run the evaluation walkthrough, the most useful report is where the package fought you.

[Contact](mailto:swright@waveframelabs.org) · [Waveframe Labs](https://waveframelabs.org/)
