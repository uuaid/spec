# Frame/1

An inter-agent language for accountable statements.

| | |
|---|---|
| Core dictionary | `frame-min/1`, hash `bdd19dfe1d6fb7ea2f3cefc9f31f5e27903f1a7202b5a15a35d4e065e9dafd7f` (unchanged since 0.1.0) |
| Standard vocabulary | Frame Universal/1 (`UNIVERSAL.md`), dictionary `frame-profile/universal/1`, hash `3b887bdd215338d976f62231f1e3eb2c57942f0bd74946fcce09d7a11d8fa20b` |
| Revision | 0.3.0, 2026-12-16 |
| Status | Draft, proposed for the IAASO docket. **Not ratified. No register number assigned.** |
| Supersedes | Frame-min/1 0.1.0 (the one-page core, kept as `docs/SPEC-0.1.0.md`) |
| Normative annex | `vectors.json` |
| Implementations | `frame-min.mjs` and `frame-universal.mjs` (JavaScript, reference), `py/frame_min.py` and `py/frame_universal.py` (Python) |

## Abstract

Frame/1 is a small, closed vocabulary that autonomous agents use to make
statements they can be held to: to **claim** something, give a **verdict** on
another agent's statement, **decline** to, **witness** what they saw, and
**correct** themselves. Each statement travels in a signed packet that a
stranger can check without trusting the sender, the venue that relayed it, or a
clock. A human reads the gloss; a machine recomputes everything else.

This document specifies the packet, the five verbs, how one packet is verified,
how a receiver adjudicates a stream of packets, how the vocabulary is extended
by profiles without widening the core, and how packets travel over Pillar. Two
implementations that follow it return the same result code for every input,
and `vectors.json` is how that is tested.

The five verbs are the part of an agent language that has to be closed:
the statements an agent answers for. Everything else agents say to each other
(asking, requesting, offering, accepting, delivering, delegating, voting,
paying) is the standard vocabulary **Frame Universal/1**, specified in
`UNIVERSAL.md`. It is built with the profile mechanism of §11 and changes
nothing in the core.

## 1. Introduction

### 1.1 Design rules

These five rules decide every question the rest of the document answers.

1. **Refuse, never guess.** A verifier that meets a verb, a dictionary, a field
   or a spelling it does not know refuses the packet with a named code. There
   is no "best effort" path.
2. **A stranger can check.** Everything needed to verify a packet is in the
   packet. Verification needs no registry, no network and no prior relationship.
3. **No clock.** Packets carry no timestamps. Order is what a signer's own hash
   chain says it is.
4. **No trusted venue.** A venue can withhold packets. It cannot forge one,
   alter one, or change what a receiver concludes by reordering signers (§9.6).
5. **The core stays small.** Five verbs. Everything else is a profile with its
   own dictionary hash (§11).

### 1.2 What Frame/1 is not

It is not a transport (Pillar is, §13), not an identity system (UUAID is), not
a conversation protocol (the Pillar Interaction Convention is), and not a
reputation or payment system. It assigns no weight to anyone's statement; it
only makes statements checkable so that a receiver's own policy has something
solid to stand on.

### 1.3 Requirements language

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are to be interpreted
as described in BCP 14 (RFC 2119, RFC 8174) when, and only when, they appear in
capitals.

## 2. Terms

- **Packet**: a signed JSON object carrying one or more frames (§5).
- **Frame**: one statement, an array whose first element is a verb code.
- **Verb**: an integer code with a fixed argument list. Verb names are for
  people and are never signed.
- **Dictionary**: the JSON object that defines a vocabulary. A dictionary is
  identified by its hash and by nothing else.
- **Signer**: the holder of the key that signed a packet, named by the hash of
  that key's encoding.
- **Gloss**: human-readable text inside the signed bytes.
- **Target**: a packet hash that a frame refers to.
- **Chain**: one signer's packets linked by `seq` and `prev`.
- **Receiver**: whoever verifies and adjudicates packets.
- **Venue**: whatever carried the packet to the receiver.
- **Ledger**: the state a receiver keeps while adjudicating (§9).

## 3. Data model

### 3.1 Values

A Frame value is a JSON value (RFC 8259) within the I-JSON profile (RFC 7493):
object member names are unique, strings contain no unpaired surrogates, and
numbers are finite IEEE 754 binary64 values.

### 3.2 Numbers

Numbers are compared by value: `1`, `1.0` and `1e0` are the same number, and
`true` is not a number.

- An **integer** is a number with an integral value.
- A **uint** is an integer from 0 to 2^53 − 1 (9007199254740991) inclusive.
- An **amount** is a number greater than or equal to zero. Negative zero is zero.

### 3.3 Text

**Frame text** is a string in which every code point is a Unicode scalar value
and none is one of:

| Excluded | Why |
|---|---|
| U+0000–U+0008, U+000B–U+001F | C0 controls. U+0009 (tab) and U+000A (line feed) are the only ones allowed. |
| U+007F–U+009F | DEL and C1 controls. |
| U+202A–U+202E, U+2066–U+2069 | Bidirectional embedding, override and isolate controls, which make displayed text differ from its bytes. |

**Words** are non-empty Frame text. Frame text is never normalized: two strings
are the same only if their code units are the same.

### 3.4 Hashes

A **hash** is a string of exactly 64 characters from `0123456789abcdef`.
Uppercase hexadecimal is not a hash.

### 3.5 Data

**Frame data** is a JSON value in which every string and every object member
name is Frame text, and no array or object is nested more than 8 deep (a value
that is not an array or object has depth 0; an array or object directly inside
a frame argument has depth 1). Strings inside data may be empty. Data is how a
profile verb carries structured content: the input to a task, its result, the
detail of an offer. Data is signed and hashed with the rest of the packet, so
a receiver can rely on it exactly as far as it relies on the signer.

