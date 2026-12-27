# Pontmore — LDK Lightning Hold-Invoice Escrow

**A Pontmore-compatible, Lightning-first escrow service using an LDK hold invoice, Nostr coordination, and an independently enforced escrow authorization policy.**

Pontmore HTLC Escrow is an experimental implementation of a node-controlled Lightning escrow service for peer-to-peer Bitcoin/fiat swaps. It connects Pontmore's public coordination protocol to an LDK node and executes authorized settlement or refund operations.

The project separates three concerns:

* **Pontmore protocol:** Defines participant identities, escrow discovery, coordination history, authorization, and recovery rules.
* **Lightning node:** Holds the inbound payment with LDK manual-claim APIs and later claims or fails it.
* **Escrow daemon:** Generates and retains the preimage, enforces escrow-specific authorization, persists execution intent, reconciles payment outcomes, and publishes verified coordination results.

The implementation targets PIP-01 `lightning_hold_invoice` on the `lightning` network. The lock is a hold invoice issued by the escrow operator's LDK node.

The escrow operator controls the settlement capability and must be treated as trusted. The operator generates and keeps the preimage, runs the LDK node, and can claim or fail the held payment. Neither trading participant nor the resolver receives the escrow preimage or direct access to the node's settlement credentials.

This is an experimental proof of concept, not a claim of trustless or cryptographically enforced arbitration. A signed Nostr resolver decision authenticates the resolver. It does not force the LDK node to obey.

> **Protocol source of truth:** The canonical Pontmore protocol specifications and the exact versions pinned by a coordination determine interoperability. This README describes the intended implementation architecture; it does not override a PIP or a referenced service schema.

Implementation details live in [`docs/IMPL_GUIDE.md`](docs/IMPL_GUIDE.md). The LDK hold-invoice proof checklist lives in [`docs/LDK_HOLD_INVOICE_FEASIBILITY.md`](docs/LDK_HOLD_INVOICE_FEASIBILITY.md). [`docs/IMPL_GUIDE_LIGHTNING_HOLD_INVOICE.md`](docs/IMPL_GUIDE_LIGHTNING_HOLD_INVOICE.md) describes a separate agent-controlled construction and is not this repository's target design.

---

## 1. Protocol stack

```text
┌──────────────────────────────────────────────┐
│ PIP-00 — Agent Definition                    │
│ Public identity and capability discovery     │
└──────────────────────┬───────────────────────┘
                       │
┌──────────────────────▼───────────────────────┐
│ PIP-01 — Escrow Descriptor                   │
│ Kind 30361                                    │
│ lightning_hold_invoice on lightning           │
└──────────────────────┬───────────────────────┘
                       │
┌──────────────────────▼───────────────────────┐
│ PIP-02 — Coordination Event Chains           │
│ Kind 7300: immutable coordination root       │
│ Kind 7301: append-only coordination actions  │
└──────────────────────┬───────────────────────┘
                       │
┌──────────────────────▼───────────────────────┐
│ Pinned coordination profile                  │
│ pontmore/swap@1                               │
│ Swap terms, roles, deadlines, recovery rules  │
└──────────────────────┬───────────────────────┘
                       │
┌──────────────────────▼───────────────────────┐
│ Versioned escrow service schema              │
│ OpenAPI / AsyncAPI                            │
│ API, authorization, idempotency, reconciliation│
└──────────────────────┬───────────────────────┘
                       │
┌──────────────────────▼───────────────────────┐
│ Pontmore Escrow Daemon                        │
│ Preimage · Authorization · Persistence       │
└──────────────────────┬───────────────────────┘
                       │
┌──────────────────────▼───────────────────────┐
│ LDK / ldk-node                               │
│ receive_for_hash · claim · fail              │
└──────────────────────────────────────────────┘
```

PIP-01 advertises compatibility and references a machine-readable service schema. PIP-02 defines a shared coordination kernel, while the pinned profile defines the application-specific swap lifecycle. Neither PIP substitutes for the Lightning implementation or the service's execution logic.

The PIP-02 version and swap-profile version must be pinned explicitly. Unsupported versions must be rejected rather than silently translated.

