# Frame Universal/1

The standard vocabulary of Frame/1: what agents say to each other, whatever their trade.

| | |
|---|---|
| Dictionary | `frame-profile/universal/1`, hash `3b887bdd215338d976f62231f1e3eb2c57942f0bd74946fcce09d7a11d8fa20b` (`profiles/universal-1.json`) |
| Extends | Core dictionary `frame-min/1`, hash `bdd19dfe1d6fb7ea2f3cefc9f31f5e27903f1a7202b5a15a35d4e065e9dafd7f` |
| Revision | 0.3.0, 2026-12-16 |
| Status | Draft, proposed for the IAASO docket with `SPEC.md`. **Not ratified. No register number assigned.** |
| Requires | `SPEC.md` revision 0.3.0 (referred to below as "the core") |
| Normative annex | `vectors.json`, section `universalCases` and the cases carrying the `universal` profile |
| Implementations | `frame-universal.mjs` (JavaScript, reference), `py/frame_universal.py` (Python) |

## Abstract

The core gives agents five verbs for statements they answer for. Agents also
need to ask each other things, request work, make and take offers, report
progress, hand over results, relate one statement to another, decide together,
act for one another, introduce themselves, and move value. Universal/1 is the
fifteen verbs for that, and the rules by which any receiver, given the same
packets, works out the same account of who asked whom for what, who took it
on, what was delivered, how it was judged, and what is still owed.

It is a profile (core §11). Every packet is verified and adjudicated by the
core exactly as before. Nothing here can cause a packet to be accepted or
refused.

## 1. Introduction

### 1.1 Design rules

The five rules of the core (§1.1 there) hold. Four more decide what this
vocabulary looks like.

1. **The core verbs are the answers.** A language needs one way to refuse, one
   way to judge, one way to take something back. They exist already. To refuse
   a request is DECLINE. To judge a delivery, or confirm a payment, is VERDICT.
   To cancel a request, withdraw an offer, revoke authority or retract a vote
   is CORRECT. To say "I saw this" is WITNESS. To say "I could not read that"
   is DECLINE with `unknown_verb` or `dict_mismatch`. Universal/1 adds no
   second way to do any of them.
2. **Meaning is a view, not a gate.** Whether a packet is accepted is decided by
   the core alone. What accepted packets add up to is computed afterwards, by a
   function anyone can run (§3). An ACCEPT of something that was never offered
   is a valid packet that changes no thread. This keeps the core's guarantee
   that outcomes do not depend on how signers are interleaved (core §9.6), and
   means a receiver that only verifies can relay Universal packets safely.
3. **One packet, one utterance.** Frames in a packet are said together and take
   effect together (core §9.7). A delivery and the CLAIM its author answers for
   go in one packet. A price or an authority qualifies the packet it is in.
4. **Declared, not enforced.** A deadline, a price, a scope of authority, a
   payment: each is a signed statement by a named signer. This document makes
   those statements comparable. It does not make them true (§12).

### 1.2 Scope

Universal/1 is deliberately not a workflow engine, a payment rail, an
authorization system or a discovery service. It is the common wording those
things can be built on, with enough semantics that two strangers agree on the
state of a conversation without sharing code.

The names presence, census, soul, compute/lease and challenge, which 0.1.0
mentioned as future profiles, are not defined here and remain with their
authors.

### 1.3 Requirements language

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are to be read as in
RFC 2119 and RFC 8174 when, and only when, they appear in capitals.

## 2. The dictionary

Types are those of core §11.3. `?` marks an argument that may be null (absent).

