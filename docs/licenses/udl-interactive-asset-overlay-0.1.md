# UDL Interactive Asset Overlay 0.1

Status: **Unreviewed draft — do not publish or use for production licensing**

This document is a proposed custom licence definition for publication under
[ANS-105](https://github.com/ArweaveTeam/arweave-standards/blob/master/ans/ANS-105.md).
It is not an official version of the Universal Data License and has not been
reviewed by legal counsel.

## 1. Relationship to UDL 0.2

This licence incorporates the Universal Data License Version 0.2 ("UDL 0.2"),
permanently stored at Arweave transaction
`dE0rmDfl9_OWjkDznNEXHaSO_JohJkRolvMzaCroUdw`, except where this overlay
expressly changes the identity of the Licensee, the Interactive Right, its
term, transfer, renewal, or post-term display rights.

Undefined capitalised terms have the meanings given in UDL 0.2. If this
overlay conflicts with UDL 0.2 on one of the subjects listed above, this
overlay controls for that subject only.

## 2. Licensed Atomic Asset and Licensee

The **Licensed Atomic Asset** is the unique Atomic Asset whose `License` tag
identifies the Arweave transaction containing this licence definition.

The **Licensee** is the current beneficial owner of the Licensed Atomic Asset.
The canonical asset ledger is evidence of ownership. A transfer made solely
for escrow, marketplace listing, custody, bridging, or another agency purpose
does not transfer this licence unless the parties expressly designate it as a
change of beneficial ownership.

The Licensee may authorise employees, contractors, venues, and technical
operators to exercise the Licensed Rights on the Licensee's behalf. The
Licensee remains responsible for their compliance.

## 3. Interactive Right

During an Active Term, the Licensor grants the Licensee the non-exclusive,
non-sublicensable right to:

1. display and operate the Licensed Atomic Asset for private or commercial
   purposes;
2. invite people to interact with its intended interactive functions; and
3. create, preserve, and display the resulting states of the artwork.

States produced through the artwork's intended interactive functions are
**Authorised States** and are not prohibited Derivations. This licence does not
permit modification of the underlying source artwork, removal of attribution,
creation of unofficial copies presented as the Licensed Atomic Asset, or data
model training.

The Licensee must give reasonable credit to the creator and link to the
Licensed Atomic Asset where the medium reasonably permits it.

## 4. Initial Term

The `Interaction-Term-Days` value declared by the Arweave transaction
containing this licence definition must be a positive whole number. The initial
Active Term begins at the timestamp of the Arweave block that first confirms
the Licensed Atomic Asset and continues for that number of consecutive 24-hour
periods.

The term belongs to the Licensed Atomic Asset. A change of beneficial owner
transfers the remainder of the current term and does not restart it. The prior
owner's Interactive Right ends when beneficial ownership transfers.

## 5. End of Term and Permanent Final State

At the end of an Active Term, the Interactive Right and any commercial right
to operate the interactive experience are suspended. The final Authorised
State remains part of the permanent record.

After the Active Term, the Licensee and the public retain a perpetual,
worldwide, royalty-free right to retrieve, archive, and display the final
Authorised State in a non-interactive, read-only form with reasonable credit.
This surviving right does not permit new interactions, new states, misleading
representation that an expired activation remains live, or use of the final
state to create unrelated products or Derivations.

## 6. Renewal

If the Arweave transaction containing this licence definition declares
`Renewal-Fee`, `Currency`, and `Payment-Address`, the Licensed Atomic Asset's
current beneficial owner may renew the Interactive Right by paying the Renewal
Fee to the Payment Address in the declared Currency and publishing or retaining
verifiable evidence that identifies the Licensed Atomic Asset.

Each valid renewal adds another `Interaction-Term-Days` consecutive 24-hour
periods. If payment is confirmed before the current term ends, the renewal
begins at the current end time. If payment is confirmed after expiry, the
renewal begins at the payment confirmation time. Renewal restores the
Interactive Right to the same Licensed Atomic Asset and preserves its existing
state and history.

Payment by a former owner does not renew rights for that former owner. A third
party may pay on behalf of the current beneficial owner, but the rights remain
with the current beneficial owner.

## 7. Licence Definition Schedule

The Licensed Atomic Asset identifies this licence by setting its `License` tag
to the transaction ID of this licence definition. Bazar or another minting
client need not duplicate this definition's parameters on the asset.

The Arweave transaction containing this licence definition must declare:

| Tag | Required value |
| --- | --- |
| `Base-License` | `dE0rmDfl9_OWjkDznNEXHaSO_JohJkRolvMzaCroUdw` |
| `Interaction-Term-Days` | Positive whole number |
| `Renewal-Fee` | Positive decimal amount |
| `Currency` | Payment currency identifier |
| `Payment-Address` | Address compatible with the declared currency |

Publishing a different valid Schedule creates a separate, immutable licence
version with a different transaction ID. The Licensed Atomic Asset should also
use provenance tags to identify the creator and master/source artwork.

If a required Schedule value is absent or invalid, the Interactive Right is
not granted. The permanent read-only rights in Section 5 still apply to any
Authorised State validly produced during an earlier Active Term.

## 8. Licence Description, Not Technical Enforcement

This licence describes legal permissions and conditions. It does not require
or promise smart-contract, client, gateway, or other technical enforcement.
The availability or absence of technical controls does not change the stated
rights or obligations.

## 9. UDL 0.2 Terms Preserved

Except as expressly modified above, UDL 0.2 remains in effect, including its
conditions concerning applicable law, attribution, prohibited use,
warranties, liability, indemnification, and miscellaneous terms.
