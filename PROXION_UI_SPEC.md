# Universal Architecture (UI) for a Privacy‑Preserving “Connection Control Plane”

## 0. Purpose

Design a **universal** (tool‑agnostic) architecture for connecting two user devices (e.g., laptop ↔ phone) using:

* **Interactive authorization / claims negotiation** (UMA‑style)
* **Capability tokens with contextual caveats** (Macaroons‑style)
* **Delegation + revocation** (CapBAC‑style)
* **Decentralized identifiers + service discovery** (DID‑doc services)

**Normative language.** The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** are to be interpreted as described in RFC 2119.

---

## 1. Terms & Roles

### Actors

* **RO**: Resource Owner (the human initiating pairing / policy)
* **RP**: Requesting Party (the other device/user requesting access)
* **Client**: a software agent acting on behalf of the RP

### Components (logical)

* **RS** (Resource Server): the thing being protected (e.g., “local mic/STT session”, “relay endpoint”, “p2p accept socket”, “data channel bootstrap”, etc.)
* **AS** (Authorization Server): evaluates policies, gathers/verifies claims, issues tokens
* **Ticket Manager**: mints/verifies *permission tickets* (one‑time, short‑lived)
* **Credential Verifier**: verifies claims (OIDC, VC, device attestation, etc.)
* **Policy Engine**: evaluates policies (ODRL/ACP/WAC‑compatible adapters)

### Token types

* **PT**: Permission Ticket (one‑time “bootstrap” handle)
* **RPT**: Requesting Party Token (access token that encodes permissions)
* **CT**: Capability Token (macaroon‑like token with caveats; may be used as/inside RPT)

---

## 2. High‑Level Architecture

### Two‑plane model

1. **Control Plane (CP)**

* Handles: pairing, negotiation, claims, ticketing, policy decisions, revocation
* Does *not* need to see user content (e.g., audio, documents)

2. **Data Plane (DP)**

* Carries the actual payload (text messages, mic/STT output, etc.)
* Can be: direct LAN, public relay, p2p overlay, WebRTC, etc.

### Key requirement: Bootstrap capability

* RP obtains a **Connection Ticket** via an out-of-band mechanism.
* RP redeems ticket at AS using whatever proofs are required.
* AS issues a short‑lived capability (RPT/CT) with caveats.

---

## 3. Example EI Bootstrap Flow — Non‑Normative

> **Note:** This section describes one *existential instantiation (EI)* witness. The Universal Architecture does **not** require QR codes, web pages, or any specific UX. Universally, the only requirement is that the RP obtains a bootstrap handle out‑of‑band and redeems it with an Authorization Server.

### Phase A — Ticket issuance

1. RO requests the AS to create a new connection intent.
2. AS returns a **PT** + AS endpoint URL.
3. RO encodes into QR: { as, pt, nonce, optional ro_hint }

### Phase B — Ticket redemption (RP side)

1. RP scans QR → opens web page / app.
2. RP sends {pt, desired_permissions, claim_tokens…} to AS.
3. AS verifies claims, evaluates policy.
4. If missing claims: AS returns **interactive claims request**.
5. When satisfied: AS issues **RPT/CT**.

### Phase C — Data Plane bootstrap

1. RP presents RPT/CT to RS (or DP bootstrap service).
2. RS validates token + caveats in request context.
3. RS returns DP connection material: (ICE info, p2p address, short‑lived relay credentials, etc.)

---

## 4. Example “Connection Ticket” (Non‑Normative)

> **Note:** This example illustrates one possible wire representation. Field names, identifiers, and encodings are not normative.

```json
{
  "type": "ConnectionTicket",
  "version": "0.1",
  "as": "https://as.example.net",
  "pt": "b64url(permission-ticket)",
  "nonce": "b64url(96bit)",
  "requested": [
    {"resource": "urn:proxion:resource", "action": "sendText"},
    {"resource": "urn:proxion:resource", "action": "receiveText"}
  ],
  "constraints": {
    "aud": "<application-id>",
    "expiresInSec": 120
  },
  "hints": {
    "roDid": "<pairwise-identifier-optional>",
    "sessionLabel": "<human-readable-hint>"
  }
}
```