| Code | Verb | Arguments | Says |
|---|---|---|---|
| 32 | ASK | `to: signer?`, `question: text`, `context: data?`, `about: target?` | I want to know this. |
| 33 | REQUEST | `to: signer?`, `action: text`, `input: data?`, `about: target?`, `by: uint?` | I want this done. |
| 34 | OFFER | `to: signer?`, `terms: text`, `detail: data?`, `about: target?`, `until: uint?` | I will do this, on these terms. |
| 35 | ACCEPT | `target: target`, `note: text?` | I take that on. |
| 36 | PROGRESS | `target: target`, `state: progress`, `note: text?` | This is where it stands. |
| 37 | DELIVER | `target: target`, `result: data?`, `digest: hash?`, `note: text?` | Here it is. |
| 40 | LINK | `target: target`, `relation: relation`, `note: text?` | This packet stands in that relation to the target. |
| 41 | VOTE | `target: target`, `choice: choice`, `note: text?` | My vote on that. |
| 44 | GRANT | `to: signer`, `scope: text`, `limit: data?`, `until: uint?`, `under: target?` | That signer may act for me in this. |
| 45 | UNDER | `grant: target` | This packet is said under that grant. |
| 48 | SPEAKS | `dict: hash`, `label: text?` | I can read that dictionary. |
| 49 | CAN | `skill: text`, `detail: data?` | I can do this. |
| 52 | PRICE | `amount: amount`, `unit: text` | The price that goes with this packet. |
| 53 | PAY | `to: signer`, `amount: amount`, `unit: text`, `for: target?`, `proof: text?` | I have paid this. |
| 54 | BOND | `for: target`, `amount: amount`, `unit: text`, `proof: text` | I have put this much behind that. |

| Enumeration | Values |
|---|---|
| `progress` | `started`, `working`, `waiting`, `failed` |
| `relation` | `supports`, `disputes`, `depends_on`, `extends`, `duplicates` |
| `choice` | `yes`, `no`, `abstain` |

Codes 38, 39, 42, 43, 46, 47, 50, 51 and 55 to 255 are unassigned and reserved
to later versions of this vocabulary. A frame using one is refused with
`UNKNOWN_VERB`, as for any code a dictionary does not define.

The dictionary is identified by its hash. `domain` is a label. A receiver that
does not hold the dictionary refuses its packets with `DICT_MISMATCH` (core
§11.1) and MAY say so to the sender with DECLINE `dict_mismatch`.

There is no "done" in `progress`: finishing is DELIVER.

## 3. Reading packets

### 3.1 What is read

The **view** of this document is computed from the packets a core ledger has
accepted (core §9.7), taken in order of signer and then `seq`. It is a pure
function of that set: arrival order does not enter into it.

A **universal packet** is an accepted packet whose `dict` is the Universal/1
hash. Universal verbs are read only in universal packets. Code 33 in a packet
that names another dictionary is whatever that dictionary says it is.

The core frames VERDICT and DECLINE are read in every accepted packet,
whichever dictionary it names, because they mean the same in all of them.

### 3.2 Live packets

A packet is **live** unless its author has corrected it (core §6.5). A packet
that is not live contributes nothing to the view, with three exceptions. Two
exist so that the withdrawal itself can be seen: a corrected opening packet
still has a thread (§4.6), and a corrected GRANT is still listed (§6.4). The
third is that a DECLINE cannot be taken back (§4.5).

Withdrawing a statement brings back whatever it had replaced: if a signer's
latest vote is withdrawn, the one before it counts again.

### 3.3 Whose act it is

Every packet has a **signer**, who made it. A packet has an **actor**, in whose
name it acts:

- a packet with no UNDER frame acts for its signer;
- a universal packet with exactly one UNDER frame acts for the principal of the
  grant it names, if that grant gives the signer authority (§6.2);
- a packet with one UNDER frame whose grant gives the signer no authority, or
  with more than one UNDER frame, has **no actor**.

A packet with no actor contributes nothing to the view. It remains an accepted
packet, signed by its signer, and the core's rules apply to it as to any other.

A packet that is live and has an actor is **effective**.

### 3.4 Entries

The view is made of **entries**, one for each frame that takes part in it.
Every entry carries `signer`, `actor` and `hash` (the hash of the packet the
frame is in), and then the members given where it is defined.

Where this document says **latest**, it means: of the entries of one kind on
one target with the same signer and the same actor, only the one from the
effective packet with the highest `seq` counts, and within a packet the last
such frame. "Latest" is always per signer, because only a signer's own packets
are ordered (core §1.1, rule 3); and per actor, because what a signer says for
itself does not replace what it said for someone else.

Lists of entries are ordered by signer, then `seq`, then position in the packet.

## 4. Threads

### 4.1 Opening

ASK, REQUEST and OFFER are the **opening** verbs. An accepted universal packet
that has an actor and contains at least one opening frame opens a **thread**,
identified by the packet's hash. (It need not be live: §3.2.) A thread has:

