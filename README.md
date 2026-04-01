Privacy-Preserving Electronic Prescription Verification

This repository provides a simulation framework and reference implementation for the paper:

"A Privacy-Preserving Framework for Electronic Prescription Verification"

------------------------------------------------------------
Overview
------------------------------------------------------------

Electronic prescription verification requires establishing prescriber authorization, patient ownership, and compliance with dispensing constraints. Conventional approaches typically rely on full-record disclosure and persistent identifiers, which may expose sensitive information and enable cross-transaction linkability.

This repository implements a system-level framework that integrates established cryptographic mechanisms to support privacy-preserving prescription verification.

The framework combines:

- Anonymous-yet-accountable prescriber authorization (BBS04 group signatures)
- Selective disclosure of prescription attributes (CL signature-based credentials)
- Unified zero-knowledge proof construction for validating constraints over hidden attributes

The design focuses on enforcing consistency between credential possession and policy verification within a single proof construction.

------------------------------------------------------------
Key Features
------------------------------------------------------------

- Selective disclosure of prescription attributes
- Verification of validity constraints over hidden attributes
- Anonymous authentication with conditional traceability
- Unified NIZK proof binding credential and policy verification
- Simulation of cryptographic processing costs under synthetic workloads

------------------------------------------------------------
Repository Structure
------------------------------------------------------------

.
├── src/                # Core cryptographic simulation components
├── experiments/        # Scripts for running evaluation scenarios
├── results/            # Output data from simulation runs
├── config/             # Configuration files (workload parameters)
├── docs/               # Supporting notes and diagrams
├── requirements.txt    # Python dependencies
└── README.txt

------------------------------------------------------------
Installation
------------------------------------------------------------

Clone the repository:

git clone https://github.com/nasif2005/privacy-preserving-e-prescription-verification.git
cd privacy-preserving-e-prescription-verification

Install dependencies:

pip install -r requirements.txt

------------------------------------------------------------
Running Experiments
------------------------------------------------------------

Example:

python experiments/run_simulation.py

The simulation evaluates:

- Credential issuance cost
- Proof generation latency
- Proof verification latency
- Enrollment and audit overhead

All results are generated using synthetic workloads defined in the configuration files.

------------------------------------------------------------
Evaluation Scope
------------------------------------------------------------

The evaluation focuses on cryptographic processing overhead under controlled conditions.

Includes:
- Signature operations
- Commitment generation
- Zero-knowledge proof construction and verification

Excludes:
- Network latency
- Database/storage overhead
- User interface or deployment environment

The results should be interpreted as simulation-based estimates, not full system performance.

------------------------------------------------------------
Threat Model (Summary)
------------------------------------------------------------

The system is evaluated under:

- Honest-but-curious verifiers (pharmacies)
- Malicious patients attempting policy bypass
- Partially trusted healthcare professionals
- Dolev–Yao network adversary

Trusted components include the system authority responsible for enrollment and audit operations.

------------------------------------------------------------
Data Availability
------------------------------------------------------------

This repository contains synthetic data and simulation outputs generated as part of the evaluation.

No real patient data or sensitive medical information is used.

------------------------------------------------------------
Limitations
------------------------------------------------------------

- This is a simulation-based implementation, not a production system
- Does not include:
  - Real-world deployment integration
  - Revocation infrastructure
  - Side-channel or implementation-level protections

------------------------------------------------------------
Citation
------------------------------------------------------------

@article{muslim2026prescription,
  title={A Privacy-Preserving Framework for Electronic Prescription Verification},
  author={Muslim, Nasif and Grégoire, Jean-Charles},
  year={2026}
}

------------------------------------------------------------
Contact
------------------------------------------------------------

Nasif Muslim
Institut national de la recherche scientifique (INRS)
Montréal, Canada

Email: nasif.muslim@inrs.ca

------------------------------------------------------------
License
------------------------------------------------------------

This project is provided for academic and research purposes.
