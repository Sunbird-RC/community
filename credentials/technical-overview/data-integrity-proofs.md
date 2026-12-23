# Data Integrity Proofs

A proof is the digital signature attached to a JSON-LD credential. It shows who issued the credential and that nobody has changed it. This page explains which proof Sunbird RC uses, and how to choose a different one.

## Choosing a proof

The proof follows the type of the issuer's key. You choose the proof by choosing the key type when you create the issuer's DID, either with `keyPairType` in `POST /did/generate` or with `SIGNING_ALGORITHM` on the identity service. See [Signing key management](signing-key-management.md#settings).

* `Ed25519VerificationKey2020` gives an `Ed25519Signature2020` proof. This is the default.
* `Ed25519VerificationKey2018` gives an `Ed25519Signature2018` proof.
* `RsaVerificationKey2018` gives an `RsaSignature2018` proof. It needs the `vault-kv` key provider.
* `Multikey` (Ed25519) gives a `DataIntegrityProof` with the cryptosuite `eddsa-rdfc-2022`. Set `SIGNING_ALGORITHM=eddsa-rdfc-2022` to create these.
* `JsonWebKey2020` (P-256) gives a `DataIntegrityProof` with the cryptosuite `ecdsa-rdfc-2019`. This is the only choice on Azure Key Vault, which holds P-256 keys only.

> With default settings, a new credential gets an `Ed25519Signature2020` proof. JWT, SD-JWT and mdoc credentials are not affected. They are always signed with ES256.

## How a proof is checked

The identity service and the credentials service read the `proof` of the credential, find the issuer's key in the DID document, and check that the key suits the proof. A proof naming a type or key that doesn't fit is refused.

For a `DataIntegrityProof`, the cryptosuite must be `eddsa-rdfc-2022` or `ecdsa-rdfc-2019`, and the key it names must belong to the signer's DID. Presentations from wallets are checked against the holder's key. For `did:jwk` and `did:key` holders the key is read from the identifier itself. A `did:web` holder is resolved over HTTPS.

External verifiers can't resolve a `did:rcw` DID, because it exists only inside Sunbird RC. If credentials are checked outside, use a `did:web` issuer and set `WEB_DID_BASE_URL` on the identity service.

## VC versions

Credentials use one of two contexts. VC 1.1 uses `https://www.w3.org/2018/credentials/v1` with the dates `issuanceDate` and `expirationDate`. VC 2.0 uses `https://www.w3.org/ns/credentials/v2` with `validFrom` and `validUntil`.

The services include both contexts, plus the Data Integrity and Multikey contexts, so signing and checking need no network access. When status lists are on, JSON-LD credentials must be VC 2.0. See [Credential status lists](credential-status-lists.md).