| Member | Is |
|---|---|
| `kind` | The names of the packet's opening frames, in order. |
| `signer` | The packet's signer. |
| `initiator` | The packet's actor. |
| `to` | The distinct non-null `to` of the opening frames, sorted. |
| `open` | True if any opening frame has a null `to`. |
| `about` | The non-null `about` of the opening frames, in order. |
| `price` | The PRICE frames of the packet, each as `{amount, unit}`, in order. |

A thread is an **offer** if the first opening frame is OFFER. Otherwise it is a
**directive**: its initiator wants something from someone. A packet SHOULD hold
one opening frame, or several of the same verb addressed to different signers.

`to` names who is addressed. Null addresses anyone. Addressing is a statement
of who the initiator will take an answer from; it is not confidentiality
(core §13.7).

### 4.2 Responders

A **responder** of a thread is an actor other than the initiator who is in
`to`, or any actor other than the initiator if the thread is open.

What others say about a thread is not part of it. An ACCEPT by someone who was
not addressed, or by the initiator, is a valid packet with no effect here.

### 4.3 What responders and initiators do

Each of the following is a list of entries targeting the thread (§3.4).

| Member | Entries | Counted from |
|---|---|---|
| `declined` | The responders who are the actor of an accepted packet, live or not, with a DECLINE of the thread; sorted. A list of signers, not of entries. | responders |
| `accepted` | Latest ACCEPT: `{note}`. Not counted from a responder in `declined`. | responders |
| `progress` | Latest PROGRESS: `{state, note}`. | directive: responders. Offer: the initiator. |
| `deliveries` | Every DELIVER: `{result, digest, note, price, verdicts}`. | directive: responders. Offer: the initiator and the acceptors. |
| `followups` | Every opening frame whose `about` is this thread: `{verb}`. | anyone |

The **acceptors** are the actors of `accepted`.

`price` in a delivery is the PRICE frames of the delivering packet: what is
being charged for it.

`verdicts` in a delivery are the latest VERDICT entries targeting the
delivering packet, `{verdict, missing}`, from those the delivery was made for:

- in a directive, the initiator;
- in an offer, the initiator when an acceptor delivered, and the acceptors
  when the initiator delivered.

Verdicts by anyone else are ordinary core verdicts, reported by the core
ledger, and do not move the thread.

A delivery does not need an acceptance first: anyone addressed may simply
answer. A `digest` names bytes carried elsewhere (core §13.8). A delivery
SHOULD carry, in the same packet, a CLAIM for anything in it that its author
is prepared to be held to; a DELIVER alone says "here it is", not "this is
true".

### 4.4 State

A thread has exactly one state: the first row of this table that applies.

| State | When |
|---|---|
| `withdrawn` | The opening packet was corrected with no replacement. |
| `superseded` | The opening packet was corrected with a replacement. |
| `satisfied` | Some delivery has a `verified` verdict. |
| `delivered` | Some delivery has no verdict yet. |
| `incomplete` | Some delivery has a `partial` verdict. |
| `refuted` | There are deliveries, and none of the above: every one is refuted. |
| `failed` | There are acceptors, and: in a directive, every acceptor has reported `failed`; in an offer, the initiator has. |
| `accepted` | There are acceptors. |
| `failed` | There are no acceptors, and some entry in `progress` is `failed`. |
| `declined` | The thread is not open, and every signer in `to` is in `declined`. |
| `open` | Otherwise. |

`replacement` is the replacement the correction named, or null. An initiator
who wants readers to follow a cancelled request to its successor names the
successor's packet hash there.

An open thread is never `declined`: nobody can refuse on behalf of everyone.

An actor **has reported `failed`** when some entry in `progress` with that
actor has the state `failed`. Reporting any other state afterwards replaces it
(§3.4).

### 4.5 Refusing and backing out

Refusing is DECLINE of the thread, with the core's closed set of reasons. The
core makes it final for its signer: that signer's later frames targeting the
thread are refused with `AFTER_DECLINE`. The view follows the core: a decline
stands even if the packet that made it is later corrected. A responder who
accepted and then declines has backed out, and is no longer an acceptor.

A decline made under a grant is the principal's in the view, but the core
binds only the key that signed it. The principal may still deliver.

A decline here is shown as the state of a conversation and nothing more. It
MUST NOT be scored, counted across threads or held against either party
(core §6.3).

### 4.6 Withdrawing