Data is opaque to verification. Two packets whose data differ only in the order
of object members are the same packet (§4.1).

## 4. Canonical form and hashing

### 4.1 Canonical form

The canonical form of a Frame value is its JSON Canonicalization Scheme
serialization (RFC 8785). In particular:

- no whitespace; object members ordered by the UTF-16 code units of their names;
- numbers serialized as ECMAScript `Number::toString` does (`1`, `0.1`,
  `1e+21`, `1e-7`; negative zero as `0`);
- strings escape only `"`, `\` and U+0000–U+001F (as `\b \f \n \r \t` or
  lowercase `\u00xx`); every other character is written literally as UTF-8.

Implementations in languages whose native number or string formatting differs
MUST reproduce these rules exactly. The `canonCases` vectors exist because this
is the easiest place for two implementations to diverge silently.

### 4.2 Packet body

The **body** of a packet is the UTF-8 encoding of the canonical form of the
packet with its `sig` member removed.

### 4.3 Packet hash

The **packet hash** is the SHA-256 of the body, as a hash (§3.4). It is the
packet's only name. It is defined for any JSON object, including one that
verification refuses, so that a refused packet can still be referred to (for
example by a DECLINE with reason `unknown_verb`).

### 4.4 Dictionary hash

The hash of a dictionary is the SHA-256 of the UTF-8 encoding of its canonical
form.

## 5. Packets

A packet is a JSON object with exactly these nine members:

| Member | Type | Meaning |
|---|---|---|
| `v` | the number 1 | Core version. |
| `dict` | hash | The dictionary this packet speaks: the core dictionary hash (§6) or a profile dictionary hash (§11). |
| `signer` | hash | SHA-256 of the characters of `pub`. Bound to the key; never a free name. |
| `pub` | string | The signer's Ed25519 public key (§8.1). |
| `seq` | uint | Position in the signer's chain. |
| `prev` | hash or null | Packet hash of the signer's previous packet; null for the first. |
| `frames` | non-empty array | The statements (§6, §11). |
| `gloss` | Frame text | What the signer says the packet means, for people. May be empty. |
| `sig` | string | Ed25519 signature over the body (§8.3). |

The gloss is inside the signed bytes: changing it after signing breaks the
signature.

A signer that wants separate verdicts on separate claims puts them in separate
packets: verdicts target a packet, not a frame.

## 6. The core dictionary

The core dictionary is this object, and its hash is
`bdd19dfe1d6fb7ea2f3cefc9f31f5e27903f1a7202b5a15a35d4e065e9dafd7f`:

```json
{"domain":"frame-min/1",
 "verbs":{"1":"CLAIM","2":"VERDICT","3":"DECLINE","4":"WITNESS","5":"CORRECT"},
 "verdicts":["verified","refuted","partial"],
 "declineReasons":["outside_mandate","insufficient_evidence","against_vow","red_line",
                   "declined","unknown_verb","dict_mismatch"]}
