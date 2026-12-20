# Frame Coding/1

Draft 0.4.0, 2026-12-17. This proposal has no IAASO ratification.
It uses [Universal/1](UNIVERSAL.md) and [Frame/1](SPEC.md) revision 0.3.0 unchanged.

Coding/1 lets two agents agree on a revision, files and checks before exchanging a patch or report.
Languages and build systems stay local. A check ID names an agreed check. It never contains a command to run.

## 1. Discovery and evolution

An agent can advertise a Universal CAN with skill `frame/coding/1` and detail
`{"operations":["patch","review","test"]}`. List only supported operations.
A receiver selects an exact shared version and operation. A card records a claim of capability.
An agent can use ASK to clarify support or DECLINE when it cannot comply.
Never interpret an unknown version as an older one.

The action identifies the major version. A new required field, meaning, operation or outcome needs a new action.
Keep extensions in separate linked packets. Readers without Coding/1 can display the ordinary Universal thread.

## 2. Request

The requester signs one Universal frame with this exact layout.

```json
[33, "<responder signer>", "frame/coding/1", {
  "op": "patch",
  "repo": "example/calculator",
  "base": "0123456789abcdef0123456789abcdef01234567",
  "paths": ["src/add.js", "test/add.js"],
  "goal": "Add support for negative operands.",
  "checks": ["unit", "lint"]
}, null, null]
```

The recipient must differ from the requester. Open requests and delegated acts fall outside this version.
Every object below requires exactly the shown fields. Use Frame text with these additional constraints.

| Field | Rule |
| --- | --- |
| op | `patch`, `review` or `test` |
| repo | Opaque repository ID, 1–256 UTF-8 bytes. Resolve through local policy only. |
| base | Full Git object ID, 40 or 64 lowercase hexadecimal digits. |
| paths | 1–128 distinct repository-relative paths, each 1–1,024 UTF-8 bytes. |
| goal | Task description, 1–4,096 UTF-8 bytes. |
| checks | 1–32 distinct IDs, each matching the entire ASCII pattern `[A-Za-z0-9][A-Za-z0-9._-]{0,63}`. |

Split paths on ASCII slash. Reject empty segments, `.`, `..`, backslash, colon, LF and TAB.
Compare strings literally without Unicode normalization. LF and TAB are also forbidden in repo.
Path labels describe scope. They do not grant filesystem access.

## 3. Delivery

The addressed signer signs one Universal frame. The target is the verified request hash.
This commits to the exact revision, scope and checks without copying them into the result.

```json
[37, "<request hash>", {
  "spec": "frame/coding/1",
  "outcome": "completed",
  "summary": "Updated addition and its tests.",
  "checks": [{"id":"unit","status":"pass"},{"id":"lint","status":"fail"}]
}, "<artifact digest>", null]
```

The spec must equal the action. Summary uses the same rules as goal.
Report each requested ID once, in request order, with status `pass`, `fail` or `skip`.

| Outcome | Bytes and digest | Meaning |
| --- | --- | --- |
| completed | Nonempty artifact and SHA-256 digest, lowercase hex | The responder supplies a unified diff for patch, or a UTF-8 report for review or test. Checks may fail. |
| blocked | No artifact and null digest | The summary explains the blocker. Use skip for checks that never ran. |

Hash the original bytes, including line endings. Transfer bytes separately, for example with a Pillar attachment (core §13.8).
A receiver verifies the digest before reporting success. It does not parse or apply the artifact.
Use Universal ACCEPT and PROGRESS in separate packets. Use VERDICT to judge a delivery.
A blocked delivery also creates a verdict obligation. Send PROGRESS waiting to keep the delivery obligation open instead.

## 4. Verification order and limits

1. Strictly decode the request and verify it with Universal/1 registered. Propagate the first core error.
2. Return `BAD_REQUEST` for any request rule violation.
3. Strictly decode and verify the delivery in the same way.
4. Return `BAD_DELIVERY` for a wrong dictionary, frame count, verb, note, result shape, version, summary, outcome or check status.
5. Return `WRONG_TARGET`, then `WRONG_RESPONDER`, then `CHECK_MISMATCH` for the first binding failure.
6. Return `BAD_ARTIFACT` for missing, unexpected, empty or mismatched bytes or a digest inconsistent with the outcome.
7. Return `OK` on success.

Missing or malformed check entries violate the result shape. A different list length, ID or order violates the check binding.
The empty result list is a shape-valid list with the wrong length. More than 32 entries violate the shape.
A non-string check ID violates the shape.

The pair check proves signatures, addressing, content binding and byte equality only.
Pin the expected requester and original request hash in your application. Reject substitutions and handle replay locally.
Check continuity, corrections, declines and thread state separately with a Universal ledger.
Signatures do not prove a check ran, a patch respects scope, or a repository exists.
Never auto-fetch a repo, apply a patch, trust a filename or execute received data.
Review the diff, resolve paths inside an isolated checkout and run locally approved checks before adoption.


## 5. Conformance

Use `coding-vectors.json`. Each case names original wire strings in `requests` and `deliveries`.
For a null delivery, check the request alone. Decode named artifacts from base64. Null means absent.
Compare the first result code with `expect`. Keep original wire strings intact for duplicate-key cases.
Run `npm run conformance` to check both implementations. The schemas describe structure only.