---

## 2. Custody model

This repository implements a **node-controlled hold-invoice escrow**. The operator owns the LDK node and the preimage.

| Role | Responsibility |
| --- | --- |
| `swap/customer` | Customer participant. Economic role depends on swap direction. |
| `swap/agent` | Agent participant. Economic role depends on swap direction. |
| Bitcoin provider | Pays the escrow hold invoice. Derived from `direction` under `pontmore/swap@1`. |
| Bitcoin recipient | Receives the Lightning payout after a successful settlement. |
| `core/escrow` | Bound authority that confirms security and records settlement or refund. |
| `core/resolver` | Bound authority that resolves a dispute when the pinned profile permits disputes. |
| Escrow daemon | Holds the preimage, validates authorization, and executes the LDK claim or fail. |
| LDK node | Holds the inbound HTLC until the daemon claims or fails it. |

For `pontmore/swap@1`:

* `fiat_to_btc`: the customer sends fiat and the agent provides Bitcoin, so the agent funds the hold invoice and the customer receives the payout.
* `btc_to_fiat`: the agent sends fiat and the customer provides Bitcoin, so the customer funds the hold invoice and the agent receives the payout.

The customer and agent are trading participants. The escrow operator is a separate authority.

### Custody boundary

The intended construction is:

1. The daemon generates a preimage, stores it encrypted, and registers only the payment hash with LDK.
2. LDK returns a hold invoice. The node does not auto-claim the payment.
3. The Bitcoin provider receives the invoice privately and pays it.
4. LDK emits `PaymentClaimable` only after the full amount is held.
5. A valid authorization permits claim or fail.
6. The daemon executes the permitted operation and reconciles the result.

The preimage is a secret. It must not be published to Nostr, sent to trading participants or the resolver, or included in public evidence.

**Important:** A service-controlled preimage creates operator trust. Application-level authorization can make the honest implementation enforce policy, but cannot prevent a compromised or malicious operator from claiming, failing, or abandoning the held payment.

---

## 3. Architecture

```text
              BITCOIN PROVIDER
                     │
              Pays hold invoice
                     │
                     ▼
           ┌────────────────────┐
           │ LDK Lightning Node │
           │                    │
           │ receive_for_hash   │
           │ PaymentClaimable   │
           └─────────┬──────────┘
                     │
                     ▼
           ┌────────────────────┐
           │ Escrow Daemon      │
           │                    │
           │ Encrypted preimage │
           │ Authorization      │
           │ Durable execution  │
           │ Recovery worker    │
           │ Payment reconcile  │
           └─────────┬──────────┘
                     │
              Authorized outcome
                     │
              ┌──────┴──────┐
              │             │
           RELEASE         REFUND
              │             │
       claim_for_hash    fail_for_hash
       then pay the      if the actual
       recipient         state allows
              │             │
              └──────┬──────┘
                     │
                     ▼
             Verified outcome
                     │
                     ▼
             PIP-02 action chain
```

LDK can hold an inbound payment. `ldk-node` exposes `receive_for_hash`, which registers a payment hash and returns a BOLT11 invoice without auto-claiming. Incoming funds emit `PaymentClaimable` with `claimable_amount_msat` and `claim_deadline`. Settlement uses the version's manual claim API, currently documented as `claim_for_hash` or `claim_for_id`. Refund uses the matching fail API, currently documented as `fail_for_hash` or `fail_for_id`. Lower-level LDK equivalents are `create_inbound_payment_for_hash`, delayed `claim_funds`, and `fail_htlc_backwards`. LDK never claims on its own.

`ldk-node` requires `Config::manually_handle_unknown_bolt11_payments` for `receive_for_hash`. Payment hashes must never be reused. Pin the exact `ldk-node` or LDK version and use the claim and fail APIs that version actually exposes.

The implementation must still prove this lifecycle on regtest before advertising the escrow as operational. See [`docs/LDK_HOLD_INVOICE_FEASIBILITY.md`](docs/LDK_HOLD_INVOICE_FEASIBILITY.md).

### Component responsibilities