Notes:

* The PT is short‑lived.
* The RP can request a subset/superset; policy decides.

---

## 5. Minimal Threat Model (v0)

### Threats

T1. **QR leakage** (someone else scans the ticket)
T2. **Replay** of redeemed tickets / tokens
T3. **Token theft** (bearer token copied)
T4. **Phishing / confused deputy** (RP tricked into approving wrong session)
T5. **Over‑permission** (least privilege not enforced)
T6. **Correlation/privacy leakage** (global identifiers link device relationships)

### Baseline mitigations

* M1. PT is **one‑time + short TTL**; redeem invalidates.
* M2. RPT/CT includes **nonce + audience + expiration** caveats.
* M3. Bind token to proof: **holder‑of‑key** or **device key** caveat.
* M4. UI confirmation: RO sees RP’s presented claims + explicit approve.
* M5. Default policy: smallest permission set; explicit escalation via negotiation.
* M6. Use **pairwise / peer DIDs** for device↔device relationships.

---

## 6. Formalization in Predicate Logic (UI)

### 6.1 Sorts (Domains)

* **P**: Principals (humans, devices, services)
* **D**: Devices ⊆ P
* **S**: Services
* **R**: Resources
* **A**: Actions
* **T**: Times
* **Tok**: Tokens
* **Tick**: Tickets
* **C**: Claims
* **Pol**: Policies
* **Ctx**: Request contexts

### 6.2 Core predicates & functions

* `RO(p)` / `RP(p)` / `Device(d)` / `Service(s)`
* `Owns(p, r)`
* `Wants(p, a, r)` (RP intent)
* `Ticket(pt)` / `IssuedTicket(as, ro, pt, t)`
* `Redeemed(pt, rp, t)`
* `HasClaim(rp, c, t)`
* `ValidClaim(c, t)`
* `Req(ctx, rp, a, r, t)` (request context)
* `Policy(pol)` / `Applies(pol, r)`
* `Allows(pol, ctx)`
* `Issues(as, tok, rp, perms, t)`
* `Perm(tok, a, r)`
* `Caveat(tok, φ)` where φ is a predicate over `ctx`
* `Revoked(tok, t)`

### 6.3 Authorization rule schema

**(UMA‑style)**

* RS denies if no token:

  * `Req(ctx, rp, a, r, t) ∧ ¬∃tok Presented(rp, tok, t)` → `Deny(rs, ctx) ∧ OfferTicket(rs, as, pt)`

* AS grants if policy satisfied:

  * `Redeemed(pt, rp, t) ∧ VerifiedClaims(as, rp, t) ∧ ∃pol (Applies(pol,r) ∧ Allows(pol, ctx))`
    → `∃tok Issues(as, tok, rp, { (a,r) }, t)`

**(Capability / caveat checking)**

* RS allows iff token has permission AND all caveats hold AND not revoked:

  * `Presented(rp, tok, t) ∧ Perm(tok, a, r) ∧ (∀φ (Caveat(tok, φ) → φ(ctx))) ∧ ¬Revoked(tok,t)`
    → `Allow(rs, ctx)`

### 6.4 Delegation & attenuation

* `Derives(tok2, tok1)` means tok2 derived from tok1 by adding caveats and/or narrowing perms.
* Attenuation axiom:

  * `Derives(tok2, tok1) → (∀a,r (Perm(tok2,a,r) → Perm(tok1,a,r)))`
* Caveat monotonicity:

  * `Derives(tok2,tok1) → (∀φ (Caveat(tok1,φ) → Caveat(tok2,φ)) ∨ NewCaveat(tok2,φ))`

### 6.5 Revocation

* Default revocation via **short TTL**.
* Optional stateful revocation:

  * `Revoked(tok,t)` maintained by AS or RO.

### 6.6 Additional Authorization Axioms (UI)

* **Audience binding:**

  * `Presented(rp, tok, t) ∧ ¬AudienceOK(tok, ctx)` → `Deny(rs, ctx)`