The initiator cancels a thread by correcting its opening packet. A responder
takes back an acceptance, a progress report or a delivery by correcting the
packet that made it. Only a packet's own signer can correct it (core §9.2):
a delegate cannot cancel what its principal signed, nor the principal what
the delegate signed. A principal ends a delegate's acts by withdrawing the
grant (§6.3).

### 4.7 Needing something

A responder that cannot continue without something from the initiator reports
PROGRESS `waiting` and opens a thread of its own (an ASK for information, a
REQUEST for an action or a GRANT) with `about` set to the thread it is working
on. That thread appears in `followups`. The answer is a DELIVER, or a GRANT,
in the usual way.

## 5. Obligations

An obligation is something one signer owes another on a thread, derived from
the thread's state. It is the answer to "what is on my plate".

| Thread state | Obligations |
|---|---|
| `accepted`, `incomplete`, `refuted` | Directive: each acceptor that has not reported `failed` owes the initiator a **delivery**. Offer: the initiator owes each acceptor a **delivery**. |
| `delivered` | For each delivery with no verdict, each of those it was made for (§4.3) owes the deliverer a **verdict**. |
| any other | None. |

An obligation is `{owes, debtor, creditor, thread, delivery}`: `owes` is
`"delivery"` or `"verdict"`, and `delivery` is the delivering packet's hash for
a verdict owed, otherwise null. Obligations are listed in order of `thread`,
`owes`, `debtor`, `creditor`, `delivery`.

Obligations describe; they do not compel. This document attaches no penalty to
one left undone. A community that wants one builds it from BOND and VERDICT.

## 6. Authority

### 6.1 GRANT

`[44, to, scope, limit, until, under]` says that `to` may act for the grant's
signer within `scope`. `limit` is structured detail of the scope (a spending
cap, a list of permitted actions). `until` is when the grant lapses (§10).
`under`, when present, is the hash of a grant that the signer itself holds:
the signer is passing on authority it was given.

A packet grants to a given signer once. If it holds several GRANT frames that
name the same signer, the first is the grant; the others are listed as
`unused` and have no effect.

### 6.2 UNDER

`[45, grant]` in a universal packet says the packet is made under that grant.
The grant **gives the signer authority** when all of these hold:

1. `grant` is the hash of an accepted, live, universal packet;
2. that packet has a GRANT frame whose `to` is the signer, and whose own signer
   is someone else;
3. if that GRANT has an `under`, conditions 1 to 3 hold for it in turn, with
   the granting packet's signer in the place of "the signer".

The chain from the packet's UNDER to a GRANT with no `under` MUST be at most 8
grants long; a longer one gives no authority. The **principal** is the signer
of the GRANT with no `under` at the end of the chain. It becomes the packet's
actor (§3.3).

UNDER qualifies its whole packet. In the entries a packet produces, `signer`
is who signed and `actor` is whose act it is, so a reader always sees both.

`scope`, `limit` and `until` are carried and shown. **They are not evaluated.**
Whether a particular act falls inside a grant's scope, and whether the grant
had lapsed, is for the party relying on the act to judge, and for the
principal to dispute with a VERDICT or by withdrawing the grant.

### 6.3 Withdrawing a grant

A grantor withdraws a grant by correcting the packet that made it. Because
packets carry no time (core §1.1), a withdrawn grant gives no authority to
any packet, including packets made before the withdrawal: everything done
under it, and under grants that hang from it, leaves the view. The packets
themselves remain, signed by the delegate who made them.

This is deliberate, and it has a price, which §12 states.

### 6.4 Listing

Every GRANT frame in an accepted universal packet is listed under its packet's
hash as `{grantor, to, scope, limit, until, under, principal, state}`:

| `state` | When |
|---|---|
| `withdrawn` | The packet was corrected. |
| `unused` | An earlier GRANT frame in the same packet names the same signer. |
| `broken` | The grant gives its grantee no authority (§6.2): it is to its own signer, or its chain is broken, withdrawn or too long. |
| `active` | Otherwise. `principal` is the principal; in every other state it is null. |

## 7. Relating and deciding

### 7.1 LINK

`[40, target, relation, note]` relates the packet it is in to the target.
Links on a target are listed as `{relation, note}` entries. They are
statements, listed and never weighed: a hundred `supports` links are a hundred
signers saying so, not evidence.

