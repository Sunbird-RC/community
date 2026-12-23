# Docker Compose Setup

{% hint style="info" %}
**System requirements**: 4 cores · 8 GB RAM · 100 GB disk minimum — same as the Registry CLI path.
{% endhint %}

{% stepper %}
{% step %}
### Get the compose file and environment template

Download the latest [docker-compose.yml](https://github.com/Sunbird-RC/sunbird-rc-core/blob/main/docker-compose.yml) and modify values as needed. Then download or create a `.env` file from the [`.env.example`](https://github.com/Sunbird-RC/sunbird-rc-core/blob/main/.env.example) template.
{% endstep %}

{% step %}
### Set the required environment variables

| ENV               | Value     | Description                                                                                                                                                                            |
| ----------------- | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `RELEASE_VERSION` | `v2.2.0`  | Use the latest [release](https://github.com/Sunbird-RC/sunbird-rc-core/releases) of Sunbird RC. See the [v2.2.0 release notes](../../releases/credentialing/v2.2.0-latest-release.md). |
| `SCHEMA_DIR`      | `schemas` | Relative path to the directory where schemas are created.                                                                                                                              |
{% endstep %}

{% step %}
### Add schemas and imports

Create the schema files in the `schemas` directory. Then create an `imports` directory and download the Keycloak realm file and the sample signing key file into it.

{% hint style="warning" %}
The sample signing keys are for local use only — replace them before going to production.
{% endhint %}
{% endstep %}

{% step %}
### Credentials services (optional)

To run the Registry with the credentialling services, see [Signature V1 or V2](https://rc.sunbird.org/use/developer-guide/working-with-source-code#signature-v1-or-v2) and run `bash enable-v2.sh` after the stack is up. The script starts Vault, enables the Vault secrets engines (`transit`, and `kv` when `KEY_PROVIDER` is `vault-kv`, the default), creates the databases for the Node services and starts identity, credential-schema, credential and claim-ms. The compose file also passes the key provider and credential status variables listed in the [Environment Variable Reference](https://rc.sunbird.org/use/developer-guide/environment-variable-reference#credentialling-services).
{% endstep %}

{% step %}
### Set up Keycloak

```bash
docker-compose up -d db
docker-compose up -d keycloak
```

Open the Keycloak admin console at `http://localhost:8080/auth/`, go to **Clients** → `admin-api` → **Credentials** → **Regenerate Secret**, copy the value, and set `KEYCLOAK_SECRET` in `.env` with it.
{% endstep %}

{% step %}
### Start everything and verify

```bash
docker-compose up -d
docker-compose ps
```

The registry swagger JSON is then available at `http://localhost:8081/api/docs/swagger.json`.
{% endstep %}
{% endstepper %}