* **Holder-of-key (anti-bearer):**

  * `Presented(rp, tok, t) ∧ ¬ProofOfPossession(rp, tok, ctx)` → `Deny(rs, ctx)`
* **Freshness:**

  * `Presented(rp, tok, t) ∧ ¬Fresh(tok, t)` → `Deny(rs, ctx)`

These axioms are technology-neutral; any cryptographic construction satisfying them is acceptable.

---

## 7. Normative Invariants (UI)

The following invariants **MUST** hold for any Proxion‑compliant system:

* **I1 (No Authority Amplification):** A derived capability MUST NOT grant permissions not present in its parent capability.
* **I2 (Single‑Use Tickets):** A Permission Ticket MUST NOT be redeemable more than once.
* **I3 (Finite Authority):** All tickets and capabilities MUST be time‑bounded.
* **I4 (Contextual Authorization):** Authorization decisions MUST depend on request context, not solely token possession.
* **I5 (No Global Identity Requirement):** Authorization MUST NOT require globally stable identifiers.
* **I6 (Audience & Possession):** Authorization MUST bind tokens to an intended audience and require proof‑of‑possession.

---

## 8. Lifecycle Semantics

### 8.1 Ticket lifecycle

`Created → Issued → Redeemed → Invalid`

* Only AS may issue tickets.
* Redemption invalidates the ticket irreversibly.

### 8.2 Capability lifecycle

`Issued → (Delegated)* → Used → Expired | Revoked`

* Capabilities may be delegated only via attenuation.
* Expired capabilities MUST be rejected.

---

## 9. Failure & Denial Semantics

* **Missing token:** RS MUST deny and MAY offer a ticket.
* **Invalid claims:** AS MUST deny issuance and MAY request additional claims.
* **Expired or revoked token:** RS MUST deny without fallback.
* **Policy conflict:** Denial is the default outcome.
* **Store unavailable:** System MUST fail closed.

---

## 10. Privacy Requirements (Normative)

* **P1 (Pairwise Identifiers):** Implementations SHOULD use relationship‑scoped identifiers.
* **P2 (Minimization):** Tokens MUST encode the minimum permissions required.
* **P3 (Unlinkability):** Coordination artifacts SHOULD NOT enable cross‑session correlation.
* **P4 (Store Opacity):** Coordination stores MUST NOT require visibility into protected content.

---

## 11. Conformance Criteria

A system is **Proxion‑compliant** iff:

* It satisfies all invariants in §7.
* It implements ticket and capability lifecycles per §8.
* It enforces failure semantics per §9.
* It meets privacy requirements in §10.
* It can be instantiated without requiring any specific identity system, transport, or application.

---

## 11A. EI₀ Mapping Notes (Non‑Normative)

This section explains how the **reference implementation (`proxion‑core`)** serves as an *existential witness* (EI₀) for the Universal Architecture.

It is **informative only** and does not impose additional requirements.

### Purpose of EI₀

EI₀ demonstrates that:

> ∃ an implementation that satisfies the Universal Architecture constraints.

It is not intended to be production‑ready, optimal, or complete.

---

### Mapping: UI Invariants → EI₀ Mechanisms

**I1 — No Authority Amplification**
EI₀ enforces attenuation structurally:

* Derived tokens are created only by narrowing `(action, resource)` sets.
* Caveats are additive and monotonic.

**I2 — Single‑Use Tickets**
EI₀ maintains minimal state:

* Permission Tickets are stored with a `redeemed` flag.
* Any second redemption attempt is rejected deterministically.

**I3 — Finite Authority**
EI₀ issues all tickets and capabilities with:

* explicit expiration timestamps
* mandatory TTL validation on every check

**I4 — Contextual Authorization**
EI₀ evaluates:

* caveats as predicates over request context (`Ctx`)
* authorization is never granted solely by token possession

**I5 — No Global Identity Requirement**
EI₀ treats principals as:

* ephemeral keys or local identifiers
* no requirement for usernames, WebIDs, DIDs, or accounts

---

### Mapping: Lifecycle Semantics → EI₀ State