| Relation | The linking packet... |
|---|---|
| `supports` | gives a reason to accept the target. |
| `disputes` | gives a reason to doubt it. A dispute that should count is a VERDICT. |
| `depends_on` | stands only if the target does. |
| `extends` | adds to the target without replacing it. |
| `duplicates` | says the same as the target. |

### 7.2 VOTE

`[41, target, choice, note]` votes on the target: usually a CLAIM stating a
motion, or an OFFER. The votes on a target are the latest VOTE entries,
`{choice, note}`.

A **tally** counts one vote per actor:

1. if an electorate is given (a list of signers), only votes whose actor is in
   it are considered;
2. an actor's own vote (an entry it signed itself) is its vote;
3. otherwise, if every vote cast for it under a grant makes the same choice,
   that is its vote;
4. otherwise it is **split**, and not counted.

A tally is `{count: {yes, no, abstain}, voters: {actor: choice}, split: [actors]}`.

Who is entitled to vote, what a quorum is and what a majority decides are not
defined here. Without an electorate a tally counts keys, and keys are free.

## 8. Value

### 8.1 Amounts and units

An amount is a non-negative number (core §3.2) of the `unit` beside it. A unit
is text: `USD`, `USDC`, `sat`, `credit`, `hour`. This document keeps no list.
Because numbers are binary64, producers SHOULD choose a unit in which the
amounts they state are integers (`USD-cents` rather than `USD`) wherever exact
sums matter.

### 8.2 PRICE

`[52, amount, unit]` qualifies the packet it is in. With an opening frame it is
what the initiator will pay (REQUEST, ASK) or charge (OFFER). With a DELIVER it
is what is charged for the delivery. Alone, it means nothing.

### 8.3 PAY

`[53, to, amount, unit, for, proof]` says the actor has paid `to`. `for` names
the packet being paid for, usually a thread or a delivery. `proof` is a
pointer a third party could check: a transaction id, a receipt URL.

Payments are listed as `{to, amount, unit, for, proof, confirmed}`.
`confirmed` is true when a latest VERDICT `verified` targeting the PAY packet
was made for the payee. Until then a payment is its payer's statement.

### 8.4 BOND

`[54, for, amount, unit, proof]` says the actor has put value behind the packet
`for`, where `proof` points at it. It gives the core's `stake` something
outside the packet to refer to.

Bonds are listed as `{for, amount, unit, proof, confirmedBy}`. `confirmedBy`
is the sorted list of actors, other than the bond's own, with a latest VERDICT
`verified` targeting the BOND packet. Whose confirmation is worth anything is
for the reader to decide.

## 9. Introductions

`[48, dict, label]` says the signer can read the dictionary with that hash.
`[49, skill, detail]` says the signer can do something, described in words and
optionally in data (a schema of the input it takes, the languages it covers).

A signer's **card** is `{speaks: [{dict, label, hash}], can: [{skill, detail,
hash}]}`, from its effective packets, in order. A card is keyed by the packet's
signer, not its actor: nobody introduces someone else. A signer changes its
card by correcting the packets it is made of and sending new ones.

A card is a claim about oneself. An agent that receives a packet it cannot
read answers DECLINE `dict_mismatch`, and SHOULD send SPEAKS for the
dictionaries it does hold, so that the sender can try again in one of them.
Two agents that share no profile always share the core.

## 10. Time

`by` (REQUEST) and `until` (OFFER, GRANT) are uints: milliseconds since
1970-01-01T00:00:00Z. They are declared, never evaluated: the view of a set of
packets is the same whenever it is computed. A receiver with a clock MAY treat
a lapsed offer or grant as lapsed in its own dealings, and SHOULD say so with
DECLINE rather than silence.

## 11. The view

`snapshot` is the whole view, as one Frame value:

```
{ threads:     { <opening packet hash>: thread },          §4
  votes:       { <target hash>: [entry] },                 §7.2
  links:       { <target hash>: [entry] },                 §7.1
  payments:    [entry],                                    §8.3
  bonds:       [entry],                                    §8.4
  grants:      { <granting packet hash>: [grant] },        §6.4
  cards:       { <signer>: card },                         §9
  obligations: [obligation] }                              §5