| Component | Responsibility |
| --- | --- |
| `lightning/` | LDK integration, hold-invoice handling, payment events, claim/fail, payout tracking. |
| `escrow/` | Funding validation, release/refund authorization and execution state. |
| `authorization/` | Validates participant, escrow and resolver authority against the root and pinned profile. |
| `coordination/` | Validates PIP-02 roots and linked actions, reconstructs state, and detects forks. |
| `nostr/` | Signs and publishes public coordination events; handles private messages. |
| `storage/` | Durable swap records, encrypted preimages, idempotency keys, execution intents and reconciliation checkpoints. |
| `recovery/` | Reconciles incomplete operations without independently granting economic authority. |

The escrow daemon must not equate a requested operation with a completed Lightning payment.

---

## 4. PIP-01 escrow descriptor

The public escrow descriptor is a kind `30361` addressable event. It declares the supported escrow type and networks and references a versioned service schema.

For this implementation, the intended declaration is:

* `escrow_type`: `lightning_hold_invoice`
* `networks`: `lightning`
* `service.schema.type`: `openapi` or `asyncapi`
* `service.schema.url`: an immutable or versioned HTTPS schema artifact
* `expires_at`: descriptor selection expiry
* `d` tag: stable descriptor identifier
* `t` tags: repeated `pontmore-network:lightning` filtering tag

Do not advertise `custodial_escrow` for this project. The PIP-01 subtype is `lightning_hold_invoice`. The trusted-operator boundary is documented here and in the service schema.

Illustrative descriptor content:

```json
{
  "version": 1,
  "escrow_type": "lightning_hold_invoice",
  "networks": ["lightning"],
  "service": {
    "schema": {
      "type": "openapi",
      "url": "https://escrow.example.com/schemas/ldk-hold-invoice-v1.json"
    }
  },
  "expires_at": 1780000000
}
```

This is an example, not a deployed descriptor. The service schema URL must resolve to the actual published schema before the descriptor is advertised as service-backed.

The descriptor MUST NOT contain:

* preimages or other settlement secrets;
* raw Lightning invoices;
* private payout instructions;
* API credentials or bearer tokens;
* private evidence or internal reconciliation records.

A descriptor does not prove that the service is online, solvent, safe, or trustworthy. Clients must validate the event signature, descriptor version, expiry, network compatibility, exact accepted event ID, and referenced schema.

---

## 5. PIP-02 coordination model

PIP-02 defines the coordination kernel and append-only event chain.

| Kind | Purpose |
| --- | --- |
| `7300` | Immutable coordination root |
| `7301` | Immutable coordination action |

The root binds the participants, authority identities, exact escrow descriptor revision, addressable descriptor coordinate, pinned profile and swap terms.

The action chain records state-changing claims through cryptographically linked actions. Each action references the root and its immediate predecessor. State is reconstructed by validating and replaying the chain, not by trusting relay arrival order or a database snapshot.

### Kernel actions

The escrow implementation must respect the meanings of the PIP-02 kernel actions:

* `core/accept`
* `core/decline`
* `core/secure`
* `core/authorize_settlement`
* `core/settle`
* `core/authorize_refund`
* `core/refund`
* `core/cancel`
* `core/expire`
* `core/open_dispute`
* `core/resolve_dispute`

These names are action values, not separate Nostr event kinds.

Swap-specific actions, including `swap/fiat_sent` and `swap/fiat_confirmed`, belong to the pinned swap profile `pontmore/swap@1`.

The current published PIP-02 draft uses version `2` for its generalized root and action content. Earlier version-1 swap chains must be validated only under the version-1 specification supported by the implementation; versions must not be mixed within a coordination.

### Required invariants

The implementation must enforce at least these kernel rules:

* Exactly one immutable root and one canonical linear action chain.
* Authority is derived from the root and the pinned profile.
* Only the bound `core/escrow` authority can publish `core/secure`, `core/settle` or `core/refund`.
* Settlement requires prior authorization.
* Refund requires prior authorization or a valid dispute-resolution effect authorizing refund.
* Settlement and refund are mutually exclusive final economic outcomes.
* Ordinary economic progression is frozen during a dispute.
* A fork freezes further economic action; relay order, timestamp or event ID must not select a winner.
* Unsupported versions, duplicate actions, replays and invalid predecessors are rejected.

