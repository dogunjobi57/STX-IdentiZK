
# STX-identityZK -  Identity Protocol

## Overview

The **Identity Protocol** is a **privacy-preserving identity verification system** built on the Stacks blockchain using Clarity.

It allows users to:

* Register and manage decentralized identities.
* Link off-chain or on-chain verifiable credentials using **zero-knowledge proofs (ZKPs)**.
* Enable **verifiers** to validate proofs without accessing sensitive user data.
* Manage **verifiers**, proof registries, and identity revocation in a secure and transparent way.

The protocol uses **Merkle roots** and **proof hashes** to ensure cryptographic integrity while keeping all identity details private.

---

## ✨ Features

* **Privacy-preserving verification:** Uses hashes and Merkle proofs; no raw identity data is exposed.
* **Verifier registry:** Only approved verifiers can issue identity validations.
* **Proof lifecycle management:** Proofs can expire or be revoked if identities are compromised.
* **Multiple verification types:** Supports KYC, Age, Location, Accreditation, etc.
* **On-chain auditability:** Every proof and verification is transparently recorded on-chain.
* **ZKP-friendly design:** Structure supports integration with off-chain ZK proof systems.

---

## 🧱 Contract Structure

| Section                 | Purpose                                                                         |
| ----------------------- | ------------------------------------------------------------------------------- |
| **Constants**           | Error codes, identity statuses, verification types                              |
| **Data Maps**           | Persistent storage for identities, verifiers, proofs, and verification requests |
| **Private Functions**   | Internal helpers for hashing and proof validation                               |
| **Public Functions**    | Main logic for registering, verifying, and revoking identities                  |
| **Read-only Functions** | Non-mutating view functions for fetching data                                   |

---

## ⚙️ Constants

### Error Codes

| Name                      | Code | Meaning                                         |
| ------------------------- | ---- | ----------------------------------------------- |
| `ERR-UNAUTHORIZED`        | `u1` | Sender not authorized for this action           |
| `ERR-INVALID-PROOF`       | `u2` | Provided proof is invalid or mismatched         |
| `ERR-IDENTITY-EXISTS`     | `u3` | Identity already exists                         |
| `ERR-NO-IDENTITY`         | `u4` | Identity not found                              |
| `ERR-EXPIRED`             | `u5` | Proof or identity expired                       |
| `ERR-INVALID-VERIFIER`    | `u6` | Verifier not allowed for this verification type |
| `ERR-REVOKED`             | `u7` | Identity is revoked                             |
| `ERR-VERIFICATION-FAILED` | `u8` | Proof verification failed                       |

### Identity Statuses

| Name             | Code | Meaning                                        |
| ---------------- | ---- | ---------------------------------------------- |
| `STATUS-ACTIVE`  | `u1` | Identity is valid and active                   |
| `STATUS-REVOKED` | `u2` | Identity has been revoked                      |
| `STATUS-EXPIRED` | `u3` | Identity expired due to time or proof validity |

### Verification Types

| Name              | Code | Description                              |
| ----------------- | ---- | ---------------------------------------- |
| `TYPE-KYC`        | `u1` | Know-Your-Customer identity verification |
| `TYPE-AGE`        | `u2` | Age verification (e.g. over 18)          |
| `TYPE-LOCATION`   | `u3` | Geographical / jurisdiction verification |
| `TYPE-ACCREDITED` | `u4` | Accredited investor status               |

---

## 🧩 Data Structures

### Identities

Stores individual identity data:

```clarity
{ 
  identity-hash: (buff 32),
  owner: principal,
  status: uint,
  creation-height: uint,
  expiry-height: uint,
  verification-types: (list 10 uint),
  merkle-root: (buff 32),
  attestations: uint,
  revocation-height: (optional uint)
}
```

### Verifiers

Holds registered verifiers and their permissions:

```clarity
{
  verifier: principal,
  allowed-types: (list 10 uint),
  verifications-performed: uint,
  last-verification: uint,
  is-active: bool
}
```

### ProofRegistry

Contains registered zero-knowledge proofs:

