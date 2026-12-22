---
description: >-
  The microservices behind Sunbird RC credentialling, and how identity, schema,
  issuance and verification flows work.
---

# High-Level Architecture

Sunbird RC's credentialling service is made up of three core microservices and one optional wallet-protocol service. Expand each to learn what it does.

<details>

<summary>Identity microservice</summary>

The central lynchpin for maintaining identities across the system. All identities in Sunbird RC are DID-compliant. DIDs minted for issuers can be resolved over the web with `did:web`. The other microservices depend on it to generate identities and to sign.

It also holds the issuer signing keys, through a pluggable key provider (Vault KV by default, Vault Transit, Azure Key Vault, or one you write). Every signing request is checked and recorded in an audit table. See [Signing key management](technical-overview/signing-key-management.md).

</details>

<details>

<summary>Credential Schema microservice</summary>

Stores the schema of each verifiable credential, along with its associated view template.

</details>

<details>

<summary>Credential Issuance microservice</summary>

The core issuance service. It takes a payload, validates it against the schema, transforms it into a W3C-compliant verifiable credential, and has it signed by the Identity microservice with the issuer's key. Formats: JSON-LD (`ldp_vc`), JWT (`jwt_vc_json`), SD-JWT (`vc+sd-jwt`) and mdoc (`mso_mdoc`).

It also verifies credentials and keeps the credential status: revocation, suspension and the published status lists. A background worker inside this service applies pending status changes to the lists. See [Credential status lists](technical-overview/credential-status-lists.md).

</details>

<details>

<summary>OID4VC microservice (optional)</summary>

Lets standard wallets get credentials (OpenID4VCI) and present them (OpenID4VP). It holds no keys and no credentials of its own. It calls the Credential Issuance, Identity and Credential Schema services, and keeps wallet sessions in memory or in Redis. Wallet sign-in uses an external OpenID Connect provider (Keycloak or another) when the authorization code flow is used.

</details>

## High-level component diagram

<figure><img src=".gitbook/assets/component.png" alt=""><figcaption></figcaption></figure>

## Services, ports and dependencies

<table><thead><tr><th width="172.5040283203125">Service</th><th width="106.1614990234375">Default port</th><th width="499.0234375">Depends on</th></tr></thead><tbody><tr><td>Identity (<code>identity</code>)</td><td>3332</td><td>PostgreSQL, a key store (Vault by default, or Azure Key Vault, or your own provider module)</td></tr><tr><td>Credential Schema (<code>credential-schema</code>)</td><td>3333</td><td>PostgreSQL, Identity</td></tr><tr><td>Credential Issuance (<code>credential</code>)</td><td>3000</td><td>PostgreSQL, Identity, Credential Schema</td></tr><tr><td>OID4VC (<code>oid4vc-service</code>, compose profile <code>oid4vc</code>)</td><td>3400</td><td>Identity, Credential Schema, Credential Issuance. Redis only with <code>SESSION_STORE=redis</code>. An OIDC provider only for the authorization code flow and for bearer auth on <code>POST /oid4vc/offer</code></td></tr><tr><td>Vault</td><td>8200</td><td>Not needed with <code>azure-keyvault</code> or a custom provider</td></tr><tr><td>nginx gateway</td><td>80</td><td>The services it routes to</td></tr></tbody></table>

## What the gateway exposes

The nginx file in the repository routes these credentialling paths. Everything else on the credentialling services is internal.

<table><thead><tr><th>Path</th><th width="173.35784912109375">Goes to</th><th>Notes</th></tr></thead><tbody><tr><td><code>/credentials/status-list/</code></td><td>credentials-service</td><td><code>GET</code> only, no access log. The only credentials-service path exposed. Public status lists and tokens</td></tr><tr><td><code>/oid4vc/</code>, <code>/vp/</code></td><td>oid4vc-service</td><td>Wallet protocol endpoints</td></tr><tr><td><code>/.well-known/openid-credential-issuer</code></td><td>oid4vc-service</td><td>Issuer metadata</td></tr><tr><td><code>/.well-known/openid-configuration</code></td><td>oid4vc-service</td><td>Authorization server metadata</td></tr><tr><td><code>/oid4vc-jwks.json</code></td><td>oid4vc-service</td><td>Rewritten to its <code>/.well-known/jwks.json</code></td></tr></tbody></table>

> The oid4vc locations degrade to a 502 when the service is not running. The nginx config does not route `/.well-known/oauth-authorization-server`. oid4vc-service serves that path itself, so route it too if wallets need it.

## How it works

{% tabs %}
{% tab title="Direct API flow" %}
This sequence diagram explains the following flows:

* Creating an identity
* Creating a schema
* Issuing a credential
* Verifying a credential

<figure><img src=".gitbook/assets/credential-sequence-1.png" alt=""><figcaption></figcaption></figure>
{% endtab %}

{% tab title="OID4VC / VP wallet flow" %}
This sequence diagram explains the OID4VC/VP flow:

* Creating an identity
* Creating a schema
* Fetching issuer metadata (OID4VCI discovery)
* Issuing a credential (OID4VCI, wallet-initiated pre-authorized flow)
* Verifying a credential (OID4VP, DCQL-based presentation)

<figure><img src=".gitbook/assets/sequence_diagram_oid4vc.png" alt=""><figcaption></figcaption></figure>
{% endtab %}
{% endtabs %}