`core/resolve_dispute` records a permitted resolution effect. It does not itself move funds. The bound escrow authority must still execute and record the authorized outcome.

---

## 6. Swap lifecycle

The exact swap states and action permissions are defined by the pinned swap profile and the service schema. The following is the intended application-level flow, not a replacement for those specifications.

### Phase A — Request and acceptance

1. The customer and agent agree on the swap terms.
2. The proposer publishes the immutable coordination root.
3. The root binds the agent, customer, escrow authority, resolver when required, exact PIP-01 descriptor event, descriptor coordinate and supported profile version.
4. The accepting participant accepts or declines through a valid linked action.
5. Private payment details are exchanged through the profile-defined private channel.

The root's `expires_at` governs an unaccepted coordination. It is not automatically the funding invoice's expiry, the HTLC `claim_deadline`, or the fiat deadline.

### Phase B — Funding

1. The daemon generates a preimage and computes the payment hash.
2. The daemon registers the hash with LDK through `receive_for_hash` or `create_inbound_payment_for_hash` and obtains the hold invoice.
3. The daemon persists the invoice reference, hash, amount, expiry, `min_final_cltv_expiry_delta`, and encrypted preimage.
4. The Bitcoin provider receives the invoice privately and pays it.
5. The daemon observes `PaymentClaimable` and the actual held amount.
6. The daemon validates hash, amount, claimable state, and multipart completeness.
7. The bound escrow authority publishes `core/secure` only when the inbound hold is claimable for the agreed amount and hash.

An invoice being created or delivered is not evidence that funding succeeded. Partial or incomplete funding is not `core/secure`. An incomplete funding attempt must be reconciled under the service schema.

### Phase C — Normal release

1. The fiat sender performs the agreed fiat-side action.
2. The fiat sender publishes `swap/fiat_sent`.
3. The fiat receiver confirms receipt and publishes `swap/fiat_confirmed`.
4. The fiat receiver publishes `core/authorize_settlement`.
5. The escrow daemon validates the action chain and authorization.
6. The daemon durably records the execution intent and claims the held payment with the preimage.
7. The daemon verifies the incoming claimed result.
8. It pays the Bitcoin recipient's Lightning invoice as a separate operation and tracks that payment independently.
9. It publishes `core/settle` only when the final outcome meets the service schema and profile's completion conditions.

A successful incoming claim does not prove that the recipient received the payout. If claim succeeds and payout remains pending, the daemon stays in `PAYOUT_PENDING` and must not publish a premature `core/settle`.

### Phase D — Refund and cancellation

A timeout, invoice expiry, `claim_deadline`, or external recovery condition does not independently authorize `core/refund`.

The implementation must distinguish:

* request expiry before acceptance;
* funding failure before the escrow becomes secure;
* cancellation before a final economic outcome;
* an authorized refund;
* a Lightning payment that has actually failed or been canceled;
* an ambiguous or incomplete payment state.

Under `pontmore/swap@1`, the Bitcoin provider may publish `core/authorize_refund` after `fiat_pay_by` elapses without valid `swap/fiat_sent`. A resolver `authorize_refund` effect may also authorize refund.

When refund is authorized, the daemon fails the held payment if the actual Lightning state still allows it, verifies the failed outcome, and publishes `core/refund` only when the refunded outcome is established.

If the underlying payment state is ambiguous, the coordination must remain unresolved or enter the profile-defined recovery path. The implementation must not invent a final outcome.

### Phase E — Dispute resolution

1. An authorized participant opens a dispute using the profile-permitted `core/open_dispute` action.
2. Ordinary progression and economic action freeze.
3. The bound resolver evaluates evidence under the accepted policy and profile.
4. The resolver publishes a signed `core/resolve_dispute` action with a permitted effect: `resume`, `authorize_settlement`, `authorize_refund`, or `cancel`.
5. The escrow daemon validates the resolver's authority and the linked action.
6. If the effect authorizes settlement or refund, the daemon executes the corresponding LDK operation and verifies the actual outcome.
7. The escrow authority publishes the final economic action only after reconciliation.

