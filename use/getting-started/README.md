# Getting started

Sunbird RC is one open-source package with two components, **Registry** and **Credentials**. You can use either one on its own, or both together. Pick the path that matches what you need.

## New to Sunbird RC? Choose your path

| Path                       | Choose this if you want to…                                                                        |
| -------------------------- | -------------------------------------------------------------------------------------------------- |
| **Registry only**          | Build an authoritative registry of people, entities or things, with APIs, attestation and consent. |
| **Credentials only**       | Issue and verify W3C verifiable credentials from data you already hold in another system.          |
| **Registry + Credentials** | Build a registry and issue verifiable credentials from its records.                                |

Before you start, install the [Pre-requisites](developer-setup.md) for your path.

{% tabs %}
{% tab title="Registry only" %}
**Quick start**

* [Docker Compose Setup](installation/docker-compose-setup.md) — the default settings leave credential signing off, so the Registry runs on its own.
* Or the [Registry CLI](installation/registry-cli.md) for a guided local setup.

**Next steps**

* [Creating Your Own Schemas](../developer-guide/schema-setup/creating-your-own-schemas.md)
* [Registry API reference](https://rc.sunbird.org/registry/api-reference/registry/using-the-apis)
* [Core Capabilities](../../learn/readme-1/core-capabilities.md)
{% endtab %}

{% tab title="Credentials only" %}
**Quick start**

* [Credentialling Services setup](installation/credentialling-services-setup-dev-docker-helm.md) — use the **Docker Compose** tab.

**Next steps**

* [Credentials API reference](https://rc.sunbird.org/credentials/api-reference/credential-issuance-apis)
* [Wallet Integration](../integrations/wallet-integration.md) — optional, to issue to and verify from any compliant wallet
{% endtab %}

{% tab title="Registry + Credentials" %}
**Quick start**

1. Follow [Docker Compose Setup](installation/docker-compose-setup.md).
2. From the `sunbird-rc-core` folder, run `bash enable-v2.sh`. This brings up Vault, identity, credential-schema, credentials and claim-ms, and restarts the Registry with signing, DIDs and claims turned on.

**Next steps**

* [Signature V1 or V2](../developer-guide/working-with-source-code.md#signature-v1-or-v2) — how the Registry signs credentials
* [Wallet Integration](../integrations/wallet-integration.md) — optional
{% endtab %}
{% endtabs %}

## Going to production

For a Kubernetes deployment, see [Helm Setup](installation/helm-setup.md) and the **Helm** tab of [Credentialling Services setup](installation/credentialling-services-setup-dev-docker-helm.md).

{% hint style="warning" %}
The production deployment guides are being reviewed for v2.2.0. Check with the community on [GitHub Discussions](https://github.com/orgs/Sunbird-RC/discussions) before deploying to production.
{% endhint %}

## Already running Sunbird RC?

See [For existing adopters](for-existing-adopters.md) for what's new, what changed, compatibility and upgrade steps.

## In this section

* [Pre-requisites](developer-setup.md)
* [Installation](installation/)
* [For existing adopters](for-existing-adopters.md)
