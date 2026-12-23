# Credential Status Lists

A credential can stop being valid after it is issued. It may have been issued by mistake, or the holder may have lost it. A status list lets an issuer record this, and lets anyone who receives the credential check it.

{% hint style="info" %}
This page describes the release `v2.2.0`. Status lists are off by default. Turn them on with `STATUS_LIST_ENABLED=true` and set `CREDENTIAL_SERVICE_PUBLIC_URL` to the public HTTPS address of the credentials service.
{% endhint %}

## How it works

A status list is a long row of switches, one for each credential. The issuer publishes the row as a signed credential. When a credential is issued, it is given a position in the row and carries a note saying "my switch is number N in list L". Revoking a credential turns its switch on. A verifier downloads the row and looks at that one position. The issuer never learns which credential was checked.

Two list formats are published:

* **Bitstring Status List** (W3C) for JSON-LD and JWT credentials.
* **Token Status List** (IETF) for SD-JWT credentials. It is built from the same list.

`mdoc` credentials have no status mechanism.

## Revoke, suspend and reinstate

<details>

<summary>Revoke</summary>

Permanently invalidates a credential. It can't be undone. A credential that is already revoked stays unchanged.

</details>

<details>

<summary>Suspend</summary>

Temporarily invalidates a credential, for example during an investigation. Verification fails while it is suspended.

</details>

<details>

<summary>Reinstate</summary>

Makes a suspended credential valid again. A revoked credential can't be reinstated.

</details>

Suspension uses a second list, so reinstating can never undo a revocation. Each action needs a reason code and may carry a short note (up to 500 characters, with no personal data). Every change is kept in the credential's history.

<table><thead><tr><th width="352.49310302734375">Route</th><th>What it does</th></tr></thead><tbody><tr><td><code>POST /credentials/:id/revoke</code></td><td>Revoke. Body <code>{ "reasonCode": "...", "note": "..." }</code></td></tr><tr><td><code>POST /credentials/:id/suspend</code></td><td>Suspend. Same body</td></tr><tr><td><code>POST /credentials/:id/reinstate</code></td><td>Reinstate. Same body</td></tr><tr><td><code>GET /credentials/:id/status-history</code></td><td>All changes, oldest first</td></tr><tr><td><code>GET /credentials/status-reasons</code></td><td>The allowed reason codes</td></tr><tr><td><code>GET /credentials/status-list/:id</code></td><td>The published list. Public</td></tr><tr><td><code>GET /credentials/status-list/:id/token</code></td><td>The SD-JWT token list. Public</td></tr></tbody></table>

{% hint style="warning" %}
The older `DELETE /credentials/:id` still revokes, without a reason.
{% endhint %}

## Reason codes

Reason codes are stored in the `StatusReasons` table. To add a code, add a row. To retire one, set `active` to false. No redeployment is needed.

<table><thead><tr><th width="108.18402099609375">Action</th><th>Codes provided</th></tr></thead><tbody><tr><td>Revoke</td><td><code>ISSUED_IN_ERROR</code>, <code>FRAUD</code>, <code>CREDENTIAL_LOST_OR_STOLEN</code>, <code>HOLDER_REQUEST</code>, <code>NO_LONGER_ELIGIBLE</code>, <code>OTHER</code></td></tr><tr><td>Suspend</td><td><code>UNDER_INVESTIGATION</code>, <code>HOLDER_REQUEST</code>, <code>PENDING_DOCUMENTS</code>, <code>ADMINISTRATIVE_HOLD</code>, <code>OTHER</code></td></tr><tr><td>Reinstate</td><td><code>INVESTIGATION_CLEARED</code>, <code>ISSUE_RESOLVED</code>, <code>HOLDER_REQUEST</code>, <code>SUSPENDED_IN_ERROR</code>, <code>OTHER</code></td></tr></tbody></table>

## What happens on a revoke

The credential is marked revoked in the database straight away, so verifying it by id fails at once. The service then updates and signs the published list. If that step fails, a background worker retries until the list shows the change. Until then, a verifier that reads only the published list may still see the credential as valid.

A credential can be suspended only if it was issued with a suspension entry. Credentials issued without one, including every mdoc, can't be suspended. Revoke and reissue them instead.