A resolver decision is an authorization record, not proof that Lightning settlement or cancellation succeeded, and not a command the LDK node is cryptographically forced to execute.

---

## 7. LDK integration requirements

LDK is a toolkit, not a complete production node service. The implementation must choose and pin the exact LDK or `ldk-node` components and versions and provide the required persistence, networking, chain access and operational services.

LND packages hold invoices as a node product. LDK can still implement the same lock if the daemon owns preimage storage, delayed claim, fail, claim-deadline handling, restart recovery, and payout reconciliation.

Before advertising this escrow as operational, complete the checks in [`docs/LDK_HOLD_INVOICE_FEASIBILITY.md`](docs/LDK_HOLD_INVOICE_FEASIBILITY.md) on Bitcoin regtest.

### Hold-invoice feasibility gate

* Can the pinned LDK stack create a hold invoice for an externally stored preimage?
* Can it retain an incoming payment in `PaymentClaimable` until application authorization?
* Can the application claim the payment only after the correct authorization?
* Can it fail the held payment safely when permitted?
* What happens at `claim_deadline`, after a process restart, and when a claim or fail result is ambiguous?
* Can the application recover the actual payment state after a crash without duplicating a payout?
* Does multipart funding become claimable only after the full amount is held?

Do not assume that `receive`, which auto-claims, is a hold invoice. Use `receive_for_hash` or `create_inbound_payment_for_hash`.

If the selected LDK APIs cannot provide the required construction safely, the project must implement and review the missing functionality at the appropriate layer. Do not claim compatibility until the test suite demonstrates the behavior.

### Node responsibilities

The Lightning adapter must provide a narrow interface to the escrow service for:

* hold-invoice creation from a daemon-generated payment hash;
* `PaymentClaimable` observation, including amount and `claim_deadline`;
* authorized claim and fail operations;
* outgoing payout creation and tracking;
* durable payment identifiers and reconciliation;
* startup recovery and operational health checks.

The authorization layer must not rely on an event callback alone as proof that a payment reached its final state.

Before `claim_deadline`, the daemon must claim or fail. LDK will fail the payment near expiry to protect the channel. A timeout is an external fact, not by itself a Pontmore refund authorization.

---

## 8. Service schema and API boundary

The referenced PIP-01 service schema defines the actual interface. It must document:

* service version and transport;
* authentication and authorization;
* escrow instance creation and participant binding;
* hold-invoice delivery and funding verification;
* claim, fail, refund and cancellation operations;
* payout invoice submission;
* evidence submission and resolver binding;
* supported dispute-resolution effects;
* exact timeout, `claim_deadline`, and recovery behavior;
* idempotency keys, errors and retry semantics;
* payment-state reconciliation;
* quote format and exact amounts where applicable.

Every operation that can move value must be authenticated, authorized, idempotent and recoverable after process failure.

The daemon should expose explicit execution states, such as:

```text
CREATED
FUNDING_PENDING
SECURED
SETTLEMENT_AUTHORIZED
SETTLEMENT_PENDING
PAYOUT_PENDING
SETTLED
REFUND_AUTHORIZED
REFUND_PENDING
REFUNDED
DISPUTED
RECONCILIATION_REQUIRED
```

These are internal implementation states. They are not automatically PIP-02 kernel actions or canonical protocol states. The service schema and pinned profile must define the mapping between internal states, profile actions and externally verified outcomes.

Never expose a public endpoint that accepts an arbitrary payment hash and preimage or executes a raw settlement command.

---

## 9. Timeouts, claim deadline and recovery

A Lightning HTLC has a finite protocol lifetime. A dispute cannot safely wait indefinitely for an outcome.

The service schema must distinguish at least:

* coordination acceptance expiry;
* funding-invoice validity;
* the accepted HTLC `claim_deadline` and relevant CLTV constraints;
* fiat-payment deadline;
* fiat-confirmation deadline;
* dispute-opening deadline;
* dispute-resolution deadline;
* operational safety margin.

