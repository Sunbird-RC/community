# OID4VC Service API

## OID4VC Service API

The **oid4vc-service** implements OpenID for Verifiable Credential Issuance (**OID4VCI**) and OpenID for Verifiable Presentations (**OID4VP**) for the Sunbird RC stack. It issues and verifies credentials in four formats (`ldp_vc`, `jwt_vc_json`, SD-JWT VC and `mso_mdoc`) and supports the [W3C VC Render Method](https://www.w3.org/TR/vc-render-method/) for rendering credentials visually.

{% hint style="info" %}
**Updated for release v2.2.0.** New in this release: `tx_code` for pre-authorized offers, single-use offers, offer and credential expiry, any OpenID Connect provider as authorization server, issuer display metadata, advertise-own-credentials-only, opt-in rejection of unrequested disclosures, PEX next to DCQL, `GET /qr`, AS metadata at `/.well-known/oauth-authorization-server`, `dc+sd-jwt` format reporting, and stable VP error codes.
{% endhint %}

> **Prerequisite:** the full Sunbird RC stack must be running (db, vault, redis, `identity-service`, `credential-schema`, `credential-service`, `oid4vc-service`). In the root `docker-compose.yml` the service sits behind the `oid4vc` profile: `docker compose --profile oid4vc up -d oid4vc-service`.

##### Base URLs

| Variable          | Default value           | Service                   |
| ----------------- | ----------------------- | ------------------------- |
| `identity_base`   | `http://localhost:3332` | identity-service          |
| `schema_base`     | `http://localhost:3333` | credential-schema service |
| `credential_base` | `http://localhost:3000` | credentials-service       |
| `oid4vc_base`     | `http://localhost:3400` | oid4vc-service            |

Interactive Swagger docs are served at `/api` on the service port.

***

#### All routes

Wallet-facing routes need no login. `POST /oid4vc/offer`, `POST /vp/request` and `GET /vp/status/:id` are for the issuer or verifier backend. They need a bearer token only when `ENABLE_AUTH=true` (see [Configuration](oid4vc-service-api.md#configuration)).

<table><thead><tr><th width="87.35198974609375">Method</th><th width="195.42828369140625">Path</th><th>Called by</th><th>Purpose</th></tr></thead><tbody><tr><td><code>GET</code></td><td><code>/health</code></td><td>operator</td><td>Liveness. Always 200 with <code>{ status: "UP", service: "oid4vc-service", keycloak: {...} }</code>, even when the auth provider is down</td></tr><tr><td><code>GET</code></td><td><code>/qr?data=&#x3C;text></code></td><td>issuer or verifier UI</td><td>Render any string (max 4096 characters) as a 240 px PNG. 400 if <code>data</code> is missing or too long. <code>Cache-Control: no-store</code></td></tr><tr><td><code>GET</code></td><td><code>/.well-known/openid-credential-issuer</code></td><td>wallet</td><td>Credential Issuer Metadata, built live from <code>credential-schema</code></td></tr><tr><td><code>GET</code></td><td><code>/.well-known/openid-configuration</code></td><td>wallet, registry</td><td>Authorization Server metadata for this service</td></tr><tr><td><code>GET</code></td><td><code>/.well-known/oauth-authorization-server</code></td><td>wallet, conformance suite</td><td>The same document at the RFC 8414 path</td></tr><tr><td><code>GET</code></td><td><code>/.well-known/jwks.json</code></td><td>wallet, verifier</td><td>Public keys for tokens this service signs (proxied from identity-service). <code>{ "keys": [] }</code> until the first token is minted</td></tr><tr><td><code>POST</code></td><td><code>/oid4vc/offer</code></td><td>issuer backend</td><td>Create a credential offer</td></tr><tr><td><code>GET</code></td><td><code>/oid4vc/offer/:id</code></td><td>wallet</td><td>Dereference an offer (<code>credential_offer_uri</code>)</td></tr><tr><td><code>POST</code></td><td><code>/oid4vc/token</code></td><td>wallet</td><td>Token endpoint. Pre-authorized code grant only</td></tr><tr><td><code>POST</code></td><td><code>/oid4vc/nonce</code></td><td>wallet</td><td>Issue a single-use <code>c_nonce</code>. Returns <code>{ c_nonce }</code></td></tr><tr><td><code>POST</code></td><td><code>/oid4vc/credential</code></td><td>wallet</td><td>Credential endpoint. Checks the proof and issues</td></tr><tr><td><code>POST</code></td><td><code>/oid4vc/deferred</code></td><td>wallet</td><td>Deferred credential endpoint. 202 <code>{ pending: true, interval: 60 }</code> while not ready</td></tr><tr><td><code>POST</code></td><td><code>/oid4vc/notification</code></td><td>wallet</td><td>Accepts accept/deny telemetry. Logged, returns 204</td></tr><tr><td><code>POST</code></td><td><code>/vp/request</code></td><td>verifier backend</td><td>Create a presentation request (DCQL or PEX)</td></tr><tr><td><code>GET</code></td><td><code>/vp/request-object/:id</code></td><td>wallet</td><td>Fetch the request object (signed JWS or JSON)</td></tr><tr><td><code>POST</code></td><td><code>/vp/response</code></td><td>wallet</td><td>Submit the <code>vp_token</code> (<code>direct_post</code>)</td></tr><tr><td><code>GET</code></td><td><code>/vp/status/:id</code></td><td>verifier backend</td><td>Poll the result. <code>?consume=true</code> returns a final result once and deletes it</td></tr><tr><td><code>GET</code></td><td><code>/contexts/:typeName</code></td><td>wallet, verifier</td><td>JSON-LD context for a credential type name (<code>application/ld+json</code>), referenced by URL from <code>ldp_vc</code> credentials</td></tr><tr><td><code>GET</code></td><td><code>/vct/:slug</code> and <code>/.well-known/vct/vct/:slug</code></td><td>wallet</td><td>SD-JWT VC Type Metadata for a type whose <code>vct</code> this service built from the schema name. 404 if unknown</td></tr><tr><td><code>GET</code></td><td><code>/render-templates/:schemaId</code></td><td>wallet</td><td>Inline SVG render template of a schema. Sent as a download (<code>Content-Disposition: attachment</code>). 404 if the schema has none</td></tr></tbody></table>

`/vp/*` routes exist only when `OID4VP_ENABLED` is not `false`.

{% hint style="warning" %}
The bundled `nginx/nginx.conf` proxies only `/oid4vc/`, `/vp/`, `/.well-known/openid-credential-issuer`, `/.well-known/openid-configuration` and `/oid4vc-jwks.json` (rewritten to `/.well-known/jwks.json`). `/.well-known/oauth-authorization-server`, `/contexts`, `/vct`, `/render-templates` and `/qr` are reachable on the service port only. Add nginx locations if wallets or consoles must reach them through the gateway.
{% endhint %}

#### Credential formats

Set per schema in `oid4vciConfig.oid4vciFormats` (see [Credential Schema APIs](credential-schema-apis.md)).

| Format (as listed in the schema) | Signed through                              | Selective disclosure | Notes                                                                                                                          |
| -------------------------------- | ------------------------------------------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `ldp_vc`                         | `POST /utils/sign` on identity-service      | No                   | JSON-LD. `credential_signing_alg_values_supported` lists `ES256`, `Ed25519Signature2020`, `eddsa-rdfc-2022`, `ecdsa-rdfc-2019` |
| `jwt_vc_json`                    | `POST /utils/sign-jwt` (ES256)              | No                   | W3C credential under a `vc` claim                                                                                              |
| `vc+sd-jwt` or `dc+sd-jwt`       | `POST /utils/sign-sd-jwt` (ES256)           | Yes                  | Flat claims, digests in `_sd`                                                                                                  |
| `mso_mdoc`                       | `POST /utils/sign-mdoc` (ES256 COSE\_Sign1) | Per element          | ISO/IEC 18013-5. Needs `mdoc.docType` and `mdoc.namespace` and a P-256 (`JsonWebKey2020`) issuer key                           |

The two SD-JWT names are the same format. The service uses `dc+sd-jwt` internally, which is the OpenID4VCI 1.0 name, and accepts either spelling from schema authors and callers. It reports `dc+sd-jwt` in issuer metadata and in the credential response. With `DRAFT13_COMPAT_MODE=true` it reports `vc+sd-jwt` instead, and a multi-format configuration id ends in `_vc+sd-jwt` instead of `_dc+sd-jwt`.

A credential configuration id in the issuer metadata is the schema id when the schema has one format, and `<schemaId>_<format>` when it has more than one.

#### Grants and authorization server

| Grant                         | Offer created with                                        | Who authenticates the holder                       | Token comes from                               |
| ----------------------------- | --------------------------------------------------------- | -------------------------------------------------- | ---------------------------------------------- |
| Pre-authorized code (default) | `POST /oid4vc/offer` with claims                          | Nobody, unless the offer has a `tx_code`           | `POST /oid4vc/token` on this service           |
| Authorization code + PKCE     | `POST /oid4vc/offer` with `"grant": "authorization_code"` | The holder signs in at the OpenID Connect provider | The provider. This service has no `/authorize` |

For the authorization code grant, any OpenID Connect provider that issues JWT access tokens can be the authorization server: Keycloak, or any other provider by setting `OIDC_ISSUER`. The provider is listed first in `authorization_servers` of the issuer metadata and named in the offer's grant. The wallet calls `POST /oid4vc/nonce`, then `POST /oid4vc/credential` with the provider's token. The service checks the token's signature, `iss` and `exp` (and `aud` when `OIDC_AUDIENCE` is set), then finds the holder's record from the token claim named by `OIDC_SUBJECT_CLAIM`, never from anything the wallet sends. A `claims` field sent by the wallet is ignored. The credential is built from the registry record or from a configured claim source.

The wallet may name the credential in the request by `credential_configuration_id`, `credential_identifier`, `vct` (SD-JWT) or `credential_definition.type` (W3C formats).

An authorization code offer is not consumed. Replay is stopped by the provider's single-use authorization code, PKCE, the single-use `c_nonce` and the holder proof.

***

#### Create an offer: request and response

`POST /oid4vc/offer`

<table><thead><tr><th width="261.143310546875">Field</th><th width="87.63226318359375">Required</th><th>Meaning</th></tr></thead><tbody><tr><td><code>credential_configuration_id</code></td><td>yes</td><td>The schema id (recommended), <code>&#x3C;schemaId>_&#x3C;format></code> or the schema name. A name shared by several schemas resolves to the one that supports <code>format</code></td></tr><tr><td><code>claims</code></td><td>no</td><td>Claim values for the credential subject (default <code>{}</code>). Not used for <code>authorization_code</code> offers. For <code>mso_mdoc</code> they are placed under the schema's <code>mdoc.namespace</code> or its <code>elementMapping</code></td></tr><tr><td><code>format</code></td><td>no</td><td>One of the formats enabled on the schema. Derived from the id suffix, else the schema's first format</td></tr><tr><td><code>tx_code_required</code></td><td>no</td><td><code>true</code> makes the holder enter a 6-digit transaction code at the token endpoint. Pre-authorized grant only: with <code>authorization_code</code> the request is refused (400)</td></tr><tr><td><code>grant</code></td><td>no</td><td><code>pre-authorized_code</code> (default) or <code>authorization_code</code> (needs an OIDC provider, else 400)</td></tr><tr><td><code>expiration_date</code></td><td>no</td><td>ISO date or date-time after which the issued credential is no longer valid. Must be in the future, else 400. Written to the credential as <code>expirationDate</code>. JWT and SD-JWT credentials also get an <code>exp</code> claim. An <code>mso_mdoc</code> credential carries no expiry. An expired credential fails verification</td></tr><tr><td><code>tags</code></td><td>no</td><td>Tags stored with the credential. Default: the schema tags</td></tr><tr><td><code>deferred_claim_id</code></td><td>no</td><td>Accepted. The readiness check always reports ready, so issuance is not deferred</td></tr></tbody></table>

```json
POST /oid4vc/offer
{
  "credential_configuration_id": "did:rcw:3b1c...",
  "format": "dc+sd-jwt",
  "claims": { "name": "Asha", "age_over_18": true },
  "tx_code_required": true,
  "expiration_date": "2027-06-30T00:00:00Z"
}
```

```json
{
  "offer_id": "7f0e...",
  "credential_offer_uri": "https://issuer.example/oid4vc/offer/7f0e...",
  "credential_offer": {
    "credential_issuer": "https://issuer.example",
    "credential_configuration_ids": ["did:rcw:3b1c..._dc+sd-jwt"],
    "grants": {
      "urn:ietf:params:oauth:grant-type:pre-authorized_code": {
        "pre-authorized_code": "Qx...",
        "tx_code": { "input_mode": "numeric", "length": 6 }
      }
    }
  },
  "qr_data": "openid-credential-offer://?credential_offer_uri=https%3A%2F%2Fissuer.example%2Foid4vc%2Foffer%2F7f0e...",
  "tx_code": "482913"
}
```

`credential_offer_uri` and `qr_data` are what you put in the QR code. A link to `GET /qr?data=<qr_data>` renders it as a PNG.

**Transaction code.** `tx_code` is returned once, only to the caller of `POST /oid4vc/offer`, and never appears in the offer, the QR data, the dereferenced offer or the logs. Send it to the holder on a different channel from the offer (SMS, e-mail, in person). A code sent together with the offer proves nothing about who received it.

**Offer lifetime and single use.**

<table><thead><tr><th width="232.334228515625">Rule</th><th>Behaviour</th></tr></thead><tbody><tr><td>Offer lifetime</td><td><code>OFFER_TTL</code> seconds (default 600). After that the offer and its code are gone</td></tr><tr><td>Code is single-use</td><td>A <code>pre-authorized_code</code> is consumed when presented. A replay gives <code>400 invalid_grant: bad or used code</code></td></tr><tr><td>One offer, one credential</td><td>The offer is consumed when the credential is issued. If signing fails, it is restored for the rest of its original lifetime so the wallet can retry</td></tr><tr><td>Wrong <code>tx_code</code></td><td><code>400 invalid_grant: wrong tx_code</code>. Three wrong attempts end the offer. A guess does not extend the lifetime</td></tr><tr><td>Missing <code>tx_code</code></td><td><code>400 invalid_request: missing tx_code</code>. No attempt is spent</td></tr><tr><td><code>c_nonce</code></td><td>Single-use, valid <code>NONCE_TTL</code> seconds (default 300)</td></tr><tr><td>Access token</td><td>Valid <code>ACCESS_TOKEN_TTL</code> seconds (default 300)</td></tr></tbody></table>

The wallet sends the code as `tx_code` in the token request (`user_pin` in draft-13 mode).

#### Token, nonce and credential requests

```
POST /oid4vc/token
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:pre-authorized_code&pre-authorized_code=Qx...&tx_code=482913
```

```json
{  
   "access_token": "eyJ...", 
   "token_type": "Bearer", 
   "expires_in": 300, 
   "c_nonce": "n1...", 
   "c_nonce_expires_in": 300 
}
```

Any other `grant_type` gives `400 unsupported_grant_type`.

```
POST /oid4vc/credential
Authorization: Bearer <access_token>
Content-Type: application/json

{ "proofs": { "jwt": ["<proof JWT>"] } }
```

The proof can be sent as `proof: { proof_type: "jwt", jwt }` (draft shape) or `proofs: { jwt: [..] }` (1.0 shape). Only the first proof is used. The proof JWT must meet these rules:

<table><thead><tr><th width="203.61248779296875">Part</th><th>Rule</th></tr></thead><tbody><tr><td>Header <code>typ</code></td><td><code>openid4vci-proof+jwt</code>. Required unless <code>DRAFT13_COMPAT_MODE=true</code></td></tr><tr><td>Header key</td><td><code>jwk</code> (inline) or <code>kid</code> (a DID URL). An inline <code>jwk</code> next to a DID other than <code>did:key</code> or <code>did:jwk</code> is refused</td></tr><tr><td><code>aud</code></td><td>The service <code>PUBLIC_URL</code></td></tr><tr><td><code>nonce</code></td><td>A live, single-use <code>c_nonce</code> from the token or nonce endpoint</td></tr></tbody></table>

```json
{
  "credential": "eyJ...~WyJ...~",
  "credentials": [{ "credential": "eyJ...~WyJ...~" }],
  "c_nonce": "n2...",
  "format": "dc+sd-jwt"
}
```

`credentials[]` is the OpenID4VCI 1.0 shape. `credential` is kept for draft-13 wallets. For `ldp_vc` the credential is a JSON object. For `mso_mdoc` it is a base64url CBOR string.

#### Issuer metadata

`GET /.well-known/openid-credential-issuer` returns `credential_issuer`, `authorization_servers`, `credential_endpoint`, `nonce_endpoint`, `deferred_credential_endpoint`, `notification_endpoint`, and either `credential_configurations_supported` (1.0) or `credentials_supported` (draft-13 mode).

| Metadata field                            | Source                                                                                                                         |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `display` (issuer level)                  | `ISSUER_DISPLAY_NAME`, `ISSUER_DISPLAY_LOGO_URI`, `ISSUER_DISPLAY_LOCALE` (default `en-US`). Left out when the name is not set |
| `authorization_servers`                   | This service, plus the OIDC provider first when one is configured                                                              |
| Per configuration `format`                | `ldp_vc`, `jwt_vc_json`, `dc+sd-jwt` (`vc+sd-jwt` in draft-13 mode), `mso_mdoc`                                                |
| Per configuration `scope`                 | The schema name in lowercase, with spaces and symbols replaced by `-`                                                          |
| Per configuration `display`               | The schema `display`. A `locale` is added (`DEFAULT_DISPLAY_LOCALE`, default `en-US`) when an entry has none                   |
| `vct` (SD-JWT)                            | The schema `vct`, or `<PUBLIC_URL>/vct/<slug>` when it is not an `http(s)` URI                                                 |
| `credential_definition` (W3C formats)     | `type` and an `@context` list that includes `<PUBLIC_URL>/contexts/<schema name>`                                              |
| `doctype`, `claims` (mdoc)                | From the schema `mdoc` block                                                                                                   |
| `credential_signing_alg_values_supported` | `ES256` for JOSE and COSE formats. `ldp_vc` also lists `Ed25519Signature2020`, `eddsa-rdfc-2022`, `ecdsa-rdfc-2019`            |
| `proof_types_supported`                   | `jwt` with `ES256` and `EdDSA` (`ES256` only for mdoc)                                                                         |

With `ADVERTISE_OWN_CREDENTIALS_ONLY=true` and `ISSUER_DID` set, only schemas whose `author` equals `ISSUER_DID` are listed. On the authorization code path the credential endpoint also refuses a request for another issuer's type (400 `invalid_credential_request`). Use it when several issuers share one `credential-schema` service. Without `ISSUER_DID` the flag has no effect.

`GET /.well-known/openid-configuration` and `GET /.well-known/oauth-authorization-server` return the same document: `issuer`, `token_endpoint`, `jwks_uri`, `grant_types_supported` (pre-authorized code only), `token_endpoint_auth_methods_supported: ["none"]` and `pre-authorized_grant_anonymous_access_supported: true`.

#### Presentation requests: DCQL and PEX

`POST /vp/request` takes exactly one of `dcql_query` or `presentation_definition` (both or neither: 400). Optional: `signed` (boolean) and `client_metadata`. Response: `{ transaction_id, request_uri, qr_data }` where `qr_data` is an `openid4vp://` link.

| Query language                  | Request field                                                              | Wallet answers with                                               |
| ------------------------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| DCQL                            | `dcql_query: { credentials: [{ id, format, meta, claims }] }`              | `vp_token` as `{ "<query id>": [ <presentation> ] }`              |
| PEX (DIF Presentation Exchange) | `presentation_definition: { input_descriptors, submission_requirements? }` | `vp_token` plus `presentation_submission` with a `descriptor_map` |

DCQL `meta` by format:

| Format                                           | `meta`                                              | Claim path                         |
| ------------------------------------------------ | --------------------------------------------------- | ---------------------------------- |
| `jwt_vc_json`, `ldp_vc`                          | `type_values: [["VerifiableCredential", "<Type>"]]` | `["credentialSubject", "<claim>"]` |
| `vc+sd-jwt` or `dc+sd-jwt` (either name matches) | `vct_values: ["<vct>"]`                             | `["<claim>"]`                      |
| `mso_mdoc`                                       | `doctype_value: "<docType>"`                        | `["<namespace>", "<element>"]`     |

PEX support: `input_descriptors` with `constraints.fields` (JSONPath `path` list, optional `filter`, `optional`), a `format` restriction, and `submission_requirements` with rules `all` and `pick` (including `from_nested`). Supported filter keywords: `type` (`string`, `number`, `integer`, `boolean`, `object`, `array`), `const`, `enum`, `pattern`, `contains`. An unknown keyword makes the filter fail. `path_nested` is not supported for SD-JWT and mdoc (error code `UNSUPPORTED_FORMAT`).

**Request object modes.**

| Mode     | `client_id`                                              | Content type of `GET /vp/request-object/:id` | Chosen by                                                   |
| -------- | -------------------------------------------------------- | -------------------------------------------- | ----------------------------------------------------------- |
| signed   | The verifier DID, for example `did:web:verifier.example` | `application/oauth-authz-req+jwt`            | `OID4VP_SIGN_REQUEST` (default `true`), or `"signed": true` |
| unsigned | `redirect_uri:<response_uri>`                            | `application/json`                           | `"signed": false`                                           |
| legacy   | `<response_uri>` with `client_id_scheme: "redirect_uri"` | `application/json`                           | `OID4VP_LEGACY_CLIENT_ID_SCHEME=true`                       |

Signing needs a verifier DID that wallets can resolve. Set `VERIFIER_DID` to a `did:web`. If it is not set and the issuer DID is not a `did:web`, `POST /vp/request` fails with 500. The root `docker-compose.yml` sets `OID4VP_SIGN_REQUEST=false` by default for this reason. `GET /vp/request-object/:id` answers 406 if the `Accept` header excludes the stored representation.

**Unrequested disclosures.** With `REJECT_UNREQUESTED_DISCLOSURES=true`, a DCQL presentation of an SD-JWT or W3C credential that reveals claims the query did not ask for is refused (`CLAIMS_NOT_SATISFIED`). Without it (the default), the extra claims are dropped. A query with no `claims` asks for the whole credential and is never refused for this.

##### Verification result and error codes

`GET /vp/status/:id` returns `{ "status": "pending" }` until the wallet answers. Then it returns `status` `verified` or `failed` with these fields:

<table><thead><tr><th width="237.21697998046875">Field</th><th>Meaning</th></tr></thead><tbody><tr><td><code>verified</code></td><td><code>true</code> or <code>false</code></td></tr><tr><td><code>checks</code></td><td><code>holderSignature</code>, <code>nonce</code>, <code>credentialSignatures</code>, <code>holderBinding</code>, <code>revocation</code>, and <code>dcql</code> (or <code>pex</code> for PEX requests). All must be <code>OK</code>, except <code>revocation</code> which is <code>NOT_CHECKED</code> when credentials-service did not evaluate status for every credential (always for mdoc)</td></tr><tr><td><code>claims</code></td><td>The disclosed claims per query id</td></tr><tr><td><code>holderDid</code></td><td>The presenter</td></tr><tr><td><code>credentials[]</code></td><td>Per-credential report, with its own <code>checks.status</code></td></tr><tr><td><code>algs</code></td><td>Signature algorithms seen on the presentations, when any</td></tr><tr><td><code>error</code>, <code>errorCode</code>, <code>errorDetail</code></td><td>On failure. <code>errorCode</code> is stable. Never parse <code>error</code></td></tr></tbody></table>

A final result stays readable until `VP_TXN_TTL` (default 300 s). With `?consume=true` it is returned once and then deleted; a second read is 404. A `pending` result is never consumed.

| `errorCode`                | Meaning                                                                                                                               |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `SIGNATURE_INVALID`        | Issuer proof failed (mdoc: any presentation-level failure)                                                                            |
| `ISSUER_KEY_UNRESOLVED`    | Issuer DID or verification method could not be resolved                                                                               |
| `EXPIRED`, `NOT_YET_VALID` | Credential outside its validity dates                                                                                                 |
| `REVOKED`                  | credentials-service reported the credential revoked or suspended                                                                      |
| `STATUS_UNVERIFIED`        | The credential declares a status that could not be checked and the policy does not accept that (`ALLOW_UNCHECKED_STATUS`)             |
| `HOLDER_BINDING_FAILED`    | Holder signature, subject mismatch or SD-JWT key-binding failure                                                                      |
| `NONCE_MISMATCH`           | `nonce` or audience does not match this request                                                                                       |
| `CLAIMS_NOT_SATISFIED`     | DCQL or PEX not satisfied, or no presentation for a query id                                                                          |
| `MALFORMED_CREDENTIAL`     | `vp_token`, `presentation_submission` or a credential cannot be parsed                                                                |
| `UNSUPPORTED_PROOF`        | Proof type, verification method type or Data Integrity cryptosuite not supported                                                      |
| `UNSUPPORTED_FORMAT`       | For example `path_nested` on SD-JWT or mdoc                                                                                           |
| `PRESENTATION_DECLINED`    | The wallet posted `error=access_denied`. `errorDetail` holds its `error_description` (one line, at most 200 characters, display only) |

`POST /vp/response` returns `{ "redirect_uri": null, "status": "ok" }` on success, `403` with the same `checks` map on a failed verification, and `400` for an unknown, expired or missing `state` or a transaction that is not pending. Credentials are checked through credentials-service, so a revoked or suspended credential is rejected.

#### Configuration

Set these in the environment of `oid4vc-service`. The root `docker-compose.yml` passes only `PORT`, `PUBLIC_URL`, `INTERNAL_URL`, `CREDENTIAL_SERVICE_BASE_URL`, `IDENTITY_BASE_URL`, `SCHEMA_BASE_URL`, `REDIS_URL`, `SESSION_STORE`, `ISSUER_DID`, `OID4VP_ENABLED`, `DRAFT13_COMPAT_MODE`, `OID4VP_SIGN_REQUEST`, `OID4VP_LEGACY_CLIENT_ID_SCHEME`, `VERIFIER_DID`, `ENABLE_AUTH`, `JWKS_URI` and `AUTH_ISSUER` (several under `OID4VC_`-prefixed names in `.env`). Any other variable below must be added to its `environment:` block.

| Variable                                                                                                                                                                                                                  | Default                                    | Meaning                                                                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `PUBLIC_URL`                                                                                                                                                                                                              | `http://localhost:3400`                    | External HTTPS URL. Used as `iss` and `aud` of tokens, request objects and proof checks                                                                            |
| `INTERNAL_URL`                                                                                                                                                                                                            | `PUBLIC_URL`                               | In-network address identity-service uses to fetch `ldp_vc` contexts                                                                                                |
| `ISSUER_DID`                                                                                                                                                                                                              | blank                                      | Fallback issuer DID for schemas with no `author`. Pin it in production                                                                                             |
| `ADVERTISE_OWN_CREDENTIALS_ONLY`                                                                                                                                                                                          | `false`                                    | List and issue only schemas authored by `ISSUER_DID`                                                                                                               |
| `REJECT_UNREQUESTED_DISCLOSURES`                                                                                                                                                                                          | `false`                                    | Refuse presentations that disclose more than the DCQL query asked                                                                                                  |
| `DRAFT13_COMPAT_MODE`                                                                                                                                                                                                     | `false`                                    | Emit draft-13 shapes for wallets such as MOSIP Inji. See [Wallet Integration](https://app.gitbook.com/s/5AiA9iZeHXWMn8BoXoxo/use/integrations/wallet-integration)  |
| `OID4VP_ENABLED`                                                                                                                                                                                                          | `true`                                     | Mount `/vp/*`                                                                                                                                                      |
| `OID4VP_SIGN_REQUEST`, `OID4VP_LEGACY_CLIENT_ID_SCHEME`, `VERIFIER_DID`                                                                                                                                                   | `true`, `false`, blank                     | Request object mode, see above                                                                                                                                     |
| `OFFER_TTL`, `NONCE_TTL`, `ACCESS_TOKEN_TTL`, `DEFERRED_TTL`, `VP_TXN_TTL`                                                                                                                                                | 600, 300, 300, 86400, 300                  | Lifetimes in seconds                                                                                                                                               |
| `SESSION_STORE`, `REDIS_URL`                                                                                                                                                                                              | `memory`, `redis://localhost:6379`         | Use `redis` with more than one replica                                                                                                                             |
| `ENABLE_AUTH`, `JWKS_URI`, `AUTH_ISSUER`                                                                                                                                                                                  | `false`, blank, derived from `JWKS_URI`    | When `ENABLE_AUTH=true`, `POST /oid4vc/offer`, `POST /vp/request` and `GET /vp/status/:id` need a bearer token signed by a key in `JWKS_URI`. Without a token: 401 |
| `OFFER_REQUIRES_STAFF`, `OFFER_STAFF_ROLE`                                                                                                                                                                                | `false`, `issuer-staff`                    | Also require this realm role on offer creation. Needs an OIDC provider, else 400                                                                                   |
| `OIDC_ISSUER`                                                                                                                                                                                                             | blank                                      | Turns on the OIDC authorization server. Any provider that issues JWT access tokens                                                                                 |
| `OIDC_JWKS_URI`                                                                                                                                                                                                           | read from discovery                        | Where to fetch the provider keys                                                                                                                                   |
| `OIDC_ROLES_CLAIM`                                                                                                                                                                                                        | `realm_access.roles`                       | Claim or dotted path holding roles                                                                                                                                 |
| `KEYCLOAK_PUBLIC_URL`, `KEYCLOAK_INTERNAL_URL`, `KEYCLOAK_REALM`                                                                                                                                                          | blank, `KEYCLOAK_PUBLIC_URL`, `sunbird-rc` | Keycloak shorthand used when `OIDC_ISSUER` is not set                                                                                                              |
| `OIDC_SUBJECT_CLAIM`                                                                                                                                                                                                      | blank                                      | Token claim holding the holder's registry key. No default: self-service issuance fails until it is set                                                             |
| `OIDC_AUDIENCE`                                                                                                                                                                                                           | blank                                      | Required `aud` of provider tokens. Unset accepts any audience and logs a warning                                                                                   |
| `OIDC_ENFORCE_CREDENTIAL_SCOPE`                                                                                                                                                                                           | `false`                                    | Require the credential's `scope` in the token                                                                                                                      |
| `OIDC_SUBJECT_VERIFIED_CLAIM`                                                                                                                                                                                             | blank                                      | Claim that must be `true` before the subject claim is trusted, for example `email_verified`                                                                        |
| `ISSUER_DISPLAY_NAME`, `ISSUER_DISPLAY_LOGO_URI`, `ISSUER_DISPLAY_LOCALE`                                                                                                                                                 | blank, blank, `en-US`                      | Issuer `display` in metadata                                                                                                                                       |
| `DEFAULT_DISPLAY_LOCALE`                                                                                                                                                                                                  | `en-US`                                    | Locale added to display entries that lack one                                                                                                                      |
| `REGISTRY_BASE_URL`, `REGISTRY_SUBJECT_ENTITY`, `REGISTRY_SUBJECT_KEY`, `REGISTRY_SUBJECT_SCOPE_FIELD`, `REGISTRY_SUBJECT_SCOPE_VALUE`, `REGISTRY_RELATED_ENTITIES`, `REGISTRY_CLAIM_ALIASES`, `REGISTRY_BIRTHDATE_FIELD` | blank                                      | Where self-service claims come from in the Sunbird RC registry. See `services/oid4vc-service/README.md`                                                            |
| `CLAIM_SOURCE_<NAME>_URL` (+ `_TOKEN`, `_TIMEOUT_MS`), `CLAIM_SOURCE_MAP`, `CLAIM_SOURCE_DEFAULT`                                                                                                                         | `CLAIM_SOURCE_DEFAULT=registry`            | Claims from the authority's own HTTP endpoint instead of the registry                                                                                              |

If more than one record matches the subject, or none does, issuance is refused with `credential_request_denied`.

***

### Walkthrough with the Postman collection

The sections below follow the OID4VC Postman collection step by step. The field tables above are the reference. Examples here use `jwt_vc_json` unless stated.

#### 0. Discovery

Read-only endpoints for service health and OID4VC/OIDC metadata discovery.

##### Health check

```
GET {{oid4vc_base}}/health
```

Returns `200 OK` with `{ "status": "UP", "service": "oid4vc-service", "keycloak": { ... } }`. It stays 200 when the OIDC provider is down.

##### Issuer metadata

```
GET {{oid4vc_base}}/.well-known/openid-credential-issuer
```

Returns the OID4VCI Credential Issuer Metadata document (supported credential configurations, formats, endpoints).

##### Authorization Server metadata

```
GET {{oid4vc_base}}/.well-known/openid-configuration
GET {{oid4vc_base}}/.well-known/oauth-authorization-server
```

Both return the same OAuth 2.0 Authorization Server metadata document for this service. The second path is the RFC 8414 name, which OpenID4VCI wallets request.

##### JWKS

```
GET {{oid4vc_base}}/.well-known/jwks.json
```

Returns the issuer's public JSON Web Key Set, used by wallets/verifiers to validate signatures.

***

#### 1. Setup — Schemas & DIDs

Endpoints on `identity-service` and `credential-schema` used to prepare issuer/holder DIDs and an OID4VCI-enabled credential schema before running any issuance flow.

##### Generate a DID

```
POST {{identity_base}}/did/generate
Content-Type: application/json
```

**Body**

```json
{
  "content": [
    {
      "alsoKnownAs": ["postman-issuer"],
      "services": [],
      "method": "rcw"
    }
  ]
}
```

> Pass `"keyPairType": "JsonWebKey2020"` to generate an EC P-256 key pair (required for `mso_mdoc` issuer DIDs — see Section 6).

**Response** — array of DID Documents, e.g. `id: "did:rcw:..."`. Used to generate issuer, holder, and impostor DIDs.

##### Create an OID4VCI-enabled credential schema

```
POST {{schema_base}}/credential-schema
Content-Type: application/json
```

**Body**

```json
{
  "schema": {
    "type": "https://w3c-ccg.github.io/vc-json-schemas/",
    "version": "1.0.0",
    "id": "{{$guid}}",
    "name": "OID4VC Pilot Credential",
    "author": "{{issuer_did}}",
    "authored": "2026-01-01T00:00:00.000Z",
    "schema": {
      "$id": "OID4VC-Pilot-Credential-1.0",
      "$schema": "https://json-schema.org/draft/2019-09/schema",
      "description": "Pilot credential for OID4VC Postman collection testing",
      "type": "object",
      "properties": { "name": { "type": "string" } },
      "required": ["name"],
      "additionalProperties": true
    }
  },
  "tags": ["oid4vc-pilot"],
  "status": "PUBLISHED",
  "oid4vciConfig": {
    "oid4vciEnabled": true,
    "oid4vciFormats": ["ldp_vc", "jwt_vc_json"],
    "display": [{ "name": "OID4VC Pilot Credential", "locale": "en-US" }]
  }
}
```

The key part enabling OID4VCI is the `oid4vciConfig` block:

<table><thead><tr><th width="169">Field</th><th>Description</th></tr></thead><tbody><tr><td><code>oid4vciEnabled</code></td><td>Must be <code>true</code> for the schema to be offerable via <code>/oid4vc/offer</code>.</td></tr><tr><td><code>oid4vciFormats</code></td><td>One or more of <code>jwt_vc_json</code>, <code>ldp_vc</code>, <code>vc+sd-jwt</code> (or <code>dc+sd-jwt</code>), <code>mso_mdoc</code>.</td></tr><tr><td><code>display</code></td><td>Human-readable display metadata surfaced in issuer metadata / wallets.</td></tr><tr><td><code>vct</code></td><td>(SD-JWT only) the Verifiable Credential Type identifier.</td></tr><tr><td><code>mdoc</code></td><td>(mso_mdoc only) <code>{ docType, namespace, elementMapping? }</code> per ISO/IEC 18013-5.</td></tr><tr><td><code>renderMethod</code></td><td>(optional) embeds a W3C VC Render Method template. Applies to <code>ldp_vc</code> and <code>jwt_vc_json</code>.</td></tr></tbody></table>

**Response** — `201 Created` with the persisted schema, including `schema.id`.

##### List OID4VCI-enabled schemas

```
GET {{schema_base}}/credential-schema/oid4vci-configs
```

Returns an array of schemas that have `oid4vciEnabled: true`, each including `schemaId`, `formats`, and (where applicable) `mdoc.docType` / `mdoc.namespace`. Used by wallets/issuers to discover what can be offered.

***

#### 2. OID4VCI — Credential Issuance Flow

The core issuance flow (pre-authorized code grant), demonstrated here for `jwt_vc_json` but identical in shape for `ldp_vc`, `vc+sd-jwt`, and `mso_mdoc` — only `format` and the request/response payload shape differ.

##### Create a credential offer

```
POST {{oid4vc_base}}/oid4vc/offer
Content-Type: application/json
```

**Body**

```json
{
  "credential_configuration_id": "{{schema_id}}",
  "format": "jwt_vc_json",
  "claims": { "name": "Postman Test Holder" }
}
```

**Response** — `201 Created`

```json
{
  "offer_id": "...",
  "credential_offer_uri": "{{oid4vc_base}}/oid4vc/offer/...",
  "qr_data": "openid-credential-offer://?credential_offer_uri=...",
  "credential_offer": {
    "credential_issuer": "{{oid4vc_base}}",
    "credential_configuration_ids": ["{{schema_id}}_jwt_vc_json"],
    "grants": {
      "urn:ietf:params:oauth:grant-type:pre-authorized_code": {
        "pre-authorized_code": "..."
      }
    }
  }
}
```

> `credential_configuration_ids` is derived from the schema's `id`, not from the display name, since names aren't guaranteed unique. The id is suffixed with the format (e.g. `<schemaId>_jwt_vc_json`) when the schema enables more than one format, as the schema in section 1 does. With one format it is the bare schema id.

##### Dereference an offer (wallet-side)

```
GET {{oid4vc_base}}/oid4vc/offer/{offer_id}
```

Returns the full `credential_offer` payload (grants, `pre-authorized_code`) for a wallet that received only the `offer_id`/ offer URI.

* `404 Not Found` — offer unknown or expired.

##### Exchange the pre-authorized code for a token

```
POST {{oid4vc_base}}/oid4vc/token
Content-Type: application/x-www-form-urlencoded
```

**Body (form-urlencoded)**

| Key                   | Value                                                  |
| --------------------- | ------------------------------------------------------ |
| `grant_type`          | `urn:ietf:params:oauth:grant-type:pre-authorized_code` |
| `pre-authorized_code` | `{{pre_auth_code}}`                                    |

**Response** — `200 OK`

```json
{
  "access_token": "...",
  "token_type": "Bearer",
  "expires_in": 300,
  "c_nonce": "...",
  "c_nonce_expires_in": 300
}
```

* `400 Bad Request` — code already used or invalid (`"bad or used code"`).

##### Sign a proof-of-possession JWT (wallet stand-in)

```
POST {{identity_base}}/utils/sign-jwt
Content-Type: application/json
```

**Body**

```json
{
  "DID": "{{holder_did}}",
  "payload": { "aud": "{{oid4vc_base}}", "nonce": "{{c_nonce}}" },
  "header": { "typ": "openid4vci-proof+jwt" }
}
```

This is a test/dev convenience — in production the wallet signs this proof itself with the holder's private key. Returns `{ "jwt": "..." }`.

##### Request the credential

```
POST {{oid4vc_base}}/oid4vc/credential
Authorization: Bearer {{access_token}}
Content-Type: application/json
```

**Body**

```json
{
  "proof": { "proof_type": "jwt", "jwt": "{{pop_jwt}}" }
}
```

A wallet that follows OpenID4VCI 1.0 sends `{ "proofs": { "jwt": ["{{pop_jwt}}"] } }` instead. Both are accepted.

**Response** — `200 OK`

```json
{
  "format": "jwt_vc_json",
  "credential": "...",
  "credentials": [{ "credential": "..." }],
  "c_nonce": "..."
}
```

* `401 Unauthorized` — missing/invalid bearer token.

##### Verify an issued credential

```
POST {{credential_base}}/credentials/verify
Content-Type: application/json
```

**Body**

```json
{
  "verifiableCredential": "{{issued_credential}}"
}
```

**Response** — `200 OK`, with per-check results, e.g.:

```json
{
  "checks": [{ "proof": "OK", "expired": "OK" }]
}
```

***

#### 3. OID4VCI — Negative Tests

Documents expected error responses for common failure conditions.

| Scenario                                  | Request                                                                                                                                             | Expected result                                            |
| ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| **Replay pre-auth code**                  | `POST /oid4vc/token` with an already-used `pre-authorized_code`                                                                                     | `400` — `"bad or used code"`                               |
| **Unknown `credential_configuration_id`** | `POST /oid4vc/offer` with a nonexistent configuration id                                                                                            | `404` — not enabled                                        |
| **Unsupported format**                    | `POST /oid4vc/offer` with a `format` not enabled on the schema (e.g. requesting `vc+sd-jwt` on a schema only configured for `jwt_vc_json`/`ldp_vc`) | `400` — format not supported                               |
| **Dereference unknown offer**             | `GET /oid4vc/offer/00000000-0000-0000-0000-000000000000`                                                                                            | `404` — not found or expired                               |
| **Missing Authorization header**          | `POST /oid4vc/credential` without a `Bearer` token                                                                                                  | `401` — missing bearer token                               |
| **Missing transaction code**              | `POST /oid4vc/token` for an offer created with `tx_code_required: true`, without `tx_code`                                                          | `400` — `invalid_request: missing tx_code`                 |
| **Wrong transaction code**                | Same request with a wrong `tx_code`. Three wrong attempts end the offer                                                                             | `400` — `invalid_grant: wrong tx_code`                     |
| **Past `expiration_date`**                | `POST /oid4vc/offer` with an `expiration_date` that is not in the future                                                                            | `400` — `expiration_date must be in the future`            |
| **Wrong proof nonce**                     | `POST /oid4vc/credential` with a proof whose `nonce` is not a live `c_nonce`                                                                        | `400` — `invalid_or_missing_proof`, with a fresh `c_nonce` |
| **Wrong proof audience**                  | Proof `aud` is not the service `PUBLIC_URL`                                                                                                         | `400` — `invalid_proof: PoP audience mismatch`             |

Example — unsupported format:

```
POST {{oid4vc_base}}/oid4vc/offer
Content-Type: application/json

{ "credential_configuration_id": "{{schema_id}}", "format": "vc+sd-jwt", "claims": {} }
```

→ `400 Bad Request`

***

#### 4. OID4VP — Presentation Flow

Verifier-initiated presentation flow using [DCQL](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html) (Digital Credentials Query Language) and the `direct_post` response mode.

##### Verifier creates a presentation request

```
POST {{oid4vc_base}}/vp/request
Content-Type: application/json
```

**Body**

```json
{
  "dcql_query": {
    "credentials": [
      {
        "id": "pilot_cred",
        "format": "jwt_vc_json",
        "claims": [{ "path": ["credentialSubject", "name"] }]
      }
    ]
  }
}
```

**Response**

```json
{
  "transaction_id": "...",
  "request_uri": "..."
}
```

##### Wallet fetches the request object

```
GET {{vp_request_uri}}
```

The response depends on the request mode (see above). A signed request returns a JWS (`application/oauth-authz-req+jwt`). An unsigned or legacy request returns plain JSON. The root `docker-compose.yml` sets `OID4VP_SIGN_REQUEST=false`, so on that stack the payload is plain JSON, which is what the Postman collection expects. It includes:

```json
{
  "nonce": "...",
  "state": "...",
  "dcql_query": { ... }
}
```

##### Sign the VP token (wallet stand-in)

```
POST {{identity_base}}/utils/sign-jwt
Content-Type: application/json
```

**Body**

```json
{
  "DID": "{{holder_did}}",
  "payload": {
    "aud": "{{oid4vc_base}}",
    "nonce": "{{vp_nonce}}",
    "vp": { "verifiableCredential": ["{{issued_credential}}"] }
  },
  "header": { "typ": "JWT" }
}
```

##### Submit the Verifiable Presentation (`direct_post`)

```
POST {{oid4vc_base}}/vp/response
Content-Type: application/json
```

**Body**

```json
{
  "state": "{{vp_state}}",
  "vp_token": "{{vp_jwt}}"
}
```

**Response** — `200 OK`, `{ "status": "ok" }`.

##### Verifier polls the transaction status

```
GET {{oid4vc_base}}/vp/status/{transaction_id}
```

**Response** — `200 OK`

```json
{
  "status": "verified",
  "verified": true,
  "checks": {
    "holderSignature": "OK",
    "nonce": "OK",
    "credentialSignatures": "OK",
    "holderBinding": "OK",
    "revocation": "OK",
    "dcql": "OK"
  },
  "claims": { "pilot_cred": { "name": "Postman Test Holder" } },
  "holderDid": "did:jwk:..."
}
```

***

#### 5. OID4VP — Negative Tests

| Scenario                          | Request                                                                    | Expected result                                   |
| --------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------- |
| **Unknown `state`**               | `POST /vp/response` with a bogus `state`                                   | `400` — unknown or expired state                  |
| **Unknown transaction id**        | `GET /vp/status/00000000-0000-0000-0000-000000000000`                      | `404` — transaction not found                     |
| **Replay an already-verified VP** | `POST /vp/response` again with the same `state`/`vp_token`                 | `400` — transaction not pending (replay rejected) |
| **Holder-binding mismatch**       | An **impostor** DID signs someone else's credential and submits it as a VP | `403` — `"holder binding failed"`                 |

The holder-binding negative test repeats the full flow from Section 4 (fresh `/vp/request`, fetch request object) but signs the VP token with an `impostor_did` instead of `holder_did`, over the original holder's issued credential — the service must detect the DID mismatch and reject with `403`.

***

#### 6. mso\_mdoc — Issuance & Verification

ISO/IEC 18013-5 mobile-document (mDL) format issuance and verification, using an EC P-256 issuer key.

> mdoc **presentation** (OID4VP) requires a wallet to build a CBOR `DeviceResponse` signed with COSE, which can't be produced in a API endpoint.

##### Generate an mdoc issuer DID (EC P-256 / JsonWebKey2020)

```
POST {{identity_base}}/did/generate
Content-Type: application/json
```

**Body**

```json
{
  "content": [
    {
      "alsoKnownAs": ["postman-mdoc-issuer"],
      "services": [],
      "method": "rcw",
      "keyPairType": "JsonWebKey2020"
    }
  ]
}
```

Response DID's `verificationMethod[0].type` is `JsonWebKey2020` with `publicKeyJwk.crv: "P-256"`.

##### Create an `mso_mdoc` schema

```
POST {{schema_base}}/credential-schema
```

Same shape as Section 1, with:

```json
"oid4vciConfig": {
  "oid4vciEnabled": true,
  "oid4vciFormats": ["mso_mdoc"],
  "display": [{ "name": "Postman mDL Credential", "locale": "en-US" }],
  "mdoc": {
    "docType": "org.iso.18013.5.1.mDL",
    "namespace": "org.iso.18013.5.1"
  }
}
```

`GET {{schema_base}}/credential-schema/oid4vci-configs` will list this schema with `formats: ["mso_mdoc"]` and the `mdoc.docType`/`mdoc.namespace` echoed back.

##### Create an mdoc offer, exchange for token, request credential

Identical to the core issuance flow (`/oid4vc/offer` → `/oid4vc/token` → sign PoP JWT → `/oid4vc/credential`), except:

* `format` is `"mso_mdoc"`
* `credential_configuration_ids[0]` equals the schema id directly (no format suffix)
* The returned `credential` is a base64url-encoded CBOR structure — it contains **no** `.` (JWT-style) or `~` (SD-JWT-style) separators.

##### Verify an issued mdoc credential

```
POST {{credential_base}}/credentials/verify
Content-Type: application/json
```

**Body**

```json
{ "verifiableCredential": "{{mdoc_credential}}" }
```

**Response**

```json
{
  "checks": [{ "proof": "OK" }],
  "docType": "org.iso.18013.5.1.mDL"
}
```

##### Negative test — tampered mdoc

Submitting a corrupted credential (e.g. appending garbage bytes) to `/credentials/verify` must fail cleanly: either `checks[0].proof: "NOK"` or a populated `errors` array — never a silent pass.

***

#### 7. W3C VC Render Method

Demonstrates the [W3C VC Render Method](https://www.w3.org/TR/vc-render-method/) spec: embedding a visual (SVG) rendering template in an issued credential, addressed by content digest.

##### Create a schema with an inline SVG `renderMethod`

```
POST {{schema_base}}/credential-schema
```

```json
"oid4vciConfig": {
  "oid4vciEnabled": true,
  "oid4vciFormats": ["jwt_vc_json"],
  "display": [{ "name": "Postman Render Method Credential", "locale": "en-US" }],
  "renderMethod": {
    "type": "SvgRenderingTemplate",
    "name": "Postman Card",
    "svg": "<svg xmlns='http://www.w3.org/2000/svg' width='300' height='150'><text x='10' y='50'>{{credentialSubject.name}}</text></svg>"
  }
}
```

##### Issue the credential

Standard offer → token → PoP → `/oid4vc/credential` flow (Section 2). The decoded JWT payload's `vc.renderMethod`(or top-level `renderMethod`) contains:

```json
[
  {
    "type": "SvgRenderingTemplate",
    "id": ".../render-templates/...",
    "digestMultibase": "z..."
  }
]
```

* `id` is a URL hosting the rendered SVG template.
* `digestMultibase` is a multibase/multihash (SHA-256, base58btc) digest of the served template bytes.

##### Fetch the hosted render template & verify its digest

```
GET {render_template_url}
```

**Response** — `200 OK`, `Content-Type: image/svg+xml`, body containing `<svg`.

The consumer recomputes the multibase/multihash SHA-256 digest of the returned SVG bytes and asserts it equals the credential's `digestMultibase` — this is how a verifier confirms the rendering template hasn't been tampered with.

***

#### 8. vc+sd-jwt — Issuance & Verification

IETF **SD-JWT VC** format ([draft-ietf-oauth-sd-jwt-vc](https://datatracker.ietf.org/doc/draft-ietf-oauth-sd-jwt-vc/)) with real selective disclosure.

##### Create a `vc+sd-jwt` schema

```
POST {{schema_base}}/credential-schema
```

```json
"oid4vciConfig": {
  "oid4vciEnabled": true,
  "oid4vciFormats": ["vc+sd-jwt"],
  "vct": "Postman SD-JWT Credential",
  "display": [{ "name": "Postman SD-JWT Credential", "locale": "en-US" }]
}
```

Note the additional `vct` field (Verifiable Credential Type). If it is left out, the schema name is used. A `vct` that is not an `http(s)` URI is published as `<PUBLIC_URL>/vct/<slug>`, and that URL serves the type metadata. `dc+sd-jwt` is accepted as an alternative to `vc+sd-jwt` in `oid4vciFormats`.

##### Create offer, exchange token, request credential

Same flow as Section 2 with `format: "vc+sd-jwt"`. The offer body may include selectively-disclosable claims, e.g.:

```json
{
  "credential_configuration_id": "{{sdjwt_schema_id}}",
  "format": "vc+sd-jwt",
  "claims": { "name": "SD-JWT Holder", "age_over_18": true }
}
```

**Response** from `POST /oid4vc/credential`:

```json
{
  "format": "dc+sd-jwt",
  "credential": "<jwt>~<disclosure1>~<disclosure2>~...",
  "credentials": [{ "credential": "<jwt>~<disclosure1>~<disclosure2>~..." }],
  "c_nonce": "..."
}
```

`format` is `dc+sd-jwt` by default and `vc+sd-jwt` when `DRAFT13_COMPAT_MODE=true`. Either name is accepted in the offer request.

The `~`-separated suffix segments are the selective disclosures per the SD-JWT format.

##### Verify the issued SD-JWT credential

```
POST {{credential_base}}/credentials/verify
Content-Type: application/json
```

```json
{ "verifiableCredential": "{{sdjwt_credential}}" }
```

**Response** — `{ "checks": [{ "proof": "OK" }] }`.

***

#### Appendix: Collection Variables

The Postman collection uses these variables to pass state between requests. When implementing your own client, model equivalent state:

| Variable                                                                        | Set by                                               | Used by                                                          |
| ------------------------------------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------------------- |
| `issuer_did`, `holder_did`, `impostor_did`                                      | `POST /did/generate`                                 | Schema `author`, PoP/VP JWT signing                              |
| `schema_id`, `mdoc_schema_id`, `render_schema_id`, `sdjwt_schema_id`            | `POST /credential-schema`                            | `credential_configuration_id` in `/oid4vc/offer`                 |
| `offer_id`                                                                      | `POST /oid4vc/offer`                                 | `GET /oid4vc/offer/{offer_id}`                                   |
| `pre_auth_code`                                                                 | `POST /oid4vc/offer` (via `credential_offer.grants`) | `POST /oid4vc/token`                                             |
| `access_token`, `c_nonce`                                                       | `POST /oid4vc/token`                                 | `POST /oid4vc/credential`(Authorization header, PoP JWT `nonce`) |
| `pop_jwt`                                                                       | `POST /utils/sign-jwt`                               | `POST /oid4vc/credential`(`proof.jwt`)                           |
| `issued_credential`, `mdoc_credential`, `render_credential`, `sdjwt_credential` | `POST /oid4vc/credential`                            | `POST /credentials/verify`, VP token payload                     |
| `vp_transaction_id`, `vp_request_uri`                                           | `POST /vp/request`                                   | `GET /vp/status/{id}`, wallet fetch of request object            |
| `vp_nonce`, `vp_state`                                                          | `GET {vp_request_uri}`                               | VP JWT payload, `POST /vp/response`                              |
| `vp_jwt`                                                                        | `POST /utils/sign-jwt`                               | `POST /vp/response` (`vp_token`)                                 |
| `render_template_url`, `render_digest`                                          | Decoded from issued render-method credential         | `GET {render_template_url}` digest check                         |