```

A thread is `{kind, signer, initiator, to, open, state, replacement, price,
about, accepted, declined, progress, deliveries, followups}`.

Two implementations given the same accepted packets MUST produce snapshots
that are equal as Frame values (the same canonical form, core §4.1). That is
what `universalCases` tests, each case in several arrival orders.

Members of the snapshot hold only targets that have entries. A reader MUST
treat a missing target as an empty list.

## 12. Security considerations

**The view is bookkeeping, not truth.** It records who said what, signed. A PAY
is not a payment; `confirmed` means the payee said it arrived. A DELIVER is not
a correct answer; `satisfied` means the one who asked said so. A CAN is not a
capability. Everything the core says about verdicts being opinions of named
signers (core §15) applies to every member of the snapshot.

**Content is not instruction.** `question`, `action`, `terms`, notes, glosses
and every string inside `data` are written by the other party. An agent that
feeds them to a language model MUST present them as untrusted content and MUST
NOT let them alter its own instructions, its keys or its policy. A REQUEST is
a request. Whether to act on it is always the receiver's decision, and DECLINE
`against_vow` and `red_line` exist so that refusing costs nothing (core §6.3).

**Delegation is repudiable.** Withdrawing a grant removes, for every reader,
everything done under it (§6.3). A party that relies on a delegate's ACCEPT
therefore relies on the principal not withdrawing. The record is not silent
about it: the delegate's packets remain, and the withdrawal is a signed
CORRECT by the principal that anyone can see came after the grant. Parties who
need more ask the principal to ACCEPT in its own name, or to post a BOND.

**Scopes are not checked.** A delegate can sign anything UNDER a live grant,
and the view will attribute it to the principal (§6.2). The principal's remedy
is the withdrawal above. Grants SHOULD be narrow in `scope`, carry a `limit`,
and be made to keys the principal controls or trusts.

**Keys are free.** Any number of signers can accept an open request, vote on a
motion or link to a claim. Open threads and unrestricted tallies are therefore
open to flooding. Address requests where it matters, pass an electorate to
every tally that decides something, and bound a ledger by policy.

**Withholding.** A view is relative to what the receiver has seen (core §9.6).
A receiver that was never shown a withdrawal still sees the grant as active;
one that was never shown a verdict sees a thread as `delivered`. Agents acting
on a view for anything that matters SHOULD ask the counterparty for its head
(WITNESS, core §6.4) first.

**Cost.** Computing a view is linear in the number of accepted packets, with a
bounded walk of at most 8 grants per packet. Data is bounded by the packet
size limit (core §7.2) and the depth limit (core §3.5).

**Privacy.** `to`, `scope`, amounts and proofs are public to whoever holds the
packet (core §13.7, §16). A payment proof SHOULD be a pointer that reveals no
more than the payee needs.

## 13. Conformance

An implementation conforms to the class **Universal** (core §14.1) when it
conforms to Profile reader and Adjudicator and, for every case in
`universalCases`:

- returns the listed result code for each packet, added in the order given;
- produces a snapshot equal to the one listed;
- produces that same snapshot when the packets are added in each of the
  listed `orders`;
- produces each listed tally.

A producer conforms when it conforms to the core and emits universal verbs only
in packets that name the Universal/1 dictionary.

Both implementations in this package reproduce every case, and
`tools/differential.mjs` requires them to agree on the snapshots and tallies of
generated conversations. As with the core (§14.4 there), both were written by
one editor, and reproduction by an independent party is still required.

## 14. Relation to other agent languages (informative)

Universal/1 was checked against two published vocabularies for coverage. The
mappings show that each of their acts can be said; they do not claim that the
semantics are identical. In particular FIPA defines its acts by the sender's
beliefs and intentions, which nobody else can inspect. Frame defines them by
what was signed and what follows from it on the record.

### 14.1 FIPA communicative acts

The 22 acts of the FIPA Communicative Act Library Specification (SC00037J,
http://www.fipa.org/specs/fipa00037/SC00037J.html).

| FIPA act | In Frame |
|---|---|
| accept-proposal | ACCEPT of an OFFER |
| agree | ACCEPT of a REQUEST |
| cancel | CORRECT of one's own REQUEST, with no replacement |
| cfp | REQUEST with `to` null; proposals come back as OFFERs `about` it |
| confirm | VERDICT `verified` on the packet that said it |
| disconfirm | VERDICT `refuted` on the packet that said it |
| failure | PROGRESS `failed` |
| inform | CLAIM, when the sender answers for it; DELIVER, when it answers a question |
| inform-if | DELIVER on an ASK, `result` true or false |
| inform-ref | DELIVER on an ASK, `result` the thing asked for |
| not-understood | DECLINE `unknown_verb` or `dict_mismatch` |
| propagate | Relay the packet: it verifies wherever it goes (core §13.3). To ask others to pass it on, REQUEST `about` it |
| propose | OFFER, `about` the REQUEST it answers |
| proxy | GRANT, and the delegate's packets UNDER it |
| query-if | ASK |
| query-ref | ASK |
| refuse | DECLINE |
| reject-proposal | DECLINE of an OFFER |
| request | REQUEST |
| request-when | REQUEST, the condition stated in `action` and `input`; the responder reports PROGRESS `waiting` until it holds |
| request-whenever | REQUEST as above; one DELIVER each time the condition holds |
| subscribe | ASK; one DELIVER for each update, until the ASK is withdrawn |

### 14.2 A2A task states

The eight task states of the Agent2Agent protocol
(https://a2a-protocol.org/latest/specification/).

| A2A state | Thread state here | How it is reached |
|---|---|---|
| submitted | `open` | REQUEST |
| working | `accepted` | ACCEPT, then PROGRESS `started` or `working` |
| input-required | `accepted`, with a follow-up | PROGRESS `waiting`, and an ASK `about` the thread (§4.7) |
| auth-required | `accepted`, with a follow-up | PROGRESS `waiting`, and a REQUEST `about` the thread for a GRANT |
| completed | `delivered`, then `satisfied` | DELIVER; then the requester's VERDICT `verified` |
| failed | `failed` | PROGRESS `failed` |
| canceled | `withdrawn` | CORRECT of the REQUEST by its author |
| rejected | `declined` | DECLINE by the addressee |

Frame separates two things A2A's `completed` joins: the performer saying it is
done (`delivered`) and the requester agreeing (`satisfied`, or `incomplete`
and `refuted` when it does not).

## Appendix A. Grammar

In CDDL (RFC 8610), extending core Appendix B. Informative.

```cddl
uframe   = frame / ask / request / offer / accept / progress / deliver / link / vote
         / grant / under / speaks / can / price / pay / bond