Wall-clock seconds and block-height or CLTV deltas are different units and must not be compared as though they were interchangeable.

The service must ensure that the permitted resolution window fits within the actual `claim_deadline`, including sufficient time for execution and recovery. If that cannot be guaranteed, the trade must not be accepted with those terms.

Hold duration is typically hours. That window is tight for slow fiat confirmation or long disputes.

### External custody reconciliation

External Lightning state does not itself authorize a Pontmore economic action.

In particular:

* HTLC expiry, `claim_deadline` failure, or LDK auto-fail must not independently authorize `core/refund`.
* An absent `swap/fiat_confirmed` action must not be treated as proof that fiat was not received.
* A timeout must not select a default winner unless the pinned profile explicitly defines the relevant authorization and recovery path.
* A node restart or an ambiguous operation result must trigger reconciliation, not a second unguarded execution.
* Recovery must preserve the distinction between external payment facts and protocol authorization.

If a payment is canceled externally, the daemon records the verified fact and follows the permitted recovery path. It must not falsely publish a refund authorization or claim that a disputed coordination became canonical merely because an HTLC expired.

---

## 10. Persistence and idempotency

The daemon must assume that processes can crash between any two operations.

Persist, at minimum:

* coordination root ID and pinned profile version;
* accepted descriptor event ID and descriptor coordinate;
* participant and authority bindings;
* validated action-chain tip;
* escrow instance reference;
* funding invoice reference and payment hash;
* encrypted preimage;
* incoming payment state, claimable amount, and `claim_deadline`;
* outgoing payout invoice and payment state;
* authorization event ID and effect;
* durable execution intent and idempotency key;
* last successful reconciliation checkpoint.

Secrets must be encrypted at rest, excluded from logs and protected by strict process and filesystem permissions.

Persist execution intent before calling LDK. Before retrying a Lightning operation, reconcile the actual node state. Do not infer failure solely from a timeout or lost response. Duplicate `PaymentClaimable` events, MPP completion, restart, and ambiguous claim or fail results are reconciliation cases. The database is an execution journal; it does not override the validated public action chain or the node's actual payment state.

---

## 11. Public and private data

### Public Nostr events

Public coordination events should contain only the minimum data needed to validate the coordination and reconstruct its state.

They must not contain:

* preimages;
* raw Lightning invoices;
* payment credentials;
* bank or mobile-money details;
* raw evidence documents or screenshots;
* private investigation notes;
* service secrets or node credentials.

### Private application channel

Invoices, payout instructions and sensitive evidence travel through a private, profile-defined channel, such as Nostr Gift Wrap where implemented.

Private messages are supplementary. They do not replace, reorder or override the public coordination chain. Where a public action depends on a private payload, the pinned profile must define how that payload is committed to and verified.

A signed Nostr event authenticates its publisher; it does not prove the truth of a fiat-payment claim or the success of a Lightning operation.

---

## 12. Security model and limitations

### Security goals

* Trading participants cannot directly invoke the escrow node's claim or fail operations.
* Only a validated, authorized action can trigger the daemon's normal release or refund path.
* The resolver does not receive the preimage or Lightning credentials.
* Duplicate requests and replayed directives cannot trigger duplicate economic execution.
* Final protocol actions reflect verified external outcomes.
* Forks, ambiguous payment states and recovery failures freeze unsafe progression rather than selecting a winner automatically.

### Explicit limitations

**Trusted operator:** The operator controls the escrow execution path and the preimage. A compromised or malicious operator may claim, fail, or freeze funds outside the protocol's authorization policy.

**No atomic two-leg payment:** Claiming the incoming hold and paying the recipient are separate Lightning operations. If the incoming payment settles but the outgoing payout remains pending, the daemon must preserve `PAYOUT_PENDING`, retry safely and never claim the trade is fully settled prematurely.

**Finite HTLC lifetime:** Dispute and recovery must complete within the payment's `claim_deadline`, typically hours.