## Issuing with a status entry

With status lists on, `POST /credentials/issue` reserves a position and signs the entry into the credential.

* JSON-LD credentials must be VC Data Model 2.0. A VC 1.1 request is refused, unless `STATUS_LIST_CREDENTIAL_VERSION=2.0` is set. The service then converts it.
* SD-JWT credentials carry `status.status_list` with the position and the token address.
* If no position can be reserved, issuing fails. A credential that can't be revoked is never issued.
* The list address is signed into the credential and can't be changed later, so use the address you plan to keep.

## Verifying

`POST /credentials/verify` and `GET /credentials/:id/verify` return an overall `verified` flag and a `statusCheck`:

```json
{
  "verified": true,
  "statusCheck": { "result": "OK", "accepted": true }
}
```

`result` is one of three values:

<table><thead><tr><th width="233.162353515625">Result</th><th>Meaning</th></tr></thead><tbody><tr><td><code>OK</code></td><td>Checked, and not revoked or suspended</td></tr><tr><td><code>FAILED</code></td><td>Checked, and revoked or suspended</td></tr><tr><td><code>NOT_CHECKED</code></td><td>Could not be determined. This is never reported as valid</td></tr></tbody></table>

By default, a credential that declares a status the service can't check is **rejected**. A credential that makes no status promise (no entry, or an mdoc) is accepted with a warning. Set `ALLOW_UNCHECKED_STATUS=true` to accept the first case as well.

Before the service trusts a list, it checks that the list was published by the credential's own issuer (or a DID in `STATUS_TRUSTED_ISSUERS`), is inside its validity dates, and has a valid signature. If any check fails, the result is `NOT_CHECKED`.

## Settings

Set these on the credentials service. In Docker Compose, put them in the root `.env`.

<table><thead><tr><th width="281.07476806640625">Variable</th><th width="123.59942626953125">Default</th><th>What it does</th></tr></thead><tbody><tr><td><code>STATUS_LIST_ENABLED</code></td><td><code>false</code></td><td>Add status entries when issuing, check them when verifying, and start the background worker</td></tr><tr><td><code>STATUS_SUSPENSION_ENABLED</code></td><td><code>true</code></td><td>Give new credentials a suspension entry</td></tr><tr><td><code>STATUS_LIST_CREDENTIAL_VERSION</code></td><td>unset</td><td><code>2.0</code> converts VC 1.1 JSON-LD requests to VC 2.0</td></tr><tr><td><code>CREDENTIAL_SERVICE_PUBLIC_URL</code></td><td>unset</td><td>Public HTTPS address used in the published list addresses</td></tr><tr><td><code>STATUS_LIST_LENGTH</code></td><td><code>131072</code></td><td>Positions in each new list</td></tr><tr><td><code>STATUS_LIST_FILL_LIMIT</code></td><td><code>0.5</code></td><td>Fraction of a list given out before a new list starts</td></tr><tr><td><code>STATUS_LIST_TTL</code></td><td><code>300</code></td><td>Seconds a verifier may cache a list</td></tr><tr><td><code>STATUS_TRUSTED_ISSUERS</code></td><td>unset</td><td>DIDs trusted to publish a list for another issuer's credentials</td></tr><tr><td><code>ALLOW_UNCHECKED_STATUS</code></td><td><code>false</code></td><td>Accept credentials whose status could not be checked</td></tr><tr><td><code>VERIFY_CLOCK_SKEW_SECONDS</code></td><td><code>300</code></td><td>Allowed clock difference when checking dates</td></tr></tbody></table>

{% hint style="warning" %}
Other settings control the background worker (`STATUS_SYNC_INTERVAL_MS`, `STATUS_SYNC_ALERT_AFTER_MS`, `STATUS_RECONCILE_INTERVAL_MS`), the list address (`STATUS_LIST_BASE_URL`, `CREDENTIAL_SERVICE_BASE_URL`) and the shortest list a verifier accepts (`STATUS_LIST_MIN_LENGTH`). The Docker Compose file passes only some of these to the service. Add the others to its `environment:` block to use them. Watch the logs for `STATUS_SYNC_ALERT` and `STATUS_RECONCILE_ALERT`, which mean the database and a list have drifted apart.
{% endhint %}