**Ticket lifecycle**

* `Created / Issued`: ticket stored with TTL
* `Redeemed`: atomic state transition
* `Invalid`: TTL expiry or redemption

**Capability lifecycle**

* `Issued`: signed capability token
* `Delegated`: derived token with reduced authority
* `Expired`: TTL exceeded
* `Revoked`: optional revocation list entry

---

### Mapping: Failure Semantics → EI₀ Behavior

* Missing or invalid token → immediate denial
* Expired or revoked token → denial without retry
* Policy ambiguity → denial by default
* Store failure → fail‑closed

---

### Mapping: Privacy Requirements → EI₀ Choices

* Pairwise identifiers realized as:

  * per‑session public keys
* Minimization enforced by:

  * explicit permission enumeration
* Unlinkability preserved by:

  * no stable identifiers across sessions
* Store opacity preserved by:

  * opaque ticket and token blobs

---

### What EI₀ Deliberately Omits

* Identity providers (OIDC, Solid, UMA servers)
* Network transports
* Persistence beyond minimal ticket state
* UI flows or user consent screens

These omissions are intentional and preserve UI generality.

An example existential instantiation (EI) witness is documented separately and is not part of this specification.

---

## 12. Solid Integration Strategy (UI)

Solid is *not required for end users* in Phase 1.

### Optional Solid roles

* **Policy storage**: RO stores policies/consents in their pod.
* **Claim storage**: RO stores verifiable credentials or proofs.
* **Audit**: RS writes usage events to RO’s pod.

### Key idea

* Treat a Solid Pod as a **persistence / governance layer**, not as a prerequisite runtime dependency for pairing.

---

## 13. Design Rationale & Applicability (Informative)

This section situates the Universal Architecture with respect to prior work and known limitations identified in the literature. It is **informative** and introduces no new requirements.

### 13.1 Addressing known limitations in Solid/UMA

* **Runtime coupling**: Prior work notes tight coupling between authorization, storage, and transport. The two‑plane model (CP/DP) explicitly decouples authorization from data movement.
* **Bearer tokens**: Critiques highlight replay and theft risks. Proxion requires audience binding and proof‑of‑possession.
* **Global identifiers**: Solid literature identifies correlation risks. Proxion treats pairwise identifiers as a first‑class option, not an optimization.
* **Policy centralization**: UMA deployments often centralize policy. Proxion allows RO‑controlled policy location (local, Solid, or otherwise).

### 13.2 Capability systems and attenuation

* Capability research emphasizes least authority and monotonic attenuation. Proxion encodes this as a normative invariant (I1) and lifecycle rule.
* Contextual caveats address objections that pure CapBAC lacks environmental constraints.

### 13.3 Control‑plane / data‑plane separation

* Systems literature repeatedly calls for separating negotiation and consent from high‑throughput channels. Proxion’s CP/DP split operationalizes this recommendation.

### 13.4 Applicability to secure channel bootstrapping (Informative)

Without prescribing any transport, the architecture admits instantiations where:

* the **Control Plane** handles pairing, authorization, and delegation; and
* the **Data Plane** establishes a secure channel using independently defined mechanisms.

This makes the UI applicable to environments that require secure tunnel or channel bootstrapping, while remaining agnostic to the specific channel technology.

### 13.5 Future work directions identified in the literature

* Richer usage control (post‑authorization constraints)
* Interoperable conformance testing
* Privacy‑preserving audit and consent receipts
* Multi‑party and group delegation

These are intentionally left outside the current UI scope.

---

## Appendix B — Open Questions (Informative)

> These questions concern future EI design choices and do not affect UI conformance.

1. Which DP bootstrap do we want first (simplest “just works”):

* local LAN discovery
* public relay
* WebRTC
* p2p overlay

2. What is our **minimal claim** for Phase 1?

* “I possess this device key” (proof‑of‑possession)
* optional: user login, VC, or Solid WebID

3. Where do we want state?

* purely stateless (short TTL + caveats)
* minimal state (ticket redemption + optional revocation)
* richer state (audit + consent logs)