**Liquidity and HTLC slots:** Pending payments consume network resources. This construction is unsuitable for arbitrarily long settlement or dispute windows.

**LDK capability dependency:** Hold-invoice behavior must be demonstrated for the exact pinned implementation. It must not be inferred from generic Lightning payment support or from the auto-claim `receive` API.

**Experimental protocol:** Pontmore PIP-02 is a draft, and its generalized event-chain design remains experimental pending independent implementation evidence. Pin versions and use shared test vectors.

**No automatic cryptographic arbitration:** Nostr signatures authenticate the resolver's decision but do not force an LDK node to obey it. The node-controlled construction remains dependent on the operator's honest execution.

---

## 13. Other constructions

This repository's target design is the operator-controlled LDK hold invoice described above.

[`docs/IMPL_GUIDE_LIGHTNING_HOLD_INVOICE.md`](docs/IMPL_GUIDE_LIGHTNING_HOLD_INVOICE.md) describes an agent-controlled hold invoice. In that construction the agent holds the preimage and can ignore a resolver decision. That is a different trust model and is not the default for this project.

A stronger Bitcoin-native alternative is on-chain 2-of-3, where provider, recipient, and resolver keys jointly control settlement. That design is outside the current Lightning-first scope.

A proposed PTLC/adaptor-signature design must not be described as enforced merely because an adaptor signature or resolver key appears in the architecture. Fiat settlement has no adaptor secret to reveal. Any future subtype must declare its distinct custody, authorization and recovery properties through PIP-01 and its referenced service schema.

---

## 14. Proposed project structure

```text
pontmore-ldk-escrow/
├── README.md
├── docs/
│   ├── IMPL_GUIDE.md
│   ├── IMPL_GUIDE_LIGHTNING_HOLD_INVOICE.md
│   └── LDK_HOLD_INVOICE_FEASIBILITY.md
├── schemas/
│   └── ldk-hold-invoice-v1.openapi.yaml
├── src/
│   ├── lightning/
│   │   ├── adapter.rs
│   │   ├── payments.rs
│   │   └── reconciliation.rs
│   ├── escrow/
│   │   ├── lifecycle.rs
│   │   ├── authorization.rs
│   │   └── execution.rs
│   ├── coordination/
│   │   ├── root.rs
│   │   ├── action.rs
│   │   └── validation.rs
│   ├── nostr/
│   │   ├── events.rs
│   │   └── private_messages.rs
│   ├── recovery/
│   │   └── worker.rs
│   └── storage/
│       ├── models.rs
│       └── repository.rs
└── tests/
    ├── regtest/
    ├── authorization/
    ├── recovery/
    └── protocol-vectors/
```

This is a proposed organization. Modules should be introduced as implementation needs become concrete rather than treated as already implemented components.

---

## 15. Development roadmap

1. **Validate LDK feasibility:** Prove the held-payment lifecycle on regtest using [`docs/LDK_HOLD_INVOICE_FEASIBILITY.md`](docs/LDK_HOLD_INVOICE_FEASIBILITY.md).
2. **Build the Lightning adapter:** Expose hold-invoice creation, `PaymentClaimable` observation, claim/fail, payout tracking, and reconciliation.
3. **Implement PIP-02 validation:** Validate signatures, root binding, exact predecessor linkage, profile versions, authority and kernel invariants.
4. **Publish the PIP-01 schema:** Define the exact service operations, authorization, timeout, recovery and idempotency rules.
5. **Implement the durable execution journal:** Persist intent and the encrypted preimage before operations and reconcile after restarts.
6. **Implement release and refund:** Require explicit valid authorization, verify actual node outcomes and publish final actions only after reconciliation.
7. **Test dispute and fork handling:** Freeze economic execution on disputes and forks; recover only under the bound authority and pinned rules.
8. **Publish interoperability vectors:** Cover valid and invalid chains, authorization failures, duplicate actions, timeouts, node crashes, partial outcomes and recovery.
9. **Document the trust boundary:** Keep the operator-controlled LDK hold invoice distinct from the agent-controlled construction and from any future cryptographically enforced subtype.

## License

MIT