```clarity
{
  proof-hash: (buff 32),
  identity-hash: (buff 32),
  verification-type: uint,
  creation-height: uint,
  expiry-height: uint,
  is-valid: bool
}
```

---

## 🧠 Core Logic

### `add-proof`

Registers a new proof for an existing identity.

```clarity
(add-proof identity-hash proof verification-type)
```

* **Caller:** Identity owner
* **Checks:**

  * Caller owns the identity
  * Identity is active and not expired
* **Effect:**

  * Hashes proof and stores it in `ProofRegistry`

**Returns:** `(ok proof-hash)` or error code

---

### `verify-identity`

Allows a registered verifier to validate a proof against an identity.

```clarity
(verify-identity identity-hash proof-hash verification-type)
```

* **Caller:** Verifier
* **Checks:**

  * Proof is valid and matches identity
  * Verifier is authorized for the given verification type
  * Proof not expired
* **Effect:**

  * Updates verifier statistics
  * Increments global `total-verifications` counter

**Returns:** `(ok true)` on success

---

### `revoke-identity`

Revokes an identity (by owner or contract admin).

```clarity
(revoke-identity identity-hash)
```

* **Caller:** Identity owner or contract owner
* **Effect:** Marks identity as `STATUS-REVOKED`

---

### `register-verifier`

Registers a new verifier.

```clarity
(register-verifier verifier allowed-types)
```

* **Caller:** Contract owner only
* **Effect:** Adds a verifier to the `Verifiers` map and marks as active

---

## 🧭 Read-only Functions

| Function            | Description                                                                   |
| ------------------- | ----------------------------------------------------------------------------- |
| `get-identity-info` | Returns stored data for a specific identity hash                              |
| `get-proof-info`    | Fetch proof metadata by proof hash                                            |
| `get-verifier-info` | Get verifier’s permissions and stats                                          |
| `is-identity-valid` | Check if an identity is active, not expired, and supports a verification type |

---

## 🔐 Security & Privacy

* **No plaintext identity data:** Only hashed identity references are stored.
* **Zero-knowledge compatible:** Off-chain proofs can be validated on-chain via `proof-hash`.
* **Controlled verification:** Only registered, active verifiers can run checks.
* **Immutable audit trail:** Every action is publicly verifiable on-chain.
* **Revocation support:** Owners can revoke compromised or invalid identities.

---

## 🚀 Usage Flow

### 1. Identity Creation (Off-chain)

* User generates an identity and its Merkle root.
* Hash the identity data + salt → `identity-hash`.
* Submit to contract via a separate `register-identity` function (not shown in snippet).

### 2. Add Proof

```clarity
(contract-call? .zkp-identity add-proof 
  0xABC123... ;; identity-hash
  0xFAE... ;; ZK proof
  u1 ;; TYPE-KYC
)
```

### 3. Verify Proof

```clarity
(contract-call? .zkp-identity verify-identity
  0xABC123... ;; identity-hash
  0xDDEE... ;; proof-hash
  u1 ;; verification-type
)
```

### 4. Revoke Identity

```clarity
(contract-call? .zkp-identity revoke-identity 0xABC123...)
```

---

## 📊 Global Counters

| Variable              | Purpose                                              |
| --------------------- | ---------------------------------------------------- |
| `next-request-id`     | Sequential ID for verification requests (future use) |
| `total-identities`    | Count of registered identities                       |
| `total-verifications` | Count of successful verifications                    |

---

## 🧰 Extensibility

You can extend this contract by:

* Adding a `register-identity` function for new users.
* Introducing additional verification types (e.g., biometric, academic).
* Integrating an off-chain ZKP verifier circuit (e.g., zkSNARK / zk-STARK).
* Supporting delegated verifiers or DAO-based verifier governance.

---

## 🧪 Example Integration

This contract can serve as an **on-chain proof anchor** for:

* **Web3 KYC providers** (Fractal, Civic, etc.)
* **DeFi compliance layers** (e.g., privacy-preserving AML)
* **DAO membership gating**
* **Decentralized credential systems** (e.g., Verifiable Credentials, DIDs)

---

## ⚖️ License

MIT License © 2025
Developed for decentralized identity and ZKP-based privacy systems.

---
