# Peer DID Method Specification (DIF) — LLM-friendly notes

Source: http://identity.foundation/peer-did-method-spec/index.html

**Purpose (high-level):** `did:peer` is a DID method meant for private, pairwise (or small-group) relationships without a public ledger. It’s designed to be cheap/fast and self-certifying via inception key entropy.

---

## Key ideas to retain

### What makes peer DIDs “self-certifying”
- The DID is derived (directly or indirectly) from public key material used at inception.
- If you receive a DID + DID Document, you can verify it was generated correctly from the claimed keys (“proof of control” via recomputation).

### CRUD reality
- Create: generate, then share out-of-band.
- Read/Resolve: only parties who received the DID can resolve it (local cache / agent database).
- Update: peer DIDs themselves are not updated; systems typically use rotation patterns instead.
- Delete: local deletion.

---

## Method 2 (`did:peer:2`) — multiple keys + optional services (short-form-like, no ledger)

### Encoding (generation)
Inputs: a set of keys, each with a **purpose** (verification relationship) such as:
- Authentication (verification)
- Key agreement (encryption)
- Assertion
- Capability invocation / delegation
Plus optional **service** entries.

Encoding rule (shape):
- DID prefix: `did:peer:2`
- Then 1+ **elements** separated by `.` (periods)
- Each key element is a **purpose code** + multibase-encoded public key
- Service elements are encoded JSON (base64url) prefixed by `S`

Purpose codes (common):
- `V` authentication (verification)
- `E` keyAgreement (encryption)
- `A` assertionMethod
- `I` capabilityInvocation
- `D` capabilityDelegation
- `S` service

### Resolving (`did:peer:2` → DID Document)
Normative approach (conceptually):
1. Start with empty DID Document contexts:
   - `https://www.w3.org/ns/did/v1`
   - `https://w3id.org/security/multikey/v1`
2. Set `id` = the DID being resolved.
3. Split the DID string into elements.
4. For each **key** element (purpose code in {A,E,V,I,D}):
   - Strip leading `.` and purpose prefix.
   - Treat remainder as the **encoded key**.
   - Create a verificationMethod entry:
     - `type`: `"Multikey"`
     - `id`: `#key-N` (N increments in appearance order)
     - `controller`: the DID being resolved
     - `publicKeyMultibase`: encoded key
   - Add `#key-N` to the correct verification relationship array.
5. For each **service** element:
   - Strip `.` and leading `S`
   - Base64url-decode, parse JSON
   - Expand abbreviations (e.g., `t`→`type`, `s`→`serviceEndpoint`, `dm`→`DIDCommMessaging`, etc.)
   - If service `id` missing, assign `#service`, then `#service-1`, `#service-2`, …

**Limitation:** with `did:peer:2`, you can’t express verification methods controlled by someone else (not the document controller).

---

## Method 3 (`did:peer:3`) — hash shortening of method-2
- Generate a method-2 DID.
- Remove the literal prefix `did:peer:2`.
- Compute SHA-256 of the remainder.
- Base58btc-multibase encode the hash.
- Result: `did:peer:3` + encoded hash

---

## Method 4 (`did:peer:4`) — short form + long form (static resolution once shared)
### Input Document
To create `did:peer:4`, start with an “Input Document” similar to a DID Document but:
- No root `id` (unknown until DID produced)
- All IDs and references are **relative** (e.g., `#key-1`)
- `controller` omitted if it’s the document owner (include if other)
Then:
1. JSON-stringify (no whitespace), UTF-8 encode
2. Multicodec prefix for JSON, then multibase (base58btc) encode → **encoded document**
3. SHA2-256 digest of encoded document, wrap as multihash, multibase (base58btc) encode → **hash**
4. Long form: `did:peer:4{hash}:{encoded document}`
5. Short form: `did:peer:4{hash}` (requires that you already obtained long form earlier to resolve)

---

## Security notes (practical takeaways)
- Invitations to connect are often plaintext (URL/QR), creating a TOFU / MITM window.
- Mitigations typically involve:
  - verification out-of-band via a trusted channel, or
  - verifiable credentials / stronger authentication once stakes rise.
- DIDComm encryption envelopes are used for confidentiality/integrity of protocol messages after connection.

---

## Suggested chunking for RAG
- Chunk A: overview + CRUD + self-certifying property
- Chunk B: method 2 encoding + purpose codes
- Chunk C: method 2 resolution algorithm + service decoding
- Chunk D: method 3 shortening
- Chunk E: method 4 long/short forms + input document algorithm
- Chunk F: security considerations (TOFU/MITM, proof of control, entropy)
