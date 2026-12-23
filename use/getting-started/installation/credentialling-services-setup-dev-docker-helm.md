# Credentialling Services setup (Dev / Docker / Helm)

The same three-way split as the Registry: run locally for development, bring it up with Docker Compose, or deploy to Kubernetes with Helm.

{% tabs %}
{% tab title="Development" %}
* Node.js version: `v20.11.0`
* Runs identity-service, credential-schema, and credentials-service locally. Vault is required — see Working with the Vault.
* Environment variables: check the [docker-compose.yml](https://github.com/Sunbird-RC/sunbird-rc-core/blob/main/docker-compose.yml) for the values credentialling services expect (e.g. `DATABASE_URL=postgres://postgres:postgres@db:5432/registry`).
* Per service: `cd` into the service directory, `yarn install`, then `yarn start`.
* `identity-service` and `credentials-service` keep their state in PostgreSQL. Apply the migrations before the first start: `yarn prisma migrate deploy`. The Docker images of the three services do this themselves on start (`start:migrate:prod`).
* Vault: with the default `KEY_PROVIDER=vault-kv`, enable a KV v2 engine whose path matches `VAULT_ROOT_PATH` (`vault secrets enable -path=kv kv-v2`). With `KEY_PROVIDER=vault-transit`, enable the Transit engine (`vault secrets enable transit`).

**Dependency chain**

```mermaid
flowchart LR
    Vault --> Identity[Identity Service]
    DB[(Database)] --> Identity
    DB --> Schema[Credential Schema Service]
    Identity --> Schema
    DB --> Creds[Credentials Service]
    Identity --> Creds
    Schema --> Creds
```
{% endtab %}

{% tab title="Docker Compose" %}
* System requirements: 4 Cores / 8 GB RAM / 100 GB disk (same as Registry).
* Download the [credentialling docker-compose.yml](https://github.com/Sunbird-RC/devops/blob/main/deploy-as-code/docker/v2/credentialling/docker-compose.yml) from the `devops` repo.
* Create a `.env` from the example file provided alongside it.
* Or use the `docker-compose.yml` and `.env.example` at the root of `sunbird-rc-core`. They start `db`, `vault`, `identity`, `credential-schema` and `credential`, with the optional `oid4vc-service` behind the `oid4vc` profile. Images are `ghcr.io/sunbird-rc/<name>:${RELEASE_VERSION}`.
* Initialise Vault once with `bash setup_vault.sh docker-compose.yml vault` (also `make compose-init`). It unseals Vault, writes the root token to `.env` as `VAULT_TOKEN` and enables the secrets engines: `transit` always, and `kv` when `KEY_PROVIDER` is `vault-kv` (the default). It does not unseal Vault again after a restart.

```bash
docker-compose up -d
docker-compose ps
```

Swagger: `<base-url>/docs`
{% endtab %}

{% tab title="Helm" %}
{% hint style="warning" %}
Same trip-up as the Registry Helm page: this deploys from `Sunbird-RC/devops`, not a `deployment` repo, and the credentialling charts live specifically at `deploy-as-code/helm/v2/credentialling`.
{% endhint %}

System requirements and prerequisites are the same as the Registry Helm setup, plus the [High-Level Architecture](https://rc.sunbird.org/learn/technical-overview/registry/high-level-architecture) page is worth a read first.

{% stepper %}
{% step %}
##### Clone the repo

```bash
git clone https://github.com/Sunbird-RC/devops.git
cd devops/deploy-as-code/helm/v2/credentialling
```

Pre-check and namespace creation: same commands as the Registry Helm flow.
{% endstep %}

{% step %}
##### Deploy Vault

Credentialling Services use HashiCorp Vault as the keystore. Follow [HashiCorp's Kubernetes Raft deployment guide](https://developer.hashicorp.com/vault/tutorials/kubernetes/kubernetes-raft-deployment-guide) in the same namespace you created above, then:

1. **Initialize** (first time only): `vault operator init` — save the unseal keys and root token securely. Base64-encode the root token as `VAULT_SECRET_TOKEN` in `values.yaml`.
2. **Unseal**: `vault operator unseal`, repeated with enough distinct unseal keys to reach the threshold (typically 3).
3. **Log in**: `vault login <root_token>`.
4. **Enable a KV engine**: `vault secrets enable -path=kv kv-v2` — whatever path you choose here must match `root_path: http://vault:8200/v1/kv` in `values.yaml`.
{% endstep %}

{% step %}
##### Create secrets and deploy

In `values.yaml`, base64-encoded:

* `VAULT_SECRET_TOKEN` — the initial root token _(mandatory)_
* `DB_URL` — e.g. `postgres://{{username}}:{{password}}@localhost:5432/{{database_name:sunbirdrc}}` _(mandatory)_

```bash
helm upgrade --install --namespace=demo-registry demo-registry helm_charts --create-namespace
kubectl get pods -n demo-registry
```
{% endstep %}
{% endstepper %}
{% endtab %}
{% endtabs %}

### Service configuration

Environment variables passed to each credentialling service. Defaults are those of v2.2.0. The complete tables are in the [Environment Variable Reference](https://rc.sunbird.org/use/developer-guide/environment-variable-reference#credentialling-services).

{% tabs %}
{% tab title="Identity Service" %}
| Env var             | Description                                                                                                                                                                                  |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `DATABASE_URL`      | `postgres://<username>:<password>@<db_url>:<db_port>/<db_name>`                                                                                                                              |
| `VAULT_BASE_URL`    | Vault API address, e.g. `http://<vault_address>:8200/v1/`                                                                                                                                    |
| `VAULT_TOKEN`       | Vault API token                                                                                                                                                                              |
| `VAULT_ROOT_PATH`   | KV mount for `vault-kv`: a mount name such as `kv`, or a URL ending in it such as `http://<vault_address>:8200/v1/kv`. Unset means `secret`.                                                 |
| `VAULT_TIMEOUT`     | API timeout for Vault in ms. Default `5000`.                                                                                                                                                 |
| `VAULT_PROXY`       | `true` to use the proxy settings of the environment. Default `false`.                                                                                                                        |
| `KEY_PROVIDER`      | Where signing keys are held: `vault-kv` (default), `vault-transit`, `azure-keyvault`, `custom`                                                                                               |
| `JWKS_URI`          | JWKS URI of the OAuth2 resource server for handling Bearer tokens                                                                                                                            |
| `ENABLE_AUTH`       | `false` turns authentication off. If unset, authentication is on (the service logs a warning).                                                                                               |
| `WEB_DID_BASE_URL`  | Base URL to generate a web-based DID                                                                                                                                                         |
| `SIGNING_ALGORITHM` | Key type of new DIDs when the request names none: `Ed25519Signature2020` (also the result when unset), `Ed25519Signature2018`, `eddsa-rdfc-2022`, `JsonWebSignature2020`, `RsaSignature2018` |

Supported signature suites: `Ed25519Signature2020`, `Ed25519Signature2018`, `RSASignature2018`, and (from v2.2.0) `eddsa-rdfc-2022` and `JsonWebSignature2020` as `SIGNING_ALGORITHM` values.
{% endtab %}

{% tab title="Credential Schema Service" %}
| Env var                 | Description                                                                                   |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| `DATABASE_URL`          | `postgres://<username>:<password>@<db_url>:<db_port>/<db_name>`                               |
| `IDENTITY_BASE_URL`     | identity-service base URL, e.g. `http://identity-service:3332`                                |
| `JWKS_URI`              | JWKS URI of the OAuth2 resource server                                                        |
| `ENABLE_AUTH`           | `false` turns authentication off. If unset, authentication is on.                             |
| `RESOLVABLE_SCHEMA_IDS` | Default `false`. `true` stores a keyless DID document for each schema id so that it resolves. |
| `PORT`                  | Default `3333`                                                                                |
{% endtab %}

{% tab title="Credential Issuance Service" %}
| Env var                         | Description                                                                                                                                                                                                       |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `DATABASE_URL`                  | `postgres://<username>:<password>@<db_url>:<db_port>/<db_name>`                                                                                                                                                   |
| `IDENTITY_BASE_URL`             | identity-service base URL                                                                                                                                                                                         |
| `SCHEMA_BASE_URL`               | credential-schema base URL                                                                                                                                                                                        |
| `CREDENTIAL_SERVICE_BASE_URL`   | Base URL of this service, used to set the verify URL in the QR code. In the Docker deployment it is the internal address.                                                                                         |
| `CREDENTIAL_SERVICE_PUBLIC_URL` | Public HTTPS base URL that external verifiers can reach. Sets the status list addresses. Set it when `STATUS_LIST_ENABLED=true`.                                                                                  |
| `QR_TYPE`                       | Set to `W3C_VC` to embed a compressed VC in the QR code instead of a verify-credential URL                                                                                                                        |
| `STATUS_LIST_ENABLED`           | Default `false`. `true` adds a status entry to new credentials and checks it on verification. See [credential status](https://rc.sunbird.org/use/releases/credentialing/v2.2.0-latest-release#credential-status). |
| `PORT`                          | Default `3000`                                                                                                                                                                                                    |

`credentials-service` does not read `JWKS_URI` or `ENABLE_AUTH`, although the compose files pass them.
{% endtab %}
{% endtabs %}
