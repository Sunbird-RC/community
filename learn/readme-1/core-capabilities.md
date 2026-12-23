---
description: >-
  What Sunbird RC can do out of the box — with Registry and Credentials, used on
  their own or together.
---

# Core Capabilities

<figure><img src="https://1708923393-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F5AiA9iZeHXWMn8BoXoxo%2Fuploads%2FUzl140s7LPuogyuVWGf7%2Fcore.png?alt=media&#x26;token=860736a3-c1ee-4b73-802d-5ba30c0481cf" alt=""><figcaption></figcaption></figure>

Sunbird RC is one open-source package with two components, **Registry** and **Credentials**. You can use either one on its own, or both together. This page lists what each component can do and the status of each capability.

## Capability matrix

Status labels follow the [Roadmap](https://rc.sunbird.org/help/roadmap): **Released**, **Experimental**, **In Development** and **Roadmap**. **New in v2.2.0** marks capabilities added in Credentials v2.2.0. Everything else marked Released is in v2.1.0 or earlier (Credentials) or v2.2.0 (Registry).

| Component              | Capability                                                                                                                | Status                 |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| Registry               | Schema definition, with field types and field-level privacy                                                               | Released               |
| Registry               | Entity creation: bulk onboarding via CSV, self-registration, links to external systems                                    | Released               |
| Registry               | Ownership, login and authorization                                                                                        | Released               |
| Registry               | Discovery with public, private and consent-based visibility                                                               | Released               |
| Registry               | Attestation and claim workflows                                                                                           | Released               |
| Registry               | Consent: grant, revoke and audit access                                                                                   | Released               |
| Registry               | Basic analytics                                                                                                           | Released               |
| Credentials            | W3C-compliant credential issuance, update and revocation                                                                  | Released               |
| Credentials            | Status lists (W3C Bitstring Status List, IETF Token Status List), suspension and reinstatement                            | New in v2.2.0          |
| Credentials            | Signing keys in Vault (default), Vault Transit, Azure Key Vault or your own key provider                                  | New in v2.2.0          |
| Credentials            | Data Integrity proofs `eddsa-rdfc-2022` and `ecdsa-rdfc-2019`                                                             | New in v2.2.0          |
| Credentials            | Credential formats: `ldp_vc`, `jwt_vc_json`, `vc+sd-jwt`, `mso_mdoc`                                                      | Released               |
| Credentials            | Wallet issuance via OpenID4VCI 1.0 (draft-13 compatible)                                                                  | Released (opt-in)      |
| Credentials            | Wallet presentation via OpenID4VP 1.0 (draft-23)                                                                          | Released (opt-in)      |
| Credentials            | Transaction code, single-use and expiring offers, any OIDC provider as authorization server, PEX                          | New in v2.2.0 (opt-in) |
| Registry + Credentials | [Authority Service](core-capabilities.md#authority-service): multi-tenant access control, configuration and record review | In Development         |

## Registry

A governing body or authority can build a registry that acts as a **single source of truth**.

1. **Define schema as per policy**
   * **Fields and field types:** Create new fields in the registry to store specific types of information, and specify the type of data each field accepts. For example, a student registry might define fields for student name, father's name, mother's name, school name and age — with the age field accepting only numbers.
   * **Field-level privacy:** Set different levels of privacy for different fields based on how sensitive their data is. For example, in a patient registry, fields containing health information can be restricted to authorized healthcare professionals, while less sensitive fields such as demographics are available to a wider range of users.
   * **Consent framework** at schema level
2. **Create entities**
   * Bulk invite or onboard users via CSV
   * Link to external systems
   * Let users self-register
   * Decide, at field level, who can view the content
3. **Define ownership**
   * Define which entities can log in and how authorization is handled
4. **Discovery**
   * Control the visibility of discovery attributes through access control mechanisms such as consent-based sharing. Users can mark each discovery attribute as **public** (visible to all users), **private** (visible only to the user) or **consent-based** (visible to selected users or groups based on their consent).
5. **Attestation and claim workflows**
   * Tenants (users) can define an add-on workflow, customizing its steps to suit their needs, and configure whether claims are approved automatically or manually.
   * Attestation can run on an internal system like Sunbird RC, or on an external system the tenant connects to.
   * Claims can go through multi-level attestation — reviewed by multiple parties or levels of approval.
   * Define validity
6. **Consent**
   * **Grant or revoke consent:** Receive consent requests and grant or revoke access.
   * Consent auditing
7. **Analytics**
   * Basic analytics for registries

## Credentials

1. **Issuance services**
   * W3C compliant
   * Create and issue verifiable credentials
   * Update and revoke credentials
   * Unique ID generation
2. **Credential status** (off by default: set `STATUS_LIST_ENABLED=true`)
   * Revoke or suspend a credential with a reason code, and reinstate a suspended one. Each change is kept in a status history.
   * Status is published as a signed W3C Bitstring Status List. SD-JWT credentials also carry an IETF Token Status List reference. A verifier checks one position in the list, so the issuer does not learn which credential was checked.
   * Revocation is permanent. Suspension can be undone.
   * If a credential says it has a status and the status cannot be checked, verification rejects it unless the operator sets `ALLOW_UNCHECKED_STATUS=true`.
   * See [Credential status lists](https://rc.sunbird.org/credentials/technical-overview/credential-status-lists).
3. **Signing keys and proofs** (new in v2.2.0)
   * `KEY_PROVIDER` chooses where signing keys live: `vault-kv` (default), `vault-transit`, `azure-keyvault`, or `custom` (a module you write).
   * The proof follows the key type. Keys of type `Ed25519VerificationKey2020`, `Ed25519VerificationKey2018` and `RsaVerificationKey2018` keep the proofs of v2.1.0, so existing issuers see no change. Ed25519 keys of type `Multikey` (set `SIGNING_ALGORITHM=eddsa-rdfc-2022` for new DIDs) get an `eddsa-rdfc-2022` Data Integrity proof. P-256 keys get `ecdsa-rdfc-2019`.
   * See [Signing key management](https://rc.sunbird.org/credentials/technical-overview/signing-key-management) and [Data Integrity proofs](https://rc.sunbird.org/credentials/technical-overview/data-integrity-proofs).
4. **Verification**
   * Anyone can verify a credential's signature and status.
   * Holders share credentials with a verifier by consent, from their own wallet.
5. **Digital wallet interoperability (opt-in)**
   * Credentials implements OpenID4VCI and OpenID4VP through the OID4VC service, so citizens can use **any compliant wallet** — Sunbird-built or third-party — to hold and present their credentials. The OID4VC service is optional and is enabled separately.

{% tabs %}
{% tab title="Fetch and store credentials" %}
* **Issuance via OpenID4VCI 1.0** (draft-13 compatible): the issuer publishes a credential offer, the wallet resolves it, exchanges a pre-authorized code for a token, then proves key possession (nonce + PoP) to fetch the credential.
* Supports deferred issuance and issuance notifications.
* **Formats:** `ldp_vc`, `jwt_vc_json`, `vc+sd-jwt`, `mso_mdoc`
* Standard `.well-known` discovery endpoints — no custom wallet integration needed.
* **Release v2.2.0:**
  * A pre-authorized offer can require a 6-digit transaction code (`tx_code`). The code is returned once to the system that creates the offer, which must send it to the holder by a different channel.
  * An offer yields one credential and expires (default 600 seconds, `OFFER_TTL`).
  * Any OIDC provider that issues JWT access tokens can act as the authorization server (authorization code flow with PKCE). Keycloak is not required.
  * Authorization server metadata is served at `/.well-known/oauth-authorization-server`.
  * `GET /qr?data=...` renders a string, such as an offer link, as a QR code PNG.
{% endtab %}

{% tab title="Share with consent" %}
* **Presentation via OpenID4VP 1.0** (draft-23): the verifier describes the claims it needs via DCQL, and the wallet fetches the request object and returns a `vp_token`.
* **Consent is enforced at the wallet** — the holder decides what to disclose against the query; there is no blanket handover.
* The verifier polls the presentation status to confirm what was shared.
* **Release v2.2.0:** the service also evaluates DIF Presentation Exchange (PEX) definitions, accepts `dc+sd-jwt` as another name for `vc+sd-jwt`, and can reject a presentation that discloses claims the verifier did not request (opt-in, `REJECT_UNREQUESTED_DISCLOSURES=true`). A revoked or suspended credential is rejected.
{% endtab %}
{% endtabs %}

## Using Registry and Credentials together

When both components are deployed, a registry can issue verifiable credentials from its own records. Registry's signing and DID features (Signature V2) are provided by the Credentials services, and the registry can also hand credentials to wallets through the OID4VC service.

## In development

### Authority Service

{% hint style="warning" %}
**In Development.** The Authority Service is not part of any Sunbird RC release yet. Its design, APIs and behaviour may change. Don't use it in production.
{% endhint %}

**What it is.** The Authority Service is a small, reusable, **domain-neutral** administrative layer that sits in front of Sunbird RC. It provides multi-tenant access control, configuration, and a lightweight record-review workflow for any registry entity — without encoding business logic specific to a particular sector (agriculture, education, etc.).

**Why it exists.** Sunbird RC already supports per-record ownership, login, field-level privacy, consent and attestation workflows. What it doesn't provide is **multi-tenancy**: a way for each organisation's administrators able to manage only their own registries and records. The Authority Service adds that layer, so multiple organisations can share one instance safely, with a basic review step before a record is treated as trustworthy.

**Core model.**

{% code collapsedlinecount="10" %}
```
Authority → Registry → Credential Profile → Credential
```
{% endcode %}

Definitions of each level, and how they map to existing Sunbird RC concepts such as registry schemas and credential schemas, will be added here.

**Where it fits.** The Authority Service sits in front of Sunbird RC and works across both components. Whether it is optional, and how it is used alongside direct calls to the Registry and Credentials APIs, is being confirmed.

**Status and scope.** Not included in any release. The target release and first-release scope are being confirmed — see the [Roadmap](../../help/roadmap.md). Follow progress on [GitHub Discussions](https://github.com/orgs/Sunbird-RC/discussions).

## Core Registry Verbs

<figure><img src="https://1708923393-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F5AiA9iZeHXWMn8BoXoxo%2Fuploads%2FKPB7ZDEuNKvvfmhnEGGb%2Fimage.png?alt=media&#x26;token=4f7e3485-112e-44fa-b6e2-b7c8e5e3a6b5" alt=""><figcaption></figcaption></figure>
