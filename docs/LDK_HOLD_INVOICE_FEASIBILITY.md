# LDK hold-invoice feasibility

This checklist is the proof gate for the Lightning-first escrow in [`README.md`](../README.md) and [`IMPL_GUIDE.md`](IMPL_GUIDE.md).

The target lock is an operator-controlled hold invoice on a pinned LDK or `ldk-node` version. The daemon generates the preimage, registers only the payment hash, and later claims or fails the held payment. Do not treat this document as evidence that the lifecycle already works. Record the pinned versions, commands, and results when the checks are run.

## Required APIs

On `ldk-node`, the hold path is:

* enable `Config::manually_handle_unknown_bolt11_payments`;
* create the invoice with `receive_for_hash` or `receive_for_hash_with_min_final_cltv_expiry_delta`;
* wait for `PaymentClaimable`, including `claimable_amount_msat` and `claim_deadline`;
* settle with the version's manual claim API (`claim_for_hash` or `claim_for_id`);
* refund with the version's fail API (`fail_for_hash` or `fail_for_id`).

On lower-level LDK, the equivalents are `create_inbound_payment_for_hash`, delayed `claim_funds`, and `fail_htlc_backwards`.

`receive` auto-claims and is not a hold invoice. Payment hashes must never be reused.

## Regtest checks

Run these on Bitcoin regtest against the exact pinned node version.

1. **Hold:** Pay the hold invoice and observe `PaymentClaimable`. Confirm the node does not claim until the daemon supplies the preimage.
2. **Amount:** Confirm `PaymentClaimable` appears only after the full agreed amount is held. Partial payment must not become `core/secure`.
3. **MPP:** If multipart funding is supported, confirm incomplete shards stay unclaimable and a complete set becomes claimable once.
4. **Delayed claim:** Leave the payment claimable across the intended fiat window, then claim with the stored preimage and observe the claimed or received outcome.
5. **Fail:** Fail a held payment and confirm funds return to the payer.
6. **Claim deadline:** Approach `claim_deadline` without claiming. Confirm LDK fails the payment in time to protect the channel, and confirm the daemon treats that as an external fact rather than an automatic `core/refund`.
7. **Restart while held:** Restart the node and daemon while a payment is claimable. Recover the same payment hash, amount, and deadline. Do not generate a second invoice or preimage for the same escrow instance.
8. **Restart during claim:** Crash after persisting settlement intent and again after calling claim. Reconcile node state before any retry. Do not claim twice or pay the recipient twice.
9. **Restart during fail:** Crash after persisting refund intent and again after calling fail. Reconcile before retrying.
10. **Ambiguous result:** Drop the claim or fail response and recover from node state rather than from the missing response.
11. **Payout pending:** Claim the inbound hold, leave the recipient payout unpaid, and confirm the daemon remains in payout-pending without publishing `core/settle`.
12. **Payout retry:** Fail or stall the recipient payout, then retry from persisted payout state without reclaiming the inbound hold.
13. **Duplicate event:** Replay `PaymentClaimable` after restart and confirm the daemon does not execute a second economic action.
14. **Hash reuse:** Attempt to register a previously used payment hash and confirm the implementation rejects it.

## Pass criteria

The escrow may be described as LDK hold-invoice compatible only after every check above has a recorded pass on the pinned version. Until then, documentation must describe the construction as experimental and unproven.

A passing hold-invoice lifecycle still leaves the operator trusted. The operator holds the preimage and can claim or fail outside Pontmore authorization.
