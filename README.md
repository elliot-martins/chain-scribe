# ChainScribe Protocol

> **Bitcoin-Anchored Document Integrity System**  
> Trustless attestation of document fingerprints using Clarity smart contracts on Stacks Layer-2, secured by Bitcoin.

---

## 📘 Overview

**ChainScribe** is a cryptographic attestation protocol designed to anchor document fingerprints (SHA-256 hashes) to the Bitcoin blockchain via the Stacks smart contract platform. It enables **verifiable, immutable proof-of-existence** for documents, IP records, contracts, and sensitive materials without exposing the actual content.

- ✅ **Tamper-proof:** Hashes are permanently recorded and timestamped.
- 🔒 **Privacy-preserving:** No document contents are stored—only hashes.
- ⚖️ **Decentralized:** No reliance on centralized notaries or timestamping authorities.
- ⛓️ **Bitcoin-secured:** Anchored via Stacks to inherit Bitcoin's finality and consensus.

---

## 🧱 System Architecture

```

[User Application / DApp / API Layer]
│
▼
+-------------------------+
|    ChainScribe Smart    | <─── Clarity Contract (Stacks)
|     Contract Layer      |
+-------------------------+
│
▼
[Stacks Blockchain]
│
▼
[Bitcoin Final Settlement]

```

### Key Components

- **Frontend / Integration Layer**: DApps, CLI tools, or backend systems that generate document hashes and call contract functions.
- **ChainScribe Smart Contract**: Manages attestation creation, validation, and user statistics on-chain.
- **Stacks Blockchain**: Executes Clarity contracts and anchors metadata with final settlement linked to Bitcoin.
- **Bitcoin**: Final, immutable ledger securing document attestations through Stacks consensus anchoring.

---

## 📜 Contract Architecture

The `ChainScribe` Clarity contract is the core of the protocol. It implements:

### Data Maps & Variables

- `attestations`: Core attestation registry keyed by unique ID.
- `hash-index`: Lookup index for SHA-256 hashes and verification tracking.
- `user-stats`: Maps each principal to their number of attestations.
- `attestation-counter`: Global unique ID counter.
- `protocol-version`: Incrementable protocol version for upgrade control.

### Core Public Functions

| Function | Description |
|---------|-------------|
| `create-attestation(subject, hash)` | Registers a new document hash tied to a recipient principal. |
| `verify-attestation(id, hash)` | Verifies a provided hash against a stored attestation record. |
| `update-protocol-version(version)` | Admin-only function to increment protocol version. |

### Read-Only Utilities

- `get-attestation(id)`
- `get-user-stats(user)`
- `get-total-attestations()`
- `get-protocol-version()`
- `hash-exists(hash)`
- `get-verification-count(hash)`

---

## 🔄 Data Flow

### ➕ Creating an Attestation

1. **User** calls `create-attestation(subject, content-hash)`.
2. Contract:
   - Validates input hash and principal.
   - Increments `attestation-counter`.
   - Stores attestation record under generated ID.
   - Indexes the hash in `hash-index`.
   - Updates issuer’s stats.

### ✅ Verifying an Attestation

1. **Verifier** calls `verify-attestation(attestation-id, provided-hash)`.
2. Contract:
   - Fetches the attestation by ID.
   - Compares stored and provided hashes.
   - If matched, updates verification status and counter.
   - Returns a boolean indicating success or failure.

---

## 🧪 Security & Integrity Model

- **Immutability**: Once recorded, attestations cannot be modified.
- **Decentralization**: No third-party dependency; verification is self-sovereign.
- **Confidentiality**: Only fixed-length hashes are stored, preserving document secrecy.
- **Bitcoin Anchoring**: All data is ultimately settled to Bitcoin through Stacks Layer-2 consensus.

---

## 🔐 Access Control

- `update-protocol-version` is restricted to the **contract deployer** (defined via `CONTRACT_OWNER`).
- All other operations are permissionless and accessible to any principal.

---

## ⚠️ Error Codes

| Code | Meaning |
|------|---------|
| `u100` | Unauthorized caller |
| `u101` | Invalid attestation ID |
| `u102` | Attestation not found |
| `u103` | Invalid or malformed content hash |
| `u104` | Invalid principal |
| `u105` | Invalid protocol version |
| `u106` | Self-reference in attestation creation |

---

## ✅ Deployment & Testing

To deploy or interact with ChainScribe:

1. **Compile** with Clarity tools (e.g., Clarinet).
2. **Deploy** on Stacks testnet or mainnet.
3. **Call** contract functions via:
   - Stacks CLI
   - Custom frontend
   - API wrapper using Hiro Web/Stacks.js SDK

---

## 📄 License

MIT License — use freely for public or enterprise-grade use cases. Contributions welcome under open-source principles.

---

## 🤝 Contribution

Want to contribute or integrate ChainScribe?

- Fork the repo and submit a pull request
- File issues for bugs or feature suggestions
- Reach out if you're building document infrastructure on Stacks

---

## 🔗 Related Technologies

- [Stacks Blockchain](https://www.stacks.co)
- [Clarity Language](https://docs.stacks.co/write-smart-contracts/clarity-overview)
- [Bitcoin](https://bitcoin.org)
