# Signing Key Management

Every credential is digitally signed by its issuer. The identity microservice holds the issuer's secret signing keys and does all the signing. You choose where those keys are stored by setting `KEY_PROVIDER` on the identity service. If you set nothing, it uses `vault-kv`.

## Key providers

<details>

<summary>vault-kv (default)</summary>

Keys are kept in HashiCorp Vault's key-value store. The identity service reads a key from Vault and signs with it. Set `VAULT_BASE_URL` and `VAULT_TOKEN`.

</details>

<details>

<summary>vault-transit</summary>

Keys are created inside Vault's Transit engine and can't be exported. Vault signs and returns only the signature. Enable the engine once with `vault secrets enable transit`, and set `KEY_PROVIDER=vault-transit`.

</details>

<details>

<summary>azure-keyvault</summary>

Keys are created inside Azure Key Vault or Managed HSM. Azure signs and returns only the signature. Azure supports only P-256 keys, so also set `REQUIRED_KEY_ALGORITHMS=P-256` and `SIGNING_ALGORITHM=JsonWebSignature2020`.

Set `KEY_PROVIDER_URL` and `KEY_PROVIDER_AUTH_METHOD` (`client-secret` or `managed-identity`). For `client-secret`, also set `AZURE_TENANT_ID`, `AZURE_CLIENT_ID` and `AZURE_CLIENT_SECRET`. The Azure identity needs permission to read, create and sign with keys.

</details>

<details>

<summary>custom</summary>

Write your own provider, for example for AWS or Google Cloud KMS. Set `KEY_PROVIDER=custom` and `KEY_PROVIDER_MODULE` to the absolute path of a JavaScript file inside the identity container. The interface is in `services/identity-service/src/keys/key-provider.ts`.

</details>

{% hint style="info" %}
For the strongest protection, use **`vault-transit`** or **`azure-keyvault`**, because the private key never leaves the store.
{% endhint %}

## When keys are created

A key is created when you create a DID with `POST /did/generate`. Send `"withKey": false` to create a DID with no key. Such a DID can never sign, and a key is never added to it later.

JWT, SD-JWT and mdoc credentials are signed with a P-256 key. If the DID has a key but no P-256 key, one is added the first time it signs one of these. A DID whose own key is already P-256 uses that key.

## Who can use a key

By default, every caller with a valid token can sign with any key. To restrict this, keep `ENABLE_AUTH` on, set `JWKS_URI` and set `ENFORCE_KEY_AUTHORITY=true`. A key then remembers the authority of the caller who created it, and only callers with the same authority can sign with it. Keys created without an authority stay open to every caller. The authority comes from the token claim named by `AUTHORITY_CLAIM` (default `authority`).

## Audit log

Every signing attempt is recorded in the `SigningAuditLog` table: who asked, which key, the purpose, the outcome (`SIGNED`, `DENIED` or `FAILED`) and a SHA-256 fingerprint of the data. The data itself is never stored. If a row can't be written, the signature is discarded.

## Settings

<table><thead><tr><th width="225.74871826171875">Variable</th><th width="156.70751953125">Default</th><th>What it does</th></tr></thead><tbody><tr><td><code>KEY_PROVIDER</code></td><td><code>vault-kv</code></td><td>Where keys are kept</td></tr><tr><td><code>SIGNING_ALGORITHM</code></td><td>unset</td><td>Key type of new DIDs. Unset gives <code>Ed25519VerificationKey2020</code>. <code>eddsa-rdfc-2022</code> gives <code>Multikey</code>, <code>JsonWebSignature2020</code> gives <code>JsonWebKey2020</code> (P-256), <code>RsaSignature2018</code> gives RSA (<code>vault-kv</code> only)</td></tr><tr><td><code>REQUIRED_KEY_ALGORITHMS</code></td><td><code>Ed25519,P-256</code></td><td>Key types the provider must support, checked at startup</td></tr><tr><td><code>ENFORCE_KEY_AUTHORITY</code></td><td><code>false</code></td><td>Restrict each key to callers with the same authority</td></tr><tr><td><code>AUTHORITY_CLAIM</code></td><td><code>authority</code></td><td>Token claim that holds the caller's authority</td></tr></tbody></table>

A request can always choose its own key type with `keyPairType`. See Data integrity proofs for what each type produces.