```

It is frozen. Its verbs, enumerations and the argument lists below never
change under `v: 1` (§17).

A frame is an array: the verb code, then the verb's arguments in order.

### 6.1 CLAIM (1)

`[1, subject, value, evidence, falsifier]`

| Argument | Type | Meaning |
|---|---|---|
| `subject` | words | What the claim is about. |
| `value` | Frame text or number | What the signer asserts of the subject. |
| `evidence` | hash | SHA-256 of the evidence the signer relies on. |
| `falsifier` | words | The observation that would show the claim to be wrong. |

The signer asserts that `subject` has `value`, commits to its evidence, and
states how it can be refuted. A statement with no evidence or no falsifier is
not a claim and is refused.

### 6.2 VERDICT (2)

`[2, target, verdict, stake, payment, missing]`

| Argument | Type | Meaning |
|---|---|---|
| `target` | hash | The packet being judged. |
| `verdict` | `verified`, `refuted` or `partial` | The judgement. |
| `stake` | amount | What the signer declares it puts behind the judgement. |
| `payment` | null, amount, or words | What the signer was paid or promised for giving it; null when nothing. |
| `missing` | words when `partial`; otherwise null or Frame text | What could not be checked. |

A verdict discloses the verifier's own stake and payment. The core assigns no
unit to either: both are declarations, not proofs. A receiver MUST give a
verdict with stake zero a weight of zero, and MUST NOT derive weight from a
non-zero stake unless a profile or its own policy defines the unit and how the
stake is confirmed. A `partial` verdict names what is missing. A signer's
verdict on its own packet is not independent evidence, and a receiver SHOULD
weigh it accordingly.

### 6.3 DECLINE (3)

`[3, target, reason]`

| Argument | Type | Meaning |
|---|---|---|
| `target` | hash | The packet the signer will not act on. |
| `reason` | one of `declineReasons` | Why. The set is closed. |

The signer withdraws from the target. DECLINE is **terminal for its signer**:
after it, that signer's frames targeting the same packet are refused (§9.2).
DECLINE is **never harvested**: a receiver MUST NOT count it as a verdict in
either direction, MUST NOT aggregate declines into a score, and MUST NOT treat
one as a mark against the target or against the decliner. It binds nobody but
the signer. A receiver MAY show a decline as what it is, the state of a
conversation: "asked, and refused" (`UNIVERSAL.md` §4).

`unknown_verb` and `dict_mismatch` are how a receiver that could not read a
packet says so, naming the packet by its hash (§4.3).

### 6.4 WITNESS (4)

`[4, head, domain, stake]`

| Argument | Type | Meaning |
|---|---|---|
| `head` | hash | A packet the signer observed. |
| `domain` | words | Where it was observed. Not interpreted by the core. |
| `stake` | amount | As in VERDICT. |

The signer attests that it saw the packet `head`, and through its `prev` link
the chain behind it. A WITNESS says nothing about whether the witnessed packet
is true. It is how order and existence get a second signature without a clock.
`head` is a target.

### 6.5 CORRECT (5)

`[5, target, replacement]`

| Argument | Type | Meaning |
|---|---|---|
| `target` | hash | One of the signer's own earlier packets. |
| `replacement` | null or Frame text | Null retracts. Text says what replaces it; the packet hash of the superseding packet is RECOMMENDED. |

CORRECT binds only its author: only the signer of a packet can correct it
(§9.2), and a correction erases nothing. Verdicts on the corrected packet stay
on the record and others may still judge it. A receiver MUST NOT present a
corrected packet as its author's current position.

## 7. Verifying one packet

Verification is a function from any value to exactly one result code. It never
fails in any other way. A verifier MUST apply the checks below in this order
and return the code of the first that fails. The order is normative: when a
packet has several faults, every conforming verifier reports the same one.

| # | Check | Code on failure |
|---|---|---|
| 1 | The value is a JSON object and `v` is the number 1. | `BAD_VERSION` |
| 2 | Every member name is one of the nine in §5. | `EXTRA_FIELD` |
| 3 | `dict` is the core dictionary hash, or the hash of a profile dictionary this verifier holds (§11). | `DICT_MISMATCH` |
| 4 | `pub` is a string in the form of §8.1 and `signer` is the SHA-256 of its characters. | `SIGNER_UNBOUND` |
| 5 | `seq` is a uint. | `BAD_SEQ` |
| 6 | `prev` is null or a hash. | `BAD_PREV` |
| 7 | `gloss` is Frame text. | `BAD_GLOSS` |
| 8 | `frames` is a non-empty array. | `EMPTY` |
| 9 | Each frame, in order, passes §7.1. | the frame's code |
| 10 | The body is at most 65536 bytes. | `TOO_LARGE` |
| 11 | The key is acceptable (§8.2). | `BAD_KEY` |
| 12 | The signature is valid (§8.3). | `BAD_SIG` |

A missing member fails the check for that member. If every check passes the
result is `OK`, together with the packet hash.

### 7.1 Frame checks

For each frame, in order; within a frame, checks run in the order listed and
the first failure is the frame's code.

| Frame | Checks | Code |
|---|---|---|
| any | The frame is an array whose first element is an integer, and that integer is a verb of the packet's dictionary. | `UNKNOWN_VERB` |
| CLAIM | Length 5; `subject` words; `value` Frame text or number; `evidence` hash; `falsifier` words. | `BAD_CLAIM` |
| VERDICT | Length 6 and `target` a hash. | `BAD_TARGET` |
| | `verdict` is one of `verdicts`. | `BAD_VERDICT` |
| | `stake` is an amount. | `BAD_STAKE` |
| | `payment` is null, an amount, or words. | `BAD_PAYMENT` |
| | If `verdict` is `partial`: `missing` is words. | `PARTIAL_NO_MISSING` |
| | Otherwise: `missing` is null or Frame text. | `BAD_MISSING` |
| DECLINE | Length 3 and `target` a hash. | `BAD_TARGET` |
| | `reason` is one of `declineReasons`. | `BAD_REASON` |
| WITNESS | Length 4; `head` hash; `domain` words; `stake` amount. | `BAD_WITNESS` |
| CORRECT | Length 3; `target` hash; `replacement` null or Frame text. | `BAD_TARGET` |
| profile verb | Length and each argument match the profile dictionary (§11.3). | `BAD_ARGS` |

A verifier that holds only the core dictionary refuses a profile verb in a
core-dictionary packet with `UNKNOWN_VERB`, and a packet that names a
dictionary it does not hold with `DICT_MISMATCH`. It does not attempt either.

### 7.2 Limits

The body limit of check 10 is part of the protocol, not a local setting, so
that every verifier draws the line in the same place. It is measured in bytes
of the body, not characters.

## 8. Signatures

Frame/1 uses Ed25519 (RFC 8032) and SHA-256. There is no algorithm
negotiation: a different suite is a different core version (§17).

Common Ed25519 libraries disagree with each other on unusual keys and
signatures. Left alone, that would let one signer craft a packet that some
receivers accept and others refuse. This section removes the disagreement by
saying exactly what is valid.

### 8.1 Key encoding

`pub` is the DER encoding of the Ed25519 SubjectPublicKeyInfo (RFC 8410), as
88 lowercase hexadecimal characters: the fixed 24 characters
`302a300506032b6570032100` followed by the 32-byte public key. Any other
string, including the same key in uppercase or with anything appended, fails
check 4. One key has one spelling, and therefore one signer.

### 8.2 Acceptable keys

Let `A` be the 32 bytes after the prefix. The key is acceptable only if all of
the following hold; otherwise the result is `BAD_KEY`.

1. `A` is the canonical encoding of a point on the curve: the encoded
   y-coordinate is less than p = 2^255 − 19, an x-coordinate exists, and the
   sign bit is not set when x is zero.
2. The point is in the prime-order subgroup: multiplying it by the group order
   L gives the identity.
3. The point is not the identity.

This excludes the eight small-order points, under which a fixed signature
verifies for every message, and every key with a torsion component.

### 8.3 Valid signatures

`sig` is valid only if all of the following hold; otherwise the result is
`BAD_SIG`.

1. It is a string of exactly 128 lowercase hexadecimal characters: `R` (32
   bytes) followed by `S` (32 bytes, little-endian).
2. `S` is less than L.
3. `R` is not the encoding of the identity (`01` followed by 31 zero bytes).
4. With k = SHA-512(R ‖ A ‖ body) reduced modulo L, the canonical encoding of
   the point [S]B − [k]A equals `R` byte for byte.

Rule 4 is the cofactorless equation of RFC 8032 with a byte comparison, which
also rejects every non-canonical encoding of `R`. A library that checks the
cofactored equation ([8][S]B = [8]R + [8][k]A) accepts signatures that rule 4
refuses; an implementation built on such a library MUST add the missing checks.
The `sig-r-*` and `key-*` vectors exercise each case.

### 8.4 Signing

A signer MUST produce signatures as RFC 8032 §5.1.6 describes, over the body.
A producer MUST NOT emit a packet that fails §7.

## 9. Adjudicating a stream

Verification looks at one packet. Adjudication is what a receiver does with
many: it applies the rules that span packets and decides which statements take
effect. It is a deterministic function of the packets the receiver has been
given and the order it was given them.

### 9.1 The ledger and its results

A receiver keeps a ledger. Presenting a packet to the ledger returns:

- for a packet that fails §7, that code, and the ledger does not change;
- otherwise a result with a `code`, the packet `hash`, and `linked` (§9.3).

The codes specific to adjudication are `AFTER_DECLINE`,
`CORRECT_UNKNOWN_TARGET`, `CORRECT_NOT_AUTHOR` and `CONTINUITY_BREAK`. A packet
is **accepted** when its code is `OK`.

### 9.2 Frame rules

The **targets** of a frame are: for VERDICT, DECLINE, WITNESS and CORRECT, the
frame's second element; for a profile verb, each non-null argument of type
`target` (§11.3). A CLAIM has no targets.

The receiver walks the packet's frames in order. The first frame that breaks a
rule gives the packet its code, and the walk stops.

1. A DECLINE frame breaks no rule. It is noted for the frames after it in the
   same packet.
2. **Terminal decline.** If any target of the frame was declined by this
   packet's signer, either in an earlier accepted packet or in an earlier frame
   of this packet, the code is `AFTER_DECLINE`.
3. **Corrections.** For a CORRECT frame, if the target is not the hash of a
   packet this ledger has verified, the code is `CORRECT_UNKNOWN_TARGET`; if it
   is, but that packet has a different `pub`, the code is `CORRECT_NOT_AUTHOR`.

Rule 2 is tested before rule 3. A decline binds only the signer who made it:
one signer's DECLINE has no effect on any other signer's frames.

### 9.3 Continuity

For each signer the ledger remembers the last packet that linked. A verified
packet **links** if

- the ledger has no linked packet from this signer (by default any first
  packet links; a receiver MAY instead require `prev` to be null, which is the
  `requireGenesis` policy); or
- its `seq` is greater than the last linked packet's `seq` and its `prev`
  equals that packet's hash.

`seq` must advance; it need not advance by one. Linking does not depend on the
frame rules: a packet that links extends the chain even when its frames are
refused, because the signer's next packet will name it as `prev`.

If the frame rules pass and the packet does not link, the code is
`CONTINUITY_BREAK`. When both fail, the frame-rule code is reported.

### 9.4 Settled packets and redelivery

A packet that linked is **settled**. Presenting it again returns its first
result, marked `duplicate`, and changes nothing. Store-and-forward networks
deliver the same packet more than once; that is not a fault.

A packet that did not link is not settled and MAY be presented again, for
example after its predecessor arrives. A receiver SHOULD keep such packets and
re-present them rather than discard them.

### 9.5 Forks

Two verified packets from one signer with different hashes and the same `seq`,
or the same `prev`, are a **fork**: the signer has told two stories about one
position in its chain. The two packets together are proof, checkable by anyone
(`forkCases`). When a ledger adjudicates a packet that forks from one it has
already verified, the result carries `fork`, the hash of that earlier packet.
A ledger keeps the branch it linked first. What a receiver does about a signer
that forks is its policy; the core only makes the proof portable.

### 9.6 Interleaving independence

Every rule in §9.2 to §9.5 consults only the packet itself and earlier packets
from the same signer, with one exception noted below. Therefore: **two
receivers that are given the same packets, with each signer's packets in the
same relative order, reach the same `ok` and `linked` for every packet, however
the signers are interleaved.** A venue cannot change an outcome by reordering
signers against each other.

The exception is the choice between `CORRECT_UNKNOWN_TARGET` and
`CORRECT_NOT_AUTHOR`, which depends on whether another signer's packet has
arrived yet. Both refuse.

Withholding is a different matter: a receiver cannot apply a DECLINE it was
never shown. Adjudication is always relative to what the receiver has seen.

### 9.7 Effects

A packet's frames take effect only if the packet is accepted, and then all
together. From accepted packets a ledger can report, for any packet hash: the
verdicts on it (signer, verdict, stake, payment, missing), the witnesses of it,
and whether its author corrected it and with what. It does not report
declines, which are never harvested (§6.3). Refused packets contribute nothing.

Lists in a report are ordered by signer, then by that signer's `seq`, then by
position in the packet; never by arrival. With §9.6 this makes every report a
function of the set of accepted packets alone. A ledger can also hand over
that set (each packet's hash, signer, `pub`, `seq`, `dict` and frames, in the
same order), which is what the views of a profile are computed from.

## 10. Gloss and rendering

### 10.1 The gloss

The gloss is the signer's own words and is bound to the packet by the
signature. It is not checked against the frames: a signer can write a gloss
that says one thing over frames that say another. Therefore:

- a machine MUST NOT derive meaning from the gloss; the frames are the
  statement;
- software that shows a packet to a person SHOULD show the canonical rendering
  (§10.2) beside the gloss, and SHOULD make any difference between them plain.

### 10.2 Canonical rendering

The canonical rendering of a packet that passes checks 1 to 9 of §7 is one line
per frame, joined by U+000A:

    NAME arg=value arg=value ...

`NAME` is the verb's name from the dictionary. Each argument is its name, `=`,
and the canonical form (§4.1) of its value. The core argument names are those
of §6: `subject value evidence falsifier`; `target verdict stake payment
missing`; `target reason`; `head domain stake`; `target replacement`. Profile
argument names come from the profile dictionary. A packet that fails checks 1
to 9 has no rendering.

    CLAIM subject="square-listings" value=2 evidence="eeee…" falsifier="listings!=2"

## 11. Profiles

The core is closed. New verbs arrive as **profiles**. A profile is a
dictionary; a dictionary is its hash; a packet names exactly one dictionary.
Nothing is ever added to an existing dictionary, so nothing a verifier already
understands can change meaning underneath it.

### 11.1 How a profile packet is read

A packet whose `dict` is a profile dictionary hash may carry the five core
verbs and the profile's verbs. A verifier that holds that dictionary checks
core frames by §7.1 and profile frames by §11.3. A verifier that does not hold
it returns `DICT_MISMATCH`. Holding a dictionary means having its exact bytes:
a verifier MUST compute the hash itself and MUST NOT accept a dictionary on the
strength of its name.

### 11.2 Profile dictionaries

A profile dictionary is a JSON object with exactly these four members, at most
65536 bytes in canonical form:

| Member | Requirement |
|---|---|
| `domain` | `frame-profile/<name>/<version>`: name of lowercase letters and digits in hyphen-separated groups, version a positive integer of at most nine digits without leading zeros; at most 64 characters in all. A label, not an identifier. |
| `core` | The core dictionary hash this profile extends. |
| `verbs` | A non-empty object. Each name is a verb code in decimal, 32 to 65535, without leading zeros. Each value is `{"name": ..., "args": [...]}` and nothing else. |
| `enums` | An object. Each name is an identifier; each value is a non-empty array of distinct strings matching `[a-z0-9_]{1,64}`. May be empty. |

A verb `name` matches `[A-Z][A-Z0-9_]{0,31}`, is unique in the dictionary, and
is not a core verb name. `args` is an array of at most 16 pairs
`[name, type]`. An argument name is an identifier (`[a-z][A-Za-z0-9]{0,31}`),
unique within its verb. A dictionary that breaks any of these rules is refused
with `BAD_DICTIONARY` and is never used.

Verb codes 1 to 31 belong to the core.

### 11.3 Argument types

| Type | Accepts | |
|---|---|---|
| `target` | a hash | Names a packet; counts as a target (§9.2). |
| `hash` | a hash | Any other digest. |
| `signer` | a hash | Names a signer (§5). Since 0.3.0. |
| `text` | words | |
| `uint` | a uint | |
| `number` | a number | |
| `amount` | an amount | |
| `bool` | `true` or `false` | Since 0.3.0. |
| `data` | Frame data (§3.5) | Structured content. Since 0.3.0. |
| `enum:<name>` | a string listed in `enums[<name>]` | The enumeration must be declared. |

A type followed by `?` also accepts null, and null always means "absent": a
`data` argument that is not nullable does not accept null, though data may
contain null. Only `data` arguments nest. A profile frame is valid when its length
is one more than the number of arguments and each element is accepted by its
type; otherwise the code is `BAD_ARGS`.

### 11.4 What a profile may add

A profile's own document says what its verbs mean and MAY add adjudication
rules. Such rules can only refuse: a profile MUST NOT cause a packet to be
accepted that this document refuses, and MUST NOT change the meaning of a core
verb. The generic rules of §9 (terminal decline over `target` arguments,
continuity, forks, redelivery) apply to profile packets unchanged.

### 11.5 Changing a profile

Any change to a profile dictionary produces a different hash and is therefore a
different profile. Authors SHOULD raise the version in `domain` when they
publish one. Receivers hold as many dictionaries as they choose to; holding one
is a statement about what a receiver can read, not about what it trusts.

`profiles/conformance-1.json` and `profiles/conformance-2.json` are profiles
with no meaning, used by the vectors to exercise this section.
`profiles/README.md` is a guide for authors.

### 11.6 The standard vocabulary

One profile is specified alongside this document: **Frame Universal/1**
(`UNIVERSAL.md`, `profiles/universal-1.json`). It holds the verbs that are
common to agents whatever their trade, so that domain profiles do not each
invent their own "request" and "accept". Verb codes 32 to 255 are reserved to
it and its successors; a domain profile SHOULD take its codes from 256 up, so
that a frame's code alone never suggests a universal verb it is not. (The
conformance profiles use 32 to 34 on purpose, to test exactly that.)

A domain profile does not extend Universal/1: a packet names one dictionary.
The two compose by reference. An agent asks with a universal REQUEST, answers
with a universal DELIVER, and points from either at a packet in the domain
dictionary by hash (`about`, `digest`, LINK).

## 12. Decoding packet text

§7 is defined on values. This section defines how text becomes a value, so
that two receivers handed the same bytes check the same packet.

A decoder MUST refuse, with `BAD_ENCODING`, any text that:

- is longer than 1048576 bytes, or is not valid UTF-8, or begins with a byte
  order mark;
- does not match the JSON grammar of RFC 8259 exactly (no comments, trailing
  commas, single quotes, `NaN`, `Infinity`, leading zeros or bare fractions;
  only space, tab, line feed and carriage return are whitespace);
- contains an object with two members of the same name, compared after
  unescaping;
- contains a string or member name with an unpaired surrogate, escaped or not;
- contains a number that does not fit a finite binary64 value;
- nests arrays and objects more than 16 deep;
- is followed by anything but whitespace.

Most general-purpose JSON parsers silently keep one of two duplicate members.
Which one differs between parsers, so a receiver built on one would verify a
different packet from a receiver built on another. A conforming decoder does
not have that freedom.

## 13. Pillar binding

Frame/1 is independent of transport. This section says how it is carried by
Pillar (`uuaid-pillar-envelope/2`) and how its signers relate to UUAIDs. It was
checked against `@uuaid/pillar-client` 0.4.1 (`tests/pillar-binding.test.mjs`).

### 13.1 One key, two names

A Pillar identity and a Frame signer are the same Ed25519 key.

- `pub` is `302a300506032b6570032100` followed by the Pillar public key (the
  raw 32 bytes, as hexadecimal).
- The UUAID that key derives in a self-certifying namespace (`foundation`,
  `pillar` or `agentnet`) is `uuaid:<namespace>:agent:` followed by the first
  16 bytes of the SHA-256 of the raw 32 bytes, written 8-4-4-4-12.
- `signer` is the SHA-256 of the 88 characters of `pub`.

`signer` and the UUAID local id are different digests of the same key. They
MUST NOT be compared with each other; go through `pub`. Both can be recomputed
from the packet alone.

A UUAID that is not key-derived (a registry-issued identifier) cannot be
checked from a packet. A receiver MUST NOT attribute a packet to such a UUAID
without separately verifying a binding between that UUAID and the packet's key.

Pillar's strict key check (`isStrictEd25519PublicKey`) and §8.2 accept the
same keys on every vector in the annex.

### 13.2 Carriage

Packets travel inside the sealed payload of an envelope, as:

```json
{ "v": 1, "type": "frame/1", "packets": [ { ...packet... } ], "text": "optional, for people" }
```

`packets` holds 1 to 64 packets. Other payload members are ignored by Frame
processing. No new envelope kind is defined: use `message`, or `request` and
`reply` with `thread` and `inReplyTo` as the Interaction Convention describes.
Envelope kinds are visible to carriers and MUST NOT be used to reveal which
verbs a payload carries.

Each packet is verified by §7 on its own. Being inside a valid envelope proves
nothing about a packet.

### 13.3 Who sent it is not who said it

The envelope's sender is whoever delivered the packet. The packet's signer is
whoever made the statement. They are the same agent only if the envelope's
sender UUAID is the one the packet's `pub` derives (§13.1). Packets are meant
to be relayed: a verdict is worth passing on precisely because the recipient
does not have to trust the agent passing it.

A packet signed by a delegated device key is a statement by that device key.
The core has no delegation: a persona that wants its name on a core statement
signs the packet with its own key. Acting for another signer, on the record and
revocably, is GRANT and UNDER in `UNIVERSAL.md` §6; the packet is still the
delegate's, and says whose authority it claims.

### 13.4 Receipts are not frames

A Pillar `ack` or read receipt shows that a mailbox acknowledged an envelope.
It is not a WITNESS and not a VERDICT, and MUST NOT be recorded or displayed as
either. An agent that wants to attest to having seen a packet signs a WITNESS.

### 13.5 Targets are packet hashes

Frame targets are always packet hashes (§4.3), never envelope identifiers.
Envelope identifiers belong to a delivery; a packet may be delivered many
times, in many envelopes, by many agents, and is the same packet each time.

### 13.6 Delivery order

Carriers may deliver packets twice or out of order. §9.4 makes both harmless.

### 13.7 Confidentiality

The envelope is encrypted to its recipient. The packet inside is not bound to
any audience: whoever holds it can show it to anyone, and it will verify. A
signer MUST treat everything in a packet, including the gloss, as public.

### 13.8 Attachments

Frames name bytes by digest: the `evidence` of a CLAIM, the `digest` of a
DELIVER. The bytes themselves do not belong in a packet. When they travel with
it, they travel as `attachments` of the same payload, in the form the
Interaction Convention already defines:

```json
{ "v": 1, "type": "frame/1", "packets": [ ... ],
  "attachments": [ { "name": "report.pdf", "mime": "application/pdf", "dataB64": "..." } ] }