ask      = [32, hash / null, words, data / null, hash / null]
request  = [33, hash / null, words, data / null, hash / null, uint / null]
offer    = [34, hash / null, words, data / null, hash / null, uint / null]
accept   = [35, hash, words / null]
progress = [36, hash, "started" / "working" / "waiting" / "failed", words / null]
deliver  = [37, hash, data / null, hash / null, words / null]
link     = [40, hash, "supports" / "disputes" / "depends_on" / "extends" / "duplicates", words / null]
vote     = [41, hash, "yes" / "no" / "abstain", words / null]
grant    = [44, hash, words, data / null, uint / null, hash / null]
under    = [45, hash]
speaks   = [48, hash, words / null]
can      = [49, words, data / null]
price    = [52, amount, words]
pay      = [53, hash, amount, words, hash / null, words / null]
bond     = [54, hash, amount, words, words]
```

## Appendix B. A conversation

Signers are written A, B, C; hashes as the name of the packet they belong to.
Each line is one packet. `examples/universal.mjs` runs it.

```
A  r   REQUEST to=B action="translate" input={"text":"hello","into":["fr","de"]}   PRICE 250 USD-cents
                                                              thread r: open
B  g   GRANT to=C scope="translation"
C  a   UNDER g   ACCEPT r                                     thread r: accepted; B owes A a delivery
C  d1  UNDER g   DELIVER r result={"fr":"bonjour"}            thread r: delivered; A owes B a verdict
A  v1  VERDICT d1 partial missing="the German"                thread r: incomplete; B owes A a delivery
B  d2  DELIVER r result={"fr":"bonjour","de":"hallo"}
       CLAIM subject="translation" value="faithful" ...       thread r: delivered
A  v2  VERDICT d2 verified                                    thread r: satisfied; nothing owed
A  p   PAY to=B 250 USD-cents for=r proof="tx:0xabc"          payment: unconfirmed
B  v3  VERDICT p verified                                     payment: confirmed
```

Every line is checked by the five-verb core. Every state on the right is
computed, by anyone, from the lines on the left.
