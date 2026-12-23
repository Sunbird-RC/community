# Wallet Integration

{% hint style="info" %}
**Applies to** Sunbird RC v2.1.0 and later · **Service** `oid4vc-service` · **Protocols** OpenID4VCI 1.0, OpenID4VP 1.0/draft-23
{% endhint %}

{% hint style="info" %}
**v2.2.0** adds wallet-facing changes: transaction codes, single-use offers, sign-in at any OpenID Connect provider, PEX next to DCQL, and fixes for MOSIP Inji Wallet. They are listed under What v2.2.0 changes for wallets. Full route and field reference: [OID4VC Service API](https://rc.sunbird.org/credentials/api-reference/oid4vc-service-api).
{% endhint %}

From v2.1.0, Sunbird RC speaks wallet protocols directly — a conformant wallet can receive a credential from a Sunbird RC issuer and present it back to a Sunbird RC verifier with zero Sunbird-specific integration (no SDK, no issuer pre-registration, no proprietary API).

{% stepper %}
{% step %}
#### Demo apps

Two thin reference UIs over the public `oid4vc-service` endpoints demonstrate both halves of the flow (issuer and verifier), with no privileged access beyond what a third party could build.
{% endstep %}

{% step %}
#### Issuer flow

A schema must opt in with an `oid4vciConfig` block (`oid4vciEnabled: true`, plus `oid4vciFormats`) before it's visible to wallets. Discovery is a live lookup, so newly-opted-in schemas show up immediately — no cache to bust.

The issuer backend calls `POST /oid4vc/offer` and shows the returned `qr_data` as a QR code (`GET /qr?data=...` renders it as a PNG). The offer is either a pre-authorized offer, optionally with a 6-digit transaction code that you send to the holder by another channel, or an `authorization_code` offer where the holder signs in at an OpenID Connect provider.
{% endstep %}

{% step %}
#### Verifier flow

Pick or write a DCQL query (or a DIF Presentation Exchange definition) in the verifier app → scan the presentation-request QR with the same wallet → consent to disclosure.

The verifier's status panel reports six checks: `holderSignature`, `nonce`, `credentialSignatures`, `holderBinding`, `revocation`, and `dcql` (`pex` for a Presentation Exchange request). All six passing means the presenter controls the holder key, the credential is genuine, not revoked or suspended, it's bound to that holder, and the disclosed claims satisfy the query exactly. Any failure shows which stage failed, and a failed result carries a stable `errorCode`. `revocation` reads `NOT_CHECKED` when the credential has no status mechanism (every mdoc) or its unchecked status was accepted.
{% endstep %}
{% endstepper %}

For the curl-level setup and full API walkthrough, see `services/oid4vc-service/README.md` §5 (deployment) and §6 (manual testing) in the `sunbird-rc-core` repo.

### Wallet compatibility flags

Three flags exist purely to accommodate wallets at different points on the OpenID4VC standards timeline. None affect the credential itself, only the protocol envelope.

| Flag                             | Default | Effect                                                                                                                                                               |
| -------------------------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `DRAFT13_COMPAT_MODE`            | `false` | Emit OpenID4VCI draft-13 shapes instead of final 1.0. See the table below. Intended for the MOSIP Inji Wallet.                                                       |
| `OID4VP_SIGN_REQUEST`            | `true`  | Sign the OpenID4VP request object as a JAR with a `did:`-prefixed `client_id`. Set `false` for unsigned plain JSON; overridable per-request via `{"signed": false}`. |
| `OID4VP_LEGACY_CLIENT_ID_SCHEME` | `false` | Emit the pre-draft-22 shape — `client_id` is the bare `response_uri`, with `client_id_scheme: "redirect_uri"` as a separate field, unsigned. Needed by walt.id.      |

**What `DRAFT13_COMPAT_MODE` changes**

<table data-header-hidden><thead><tr><th width="199.2847900390625"></th><th></th><th></th></tr></thead><tbody><tr><td>Item</td><td>Final 1.0 (default)</td><td><code>DRAFT13_COMPAT_MODE=true</code></td></tr><tr><td>Issuer metadata key</td><td><code>credential_configurations_supported</code></td><td><code>credentials_supported</code></td></tr><tr><td>Offer object</td><td><code>credential_configuration_ids</code></td><td><code>credentials</code></td></tr><tr><td>Transaction code in the grant</td><td><code>tx_code: { input_mode: "numeric", length: 6 }</code> (only when the offer needs one)</td><td><code>user_pin_required: true</code> or <code>false</code></td></tr><tr><td>SD-JWT format name</td><td><code>dc+sd-jwt</code> (configuration ids end in <code>_dc+sd-jwt</code>)</td><td><code>vc+sd-jwt</code> (configuration ids end in <code>_vc+sd-jwt</code>)</td></tr><tr><td>Proof JWT header <code>typ</code></td><td><code>openid4vci-proof+jwt</code> required</td><td>Not required</td></tr></tbody></table>

These are the same in both modes: the token request accepts the code as `tx_code` or `user_pin`, the token response always carries `c_nonce` and `c_nonce_expires_in`, and the credential endpoint accepts `proof.jwt` or `proofs.jwt[]`. The service accepts either SD-JWT name in requests in both modes.

**OpenID4VP request modes**

| Mode               | `client_id`                                       | Signing                                | Selected by                           |
| ------------------ | ------------------------------------------------- | -------------------------------------- | ------------------------------------- |
| signed _(default)_ | the verifier DID, e.g. `did:web:verifier.example` | JWS, `application/oauth-authz-req+jwt` | `OID4VP_SIGN_REQUEST` unset or `true` |
| unsigned           | `<response_uri>`                                  | none, plain JSON                       | `{"signed": false}` per request       |
| legacy             | `<response_uri>` + separate `client_id_scheme`    | none, plain JSON                       | `OID4VP_LEGACY_CLIENT_ID_SCHEME=true` |

{% hint style="info" %}
Per spec, the `redirect_uri` client-id scheme must never be signed — which is why choosing signed mode forces the `did:` prefix.
{% endhint %}

### What the wallet actually talks to

Issuer/verifier-side calls like `POST /oid4vc/offer` and `POST /vp/request` are never wallet-facing.

{% tabs %}
{% tab title="Issuance (OpenID4VCI)" %}
| Endpoint                                    | Purpose                                                                             |
| ------------------------------------------- | ----------------------------------------------------------------------------------- |
| `GET /.well-known/openid-credential-issuer` | Discovery, live from `credential-schema`'s opted-in schemas                         |
| `GET /oid4vc/offer/:id`                     | Dereference the offer deep link                                                     |
| `POST /oid4vc/token`                        | `pre-authorized_code` grant (with `tx_code` if required) → access token + `c_nonce` |
| `POST /oid4vc/nonce`                        | A fresh single-use `c_nonce` (used with the authorization code flow)                |
| `POST /oid4vc/credential`                   | Proof-of-possession JWT → signed credential                                         |
| `POST /oid4vc/deferred`                     | Collect a deferred credential                                                       |
| `POST /oid4vc/notification`                 | Accept/deny telemetry (logged, returns 204)                                         |

| Endpoint                            | Purpose                                      |
| ----------------------------------- | -------------------------------------------- |
| `GET /vp/request-object/:id`        | Fetch the request object (JWS or plain JSON) |
| `POST /vp/response` (`direct_post`) | Submit the `vp_token`                        |

Other wallet-reachable routes: `/.well-known/openid-credential-issuer`, `/.well-known/openid-configuration` and `/.well-known/oauth-authorization-server` (metadata), `/.well-known/jwks.json`, `/contexts/:typeName`, `/vct/:slug` and `/render-templates/:schemaId`. The bundled nginx exposes only some of these; see the [OID4VC Service API](https://rc.sunbird.org/credentials/api-reference/oid4vc-service-api).

Deep links: `openid-credential-offer://...` (offers), `openid4vp://...` (presentation requests) — both delivered as `qr_data`. Holder binding accepts either a resolvable DID (`kid` in the PoP JWT) or an inline JWK/`did:jwk`, so wallets that don't publish DIDs still work. `oid4vc-service` itself holds no credential keys or storage — only short-lived session state and its own protocol signing key (which lives in Vault via `identity-service`).

For the complete env-var reference (TTL settings, Keycloak auth setup, per-schema issuer DID behavior), see `services/oid4vc-service/README.md` §4 in the `sunbird-rc-core` repo.

### What v2.2.0 changes for wallets

| Change                  | What a wallet sees                                                                                                                                                                                                                     |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Transaction code        | An offer made with `tx_code_required: true` has `tx_code` (numeric, 6 digits) in its grant. The wallet sends the code in the token request. Wrong code: `400 invalid_grant`. Three wrong codes end the offer                           |
| Single-use offers       | An offer yields one credential. A second `credential` request on the same offer fails with `400 Offer session expired`                                                                                                                 |
| Offer lifetime          | An offer expires after `OFFER_TTL` seconds (default 600)                                                                                                                                                                               |
| Credential expiry       | An offer can carry `expiration_date`. The issued credential then has an expiry (`exp` in JWT and SD-JWT)                                                                                                                               |
| Authorization code flow | The issuer metadata lists an OpenID Connect provider first in `authorization_servers`. The wallet signs the holder in there with PKCE, then calls `/oid4vc/nonce` and `/oid4vc/credential`. Any OIDC provider works, not only Keycloak |
| Issuer display          | `display` (name, logo, locale) at the top of the issuer metadata when `ISSUER_DISPLAY_NAME` is set                                                                                                                                     |
| Own credentials only    | With `ADVERTISE_OWN_CREDENTIALS_ONLY=true` the metadata lists only the credentials this issuer authored                                                                                                                                |
| AS metadata path        | `/.well-known/oauth-authorization-server` serves the same document as `/.well-known/openid-configuration`                                                                                                                              |
| `dc+sd-jwt`             | SD-JWT VC is reported as `dc+sd-jwt` (OpenID4VCI 1.0 name). `vc+sd-jwt` only in draft-13 mode                                                                                                                                          |
| PEX                     | `POST /vp/request` accepts a `presentation_definition` as an alternative to `dcql_query`                                                                                                                                               |
| Unrequested disclosure  | Opt-in: with `REJECT_UNREQUESTED_DISCLOSURES=true` a presentation that discloses more than the DCQL query asked for is refused                                                                                                         |
| Declined presentations  | A wallet that answers with `error=access_denied` is recorded as `PRESENTATION_DECLINED` and the verifier sees it, instead of a malformed-presentation failure                                                                          |

#### Inji Wallet compatibility changes

v2.2.0 makes these Inji Wallet compatibility changes compared with v2.1.0:

| Change                                  | Effect                                                                                                                                                                                                           |
| --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `proofs.jwt[]` accepted                 | OpenID4VCI 1.0 wallets send the key proof as `proofs: { jwt: [..] }`. Only the first proof is used. The older `proof.jwt` still works                                                                            |
| `credentials[]` returned                | The credential and deferred responses carry `credentials: [{ credential }]` next to `credential`                                                                                                                 |
| `@context` in W3C format metadata       | For `ldp_vc` and `jwt_vc_json`, `credential_definition` in the metadata lists `https://www.w3.org/2018/credentials/v1` and `<PUBLIC_URL>/contexts/<schema name>`. Inji-based wallets build their request from it |
| Request by `credential_definition.type` | On the authorization code path a wallet may name a W3C credential by its type list instead of a configuration id                                                                                                 |
| Presentations without `proofPurpose`    | A JsonWebSignature2020 presentation proof that has no `proofPurpose` is accepted as `authentication`                                                                                                             |
| `ldp_vc` with `credentialStatus`        | Verifying a JSON-LD credential that carries a status entry no longer fails inside the proof check. The status itself is checked separately by credentials-service                                                |
| PEX filters                             | Filters with a `type` are accepted (`string`, `number`, `integer`, `boolean`, `object`, `array`) together with `const`, `enum`, `pattern` and `contains`                                                         |
| Draft-13 mode                           | `DRAFT13_COMPAT_MODE=true`, as in the table above                                                                                                                                                                |

For an Inji-based wallet, set `DRAFT13_COMPAT_MODE=true`. This documentation has no interop test record for Inji Wallet itself.

{% hint style="success" %}
**Verified wallet interop** — beyond the self-driven test harness (all four credential formats issue and verify end-to-end), the service README records `jwt_vc_json` and `vc+sd-jwt` issuance and presentation against the walt.id wallet and presentation against the Paradym wallet.
{% endhint %}
{% endtab %}
{% endtabs %}