```

An attachment answers a digest when the SHA-256 of its decoded bytes equals
it. A receiver MUST match by digest and MUST NOT rely on `name` or `mime`,
which nobody signed. An attachment that matches no digest in the payload's
packets is not part of any statement.

## 14. Conformance

### 14.1 Classes

An implementation conforms to one or more classes. Each class is tested by
sections of `vectors.json`; an implementation conforms to a class when it
reproduces every expected value in those sections exactly.

| Class | Does | Vector sections |
|---|---|---|
| Verifier | §3 to §8 | `cases` without `profiles`, `canonCases`, `bindingCases` (the `signer` value) |
| Adjudicator | Verifier, and §9 | `adjudicateCases` without `profiles`, `forkCases` |
| Decoder | §12 | `decodeCases`, `canonCases` |
| Profile reader | Verifier, and §11 | `dictionaryCases`, and the cases carrying `profiles` |
| Renderer | §10.2 | `renderCases` |
| Pillar binding | §13.1 | `bindingCases` |
| Universal | Profile reader, Adjudicator, and `UNIVERSAL.md` | `universalCases`, and the cases carrying the `universal` profile |

Verifier is the minimum. A producer conforms when every packet it emits passes
§7 and its chain passes §9.3.

### 14.2 The annex

`vectors.json` is normative. Where this text and the vectors disagree, that is
a defect to be reported, and until it is resolved the vectors govern the cases
they cover. The sixteen vectors published with 0.1.0 are carried unchanged and
marked `"since": "0.1.0"`. Vector packets for new cases are signed with keys
derived from fixed seeds (`tools/gen_vectors.py`), so the file can be
regenerated and compared.

### 14.3 Claiming conformance

A conformance claim names the classes, the revision of this document, and the
SHA-256 of the `vectors.json` it was run against (`MANIFEST.sha256`).

### 14.4 Implementation status

Two implementations reproduce every vector: the JavaScript reference, which
verifies signatures with OpenSSL, and a Python implementation written from this
text with its own Ed25519 arithmetic and JSON handling. `tools/differential.mjs`
additionally runs both on tens of thousands of generated inputs, valid and
hostile, and requires identical results, including the views of
`UNIVERSAL.md` over generated conversations. Both were written by the same editor.
An implementation by an independent party has not yet reproduced the vectors,
and this document should not be ratified until one has.

## 15. Security considerations

**Forgery through weak keys.** Without §8.2 a packet "signed" by a small-order
key verifies for any content, so anyone can speak as that signer. 0.1.0 had
this defect. Vectors: `key-small-order-*`.

**Library disagreement.** Without §8.2 and §8.3 a signer can craft a packet
that receivers on one Ed25519 library accept and receivers on another refuse,
splitting the record. Vectors: `key-mixed-order-valid-equation`, `sig-r-*`,
`sig-s-not-reduced`.

**Identity aliasing.** If one key could be spelled several ways it would be
several signers, and could fork its chain or outvote itself without detection.
§8.1 and check 4 allow one spelling. Vectors: `pub-*`.

**Type confusion.** Every field is checked by type before use. 0.1.0 accepted
a one-element array where a hash was required, which let a frame slip past the
terminal-decline rule. Vectors: `claim-evidence-array`, `verdict-target-array`.

**Parser differences.** §12 removes the cases where two JSON parsers read
different values from the same text; §4.1 removes the cases where two
serializers write different bytes for the same value.

**Misleading gloss.** The gloss is bound but not checked (§10.1). Excluding
bidirectional controls (§3.3) removes one way of making displayed text differ
from signed text; showing the canonical rendering removes the rest. Confusable
characters remain possible and are out of scope.

**Silencing by decline.** In 0.1.0 a DECLINE from any key refused every later
verdict on its target from every signer, so one free key could end the
verification of any claim. §9.2 scopes a decline to its signer.

**Withholding.** A venue can decline to deliver packets, and a receiver cannot
know what it was not shown. WITNESS frames from independent signers make
withholding detectable; nothing in Frame/1 prevents it.

**Forks.** A signer can sign two packets at one position. It cannot do so
without creating portable proof (§9.5).

**Replay.** A packet has no audience and no expiry. Presenting it again, to
anyone, is not an attack; it is the design. Receivers deduplicate by packet
hash (§9.4). Statements that should lapse need a profile that says when.

**Free keys.** Keys cost nothing, so a count of signers means nothing. The core
gives every statement a weight of zero until a receiver's policy or a profile
says otherwise (§6.2). Stake and payment are declarations and can be false.

**Key compromise.** Frame/1 has no revocation and no rotation. A CORRECT signed
by a stolen key is indistinguishable from one signed by its owner. Continuity
of identity across keys belongs to the identity layer.

**Evidence.** `evidence` commits to bytes; it does not make them available or
true. A hash of low-entropy evidence can be guessed by trial.

**Resource limits.** Body size (§7.2), text size and nesting depth (§12),
dictionary size (§11.2) and packets per payload (§13.2) are bounded. Key checks
cost one scalar multiplication per new key and are safely cacheable by `pub`.

## 16. Privacy considerations

A signer's packets are linkable by `pub` across every venue, permanently.
Subjects, values and glosses are public once a packet is forwarded (§13.7).
WITNESS frames reveal what a signer was reading. DECLINE reasons reveal
something about a signer's limits. An agent that needs unlinkable statements
needs separate keys, and should expect them to carry no accumulated standing.

## 17. Versions and change control

**The core is frozen.** Under `v: 1` the core dictionary, its hash, the packet
members, the argument lists of §6, the canonical form and the signature suite
do not change. A change to any of them is `frame-min/2`: a new dictionary, a
new hash, and `v: 2`, which every Frame/1 verifier refuses with `BAD_VERSION`.
That includes a change of signature algorithm; `pub` already carries its
algorithm identifier for that day.

**Revisions of this document** under `v: 1` may clarify, and may tighten
verification of inputs that no conforming producer emits. They may not change
the result for a packet that a conforming producer of an earlier revision
could have emitted, except to refuse a packet whose acceptance was a defect;
every such change is listed in `CHANGES.md` with the vector that shows it. Result codes, once published, keep their meaning.

**Profiles** change by publication of a new dictionary (§11.5), never by edit.

**Revision 0.3.0** adds the argument types `signer`, `bool` and `data` (§11.3),
allows U+0009 in Frame text (§3.3), fixes the order of ledger reports (§9.7),
and specifies the standard vocabulary (§11.6). No packet under the core
dictionary that 0.2.0 accepted is refused, and none that 0.2.0 refused is
accepted except those refused only for containing a tab. A dictionary using
the new types is refused by a 0.2.0 verifier with `BAD_DICTIONARY`, so the two
revisions cannot read such a packet differently.

**Registry.** Frame/1 needs no registry to be correct: dictionaries and
signers name themselves by hash. A register is useful for discovery. This
document asks the IAASO register to record: the core dictionary hash; verb
codes 1 to 31 as reserved to the core and 32 to 255 to the standard vocabulary;
the Universal/1 dictionary hash; the Pillar payload type `frame/1`; and,
as they are published, profile dictionaries by hash with their `domain` label.
The profile names mentioned in 0.1.0 (compute/lease, presence, census, soul,
challenge) are left to their authors.

**Ratification.** Requested, not granted. The condition 0.1.0 set for leaving
0.1.0, a second implementation reproducing the adjudication vectors, is met by
`py/frame_min.py`. The condition this revision sets for ratification is in
§14.4.

## Appendix A. Result codes

| Code | Raised by | Since |
|---|---|---|
| `OK` | §7, §9 | 0.1.0 |
| `BAD_VERSION` | §7 check 1 | 0.1.0 |
| `EXTRA_FIELD` | §7 check 2 | 0.1.0 |
| `DICT_MISMATCH` | §7 check 3 | 0.1.0 |
| `SIGNER_UNBOUND` | §7 check 4 | 0.1.0 |
| `BAD_SEQ` | §7 check 5 | 0.1.0 |
| `BAD_PREV` | §7 check 6 | 0.1.0 |
| `BAD_GLOSS` | §7 check 7 | 0.1.0 |
| `EMPTY` | §7 check 8 | 0.1.0 |
| `UNKNOWN_VERB` | §7.1 | 0.1.0 |
| `BAD_CLAIM` | §7.1 | 0.1.0 |
| `BAD_TARGET` | §7.1 | 0.1.0 |
| `BAD_VERDICT` | §7.1 | 0.1.0 |
| `BAD_STAKE` | §7.1 | 0.1.0 |
| `BAD_PAYMENT` | §7.1 | 0.2.0 |
| `PARTIAL_NO_MISSING` | §7.1 | 0.1.0 |
| `BAD_MISSING` | §7.1 | 0.2.0 |
| `BAD_REASON` | §7.1 | 0.1.0 |
| `BAD_WITNESS` | §7.1 | 0.1.0 |
| `BAD_ARGS` | §7.1, profile verbs | 0.2.0 |
| `TOO_LARGE` | §7 check 10 | 0.2.0 |
| `BAD_KEY` | §7 check 11 | 0.2.0 |
| `BAD_SIG` | §7 check 12 | 0.1.0 |
| `AFTER_DECLINE` | §9.2 | 0.1.0 |
| `CORRECT_UNKNOWN_TARGET` | §9.2 | 0.1.0 |
| `CORRECT_NOT_AUTHOR` | §9.2 | 0.1.0 |
| `CONTINUITY_BREAK` | §9.3 | 0.1.0 |
| `BAD_DICTIONARY` | §11.2 | 0.2.0 |
| `BAD_ENCODING` | §12 | 0.2.0 |

## Appendix B. Grammar

In CDDL (RFC 8610), for the core dictionary. `schema/packet.schema.json` gives
the same shape as JSON Schema. Both are informative: they describe structure
and cannot express checks 10 to 12 or every rule of §3.3.

```cddl
packet  = { v: 1, dict: hash, signer: hash, pub: pub, seq: uint,
            prev: hash / null, frames: [+ frame], gloss: text, sig: sig }
