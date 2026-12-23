# Credentialling

Release history for the Credentialling Services — Identity, Credential Schema, and Credential.

{% updates format="full" %}
{% update date="2026-12-23" tags="new-release,improvements" %}
## v2.2.0 — Credential status, key providers and OID4VC options <a href="#v2.2.0" id="v2.2.0"></a>

[Read the v2.2.0 release notes](v2.2.0-latest-release.md)

Credential status lists with suspension and reinstatement (W3C Bitstring Status List and IETF Token Status List), a pluggable signing-key provider (Vault KV, Vault Transit, Azure Key Vault or your own), and W3C Data Integrity proofs (`eddsa-rdfc-2022`, `ecdsa-rdfc-2019`). The OID4VC service adds transaction codes, single-use offers, sign-in through any OpenID Connect provider and DIF Presentation Exchange. Defaults keep the v2.1.0 behaviour.
{% endupdate %}

{% update date="2026-08-10" tags="new-release,improvements" %}
## v2.1.0 — Standards-based wallet interoperability <a href="#v2.1.0" id="v2.1.0"></a>

[Read the v2.1.0 release notes](v2.1.0-latest-release.md)

The first feature-bearing release in roughly two years. A new `oid4vc-service` makes the platform speak **OpenID4VCI 1.0** for issuance and **OpenID4VP 1.0/draft-23** for presentation, so any conformant wallet can receive a credential from a Sunbird RC deployment and present it back to a Sunbird RC verifier with no Sunbird-specific integration. Four credential formats are supported end-to-end, and W3C VC Data Model 2.0 lands alongside the existing 1.1 support.
{% endupdate %}

{% update date="2026-05-21" tags="fixes" %}
## v2.0.3 — Security and stability <a href="#v2.0.3" id="v2.0.3"></a>

[Read the v2.0.3 release notes](v2.0.3.md)

The platform-wide maintenance release, as it applied to the credentialling stack: Node dependency remediation across the Credential, Credential Schema and Identity services, the same hardened image baseline, and the repository-wide secrets cleanup.
{% endupdate %}

{% update date="2024-02-13" tags="improvements" %}
## v2.0.0-beta3 — Initial Credentialling Services release <a href="#v2.0.0-beta3" id="v2.0.0-beta3"></a>

[Read the v2.0.0 release notes](v2.0.0.md)

The first release of the three-service credentialling stack — Identity Service, Credential Schema Service and Credential Service — which replaced the registry's older built-in signing and certificate path.
{% endupdate %}
{% endupdates %}

***

## Artifacts

All images are published on GHCR.

| Artifact                  | Image                                               |
| ------------------------- | --------------------------------------------------- |
| Identity Service          | `ghcr.io/sunbird-rc/sunbird-rc-identity-service`    |
| Credential Schema Service | `ghcr.io/sunbird-rc/sunbird-rc-credential-schema`   |
| Credential Service        | `ghcr.io/sunbird-rc/sunbird-rc-credentials-service` |
| OID4VC Service (optional) | `ghcr.io/sunbird-rc/sunbird-rc-oid4vc-service`      |
