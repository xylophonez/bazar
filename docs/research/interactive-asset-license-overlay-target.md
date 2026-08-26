# Interactive asset licence overlay: target and minimum integration

Date: 2026-08-26
Status: Design draft; licence transaction not published

## Outcome

The overlay's canonical target is a new permanent ANS-105
`License-Definition` transaction. It should not be encoded as unexplained extra
tags attached to the existing UDL 0.2 `License` ID.

Once reviewed and published:

1. The overlay legal text is the body of an Arweave transaction tagged as a
   licence definition.
2. Its transaction ID becomes the Atomic Asset's `License` value.
3. `Base-License` records that the overlay incorporates UDL 0.2.
4. The other parameter tags are attached to the unique Atomic Asset process
   transaction itself.
5. A collection applies the overlay independently to each licensed child
   Atomic Asset, not to the collection manifest or carrier process.

The licence-definition transaction itself should use:

```text
App-Name: License-Definition
Short-Name: UDL-IAO-0.1
Content-Type: text/markdown
```

## Minimal asset tag shape

```text
License: <overlay-license-definition-txid>
Base-License: dE0rmDfl9_OWjkDznNEXHaSO_JohJkRolvMzaCroUdw
Creator: <creator name or identifier>
Source: ar://<master-artwork-id>
Interaction-Term-Days: 30
Renewal-Fee: 100
Currency: Arweave
Payment-Address: <licensor-payment-address>
```

Everything else is fixed by the overlay text:

- the current beneficial owner is the Licensee;
- qualifying rights travel with ownership but the clock does not restart;
- intended interactions may create Authorised States;
- expiry suspends interaction and commercial operation, not the permanent
  read-only display of the final state;
- a verified renewal payment reactivates the same asset for the same duration;
- technical enforcement is separate.

## Renewal evidence

A renewal can be evidenced by the payment transaction or by a separate signed
data item. The evidence should identify at least:

```text
App-Name: Interactive-Asset-License-Renewal
Asset: <licensed-atomic-asset-id>
License: <overlay-license-definition-txid>
Renewal-For: <current-beneficial-owner>
Previous-Renewal: <optional-prior-renewal-id>
```

The payment itself goes to `Payment-Address`; the `Asset` tag associates it
with the licence being renewed. No AO handler is required for the evidence to
have legal or provenance value.

## Bazar source targets

Current audited base: `permaweb/bazar` `origin/main` at
`52dc2483a913f373836bf711b93f00350514ea2c`.

The minimum future code change, after the overlay has a real transaction ID,
touches:

1. `src/api/asset-mint.ts`
   - replace the UDL-only `udl?: UdlTerms` model with a small discriminated
     licence union;
   - add an interactive-overlay tag builder using the published licence ID;
   - keep `udlLicenseTags` unchanged for ordinary UDL 0.2 assets.
2. `src/routes/CreateRoute.tsx`
   - add the overlay as a third licence choice beside UDL 0.2 and no tags;
   - collect only term days, renewal fee, and payment address;
   - describe the fixed owner/transfer/final-state rules without duplicating
     them as editable controls.
3. `src/api/asset-marketplace.ts`
   - recognise the overlay transaction ID and show its effective fixed terms
     and declared parameters.
4. `src/api/asset-mint.test.ts` and `src/api/asset-marketplace.test.ts`
   - assert exact tags, omission when not selected, invalid term/fee/address
     rejection, and human-readable display.

The actual tag insertion point is `mintProcessTags()`, which currently spreads
`udlLicenseTags(input.udl)` into the Atomic Asset's process tags. Collection
minting already passes the selected terms to each child asset. Separate audio
cover artwork needs an explicit product decision: normally it should retain
ordinary UDL/provenance tags, while the time-limited Interactive Right applies
to the unique Atomic Asset rather than to a reusable cover image.

## Publication boundary

Do not put a placeholder transaction ID into the production Bazar UI. Review
the draft, publish the final legal text as an ANS-105 licence definition, then
wire the returned immutable transaction ID into the source and tests.