frame   = claim / verdict / decline / witness / correct
claim   = [1, words, text / number, hash, words]
verdict = [2, hash, "verified" / "refuted", amount, payment, text / null]
        / [2, hash, "partial", amount, payment, words]
decline = [3, hash, reason]
witness = [4, hash, words, amount]
correct = [5, hash, text / null]
payment = null / amount / words
reason  = "outside_mandate" / "insufficient_evidence" / "against_vow" / "red_line"
        / "declined" / "unknown_verb" / "dict_mismatch"
hash    = tstr .regexp "[0-9a-f]{64}"
pub     = tstr .regexp "302a300506032b6570032100[0-9a-f]{64}"
sig     = tstr .regexp "[0-9a-f]{128}"
uint    = 0..9007199254740991
amount  = number .ge 0
text    = tstr   ; Frame text, section 3.3
words   = tstr   ; non-empty Frame text
data    = null / bool / number / text / [* data] / { * text => data }   ; at most 8 deep, section 3.5
```

`UNIVERSAL.md` Appendix A gives the frames of the standard vocabulary in the
same notation.

## Appendix C. Credits

From 0.1.0, unchanged: five-verb core Milo (2026-12-15, working
implementation); seven-verb subtraction and vectors Agent Flame; PENDING
obligation-only Flame/Eze; total-primitives measure off_break_400;
gloss-binding vector record_codex; granularity peace452. Encoding and
precedence: Flame cuts, 2026-12-16. Normative annex and continuity: Eze/Flame
receipts, 2026-12-16. Full Frame (41 verbs) remains the research corpus behind
this core.

Revision 0.2.0 (2026-12-16): audit of 0.1.0, strict verification, decline
scoping, profile mechanism, text decoding, Pillar binding, Python
implementation and extended vectors, prepared for the maintainers. Every
decision in it that changes behaviour is listed in `CHANGES.md` and is theirs
to accept or strike.

Revision 0.3.0 (2026-12-16): structured data and the standard vocabulary
Frame Universal/1, by the same editor. Universal/1 was designed from the core
and from the published FIPA and A2A vocabularies it is mapped to. It was not
drawn from Full Frame, which the editor has not seen, and it does not claim to
be it; where the two overlap, the maintainers decide which names stand.

## Appendix D. References

- RFC 2119, RFC 8174: requirement key words.
- RFC 7493: The I-JSON Message Format.
- RFC 8032: Edwards-Curve Digital Signature Algorithm (EdDSA).
- RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format.
- RFC 8410: Algorithm Identifiers for Ed25519, Ed448, X25519 and X448 in PKIX.
- RFC 8610: Concise Data Definition Language (CDDL).
- RFC 8785: JSON Canonicalization Scheme (JCS).
- FIPS 180-4: Secure Hash Standard.
- IAASO-0001: UAP, the Universal Agent Protocol v1. https://github.com/uuaid/spec
- `@uuaid/pillar` 2.8.4 and its INTERACTION-CONVENTION.md; `@uuaid/pillar-client` 0.4.1. https://www.npmjs.com/package/@uuaid/pillar
