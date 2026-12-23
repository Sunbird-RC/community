# OpenID for Verifiable Credentials (OID4VCI)

`oid4vc-service` is a protocol façade: it speaks OpenID4VCI 1.0 (issuance) and OpenID4VP 1.0/draft-23 (presentation) on the wallet-facing side, and delegates everything else internally.

{% hint style="info" %}
**Updated for v2.2.0.** This page is the overview. Every route, field and error code is in the [OID4VC Service API](https://rc.sunbird.org/credentials/api-reference/oid4vc-service-api).
{% endhint %}

```mermaid
flowchart LR
    Wallet -->|OpenID4VCI / OpenID4VP| OID4VC[oid4vc-service]
    OID4VC -->|issue / verify| Creds[credentials-service]
    OID4VC -->|oid4vci-configs| Schema[credential-schema]
    Creds -->|signing| Identity[identity-service]
    Identity --> Vault[(Vault)]
```

| Service               | Endpoints used                                                                                   | Role                                                             |
| --------------------- | ------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------- |
| `credentials-service` | `/credentials/issue`, `/credentials/verify`                                                      | Builds and signs the VC, stores it, checks status when verifying |
| `credential-schema`   | `/credential-schema/oid4vci-configs`                                                             | Drives the published issuer metadata                             |
| `identity-service`    | `/utils/sign-jwt` (access tokens, request objects), `/.well-known/jwks.json`, `/did/resolve/:id` | Signs the service's own tokens and returns its public keys       |

{% hint style="info" %}
`oid4vc-service` itself holds no credential keys or storage — only its own short-lived session state and (optionally) its own OAuth/protocol signing key, delegated to `identity-service`.
{% endhint %}

### Supported credential formats

Chosen per credential type via `oid4vciConfig.oid4vciFormats`:

| Format                    | Selective disclosure | Notes                                                                                                |
| ------------------------- | -------------------- | ---------------------------------------------------------------------------------------------------- |
| `ldp_vc`                  | No                   | JSON-LD with a Data Integrity or linked-data proof                                                   |
| `jwt_vc_json`             | No                   | ES256 JWS, signed by identity-service                                                                |
| `vc+sd-jwt` / `dc+sd-jwt` | Yes                  | Via `_sd` digests. One format with two names: `dc+sd-jwt` in OpenID4VCI 1.0, `vc+sd-jwt` in draft-13 |
| `mso_mdoc`                | Per-element          | ES256 COSE\_Sign1, ISO/IEC 18013-5                                                                   |

The service reports `dc+sd-jwt` in its metadata and `vc+sd-jwt` only when `DRAFT13_COMPAT_MODE=true`. A schema author may write either name.

Credentials can also carry a W3C VC Render Method entry (inline SVG or a hosted URL) for wallet-side visual rendering.

### Issuance flow

{% stepper %}
{% step %}
#### Discovery

`GET /.well-known/openid-credential-issuer` — `oid4vc-service` looks up opted-in schemas live from `credential-schema` and returns one `credential_configurations_supported` entry per `<schemaId>_<format>` combination.
{% endstep %}

{% step %}
#### Offer creation (issuer-side)

`POST /oid4vc/offer` with `{credential_configuration_id, format, claims}`, returns `{offer_id, credential_offer_uri, credential_offer, qr_data}`.

Optional fields: `tx_code_required` (the holder must enter a 6-digit code, returned once as `tx_code` and sent to the holder on a separate channel), `expiration_date` (when the issued credential stops being valid) and `grant: "authorization_code"` (see below). An offer lives for `OFFER_TTL` seconds (default 600) and yields one credential.
{% endstep %}

{% step %}
#### Wallet dereferences the offer

`GET /oid4vc/offer/:id` returns the `credential_offer`, including a `pre-authorized_code` grant.
{% endstep %}

{% step %}
#### Token exchange

`POST /oid4vc/token` with the single-use pre-authorized code (a replay returns `400 invalid_grant`), plus `tx_code` when the offer needs one. Three wrong codes end the offer. Returns a short-lived access token plus a single-use `c_nonce`.
{% endstep %}

{% step %}
#### Credential issuance

The wallet presents a proof-of-possession (bound via `kid`, or an inline JWK/`did:jwk`); `oid4vc-service` verifies it, delegates to `credentials-service` (which delegates signing to `identity-service`), and returns the signed credential. The proof can be sent as `proof.jwt` or as `proofs.jwt[]`, and the response carries both `credential` and `credentials[]`.
{% endstep %}
{% endstepper %}

#### Authorization code flow with any OpenID Connect provider

An offer created with `grant: "authorization_code"` carries no claims and no secret. The holder signs in at an OpenID Connect provider and the wallet uses authorization code with PKCE against it. `oid4vc-service` has no `/authorize` endpoint of its own.

* Set `OIDC_ISSUER` to use any provider that issues JWT access tokens. The `KEYCLOAK_*` variables remain as a shorthand for Keycloak.
* The service checks the provider's access token, then reads the holder's record using the token claim named by `OIDC_SUBJECT_CLAIM`. Claims come from the Sunbird RC registry or from a configured HTTP claim source, never from the wallet.
* Optional checks: `OIDC_AUDIENCE`, `OIDC_ENFORCE_CREDENTIAL_SCOPE`, `OIDC_SUBJECT_VERIFIED_CLAIM`.

Variables and details: [OID4VC Service API, Configuration](https://rc.sunbird.org/credentials/api-reference/oid4vc-service-api#configuration).

#### Issuer display and multiple issuers

* `ISSUER_DISPLAY_NAME`, `ISSUER_DISPLAY_LOGO_URI` and `ISSUER_DISPLAY_LOCALE` set the issuer name and logo that wallets show in `display` of the issuer metadata.
* `ADVERTISE_OWN_CREDENTIALS_ONLY=true` (with `ISSUER_DID` set) lists only the schemas authored by that DID. Use it when several issuers share one `credential-schema` service.

### Presentation flow

{% stepper %}
{% step %}
#### Request

`POST /vp/request` takes either a DCQL query (`dcql_query`) or a DIF Presentation Exchange definition (`presentation_definition`), not both. The request object defaults to a signed JAR (`client_id` is the verifier `did:...`). Unsigned and legacy pre-draft-22 modes are available. The bundled `docker-compose.yml` turns signing off (`OID4VP_SIGN_REQUEST=false`) because signing needs a verifier DID that wallets can resolve, such as a `did:web`. See Wallet Integration, Wallet compatibility flags.
{% endstep %}

{% step %}
#### Response

The wallet posts to `/vp/response` (`direct_post`) with its `vp_token`.
{% endstep %}

{% step %}
#### Verification chain

`oid4vc-service` checks, in order: holder/device signature, nonce/session-transcript freshness, each embedded credential's signature and revocation or suspension status, holder binding, and finally DCQL (or PEX) satisfaction against the disclosed claims. With `REJECT_UNREQUESTED_DISCLOSURES=true` it also refuses a presentation that reveals more than the query asked for.
{% endstep %}

{% step %}
#### Status

`GET /vp/status/:id` reports whether the presentation verified. A failure carries a stable `errorCode` such as `REVOKED`, `NONCE_MISMATCH` or `CLAIMS_NOT_SATISFIED`. `?consume=true` returns a final result once and deletes it.
{% endstep %}
{% endstepper %}

For the complete config reference, see [OID4VC Service API, Configuration](https://rc.sunbird.org/credentials/api-reference/oid4vc-service-api#configuration) and `services/oid4vc-service/README.md` §4 in the `sunbird-rc-core` repo.

### Getting started

```bash
docker compose up -d db vault redis
bash enable-v2.sh   # inits vault, brings up identity/credential-schema/credential
docker compose --profile oid4vc up -d --build oid4vc-service
curl -s http://localhost:3400/health
```

For the full local deployment walkthrough (including Apple Silicon build notes), manual testing guide, and production hardening checklist, see `services/oid4vc-service/README.md` §5–§8.
