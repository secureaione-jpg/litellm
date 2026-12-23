# Cloud agent inventory

A proxy administrator can open **Agents > Discovered** to compare cloud listings with LiteLLM registrations. Each source covers one scope visible to one cloud identity. An exact registration match shows its LiteLLM names. An unresolved registration or incomplete scan can produce **Unknown**. An agent registered behind a gateway address, or only in `model_list`, shows no match. Scans read provider metadata only. They never invoke agents or create registrations.

## Set up the proxy

Install the `litellm-proxy-extras` version that this proxy pins. Vertex AI sources also need the `google-auth` package, which the Docker image already includes. Before upgrading a cluster that uses `--use_prisma_db_push`, set `DISABLE_SCHEMA_UPDATE=true` on all older workers and disable their schema jobs. If you set `general_settings.disable_prisma_schema_update` in your config, set it to `true` too. It overrides the environment variable. An older schema push can drop both discovery tables, including provider waits. A normal upgrade does not recreate them, and discovery returns 503 until you start the new image once with `--use_prisma_db_push`. Run migrations from the new image only.

1. Drain any earlier discovery workers that share these cloud quotas. Apply the normal LiteLLM migrations with discovery disabled. Verify that the primary Postgres database contains `LiteLLM_ResourceDiscoverySource` and `LiteLLM_ResourceDiscoveryInventory`. Until both exist, discovery returns 503 and starts no scans.
2. Deploy the same proxy version to all replicas. Use Linux with process limits and readable process memory counters under /proc. Budget up to two additional Postgres connections per proxy process. The database role needs the TEMP privilege, which Postgres grants by default. Allow for one scan child per database, with a 30 CPU-second limit and a 256 MiB resident memory threshold sampled every 250 ms. A child can briefly exceed that threshold. A replica that cannot run the child logs a warning, retries every minute and still serves the inventory. The child does not use `HTTPS_PROXY` or a private certificate authority, so each replica needs direct access to the cloud APIs. The FIPS build does not support discovery yet and keeps it off. Discovery also stays off when `DATABASE_URL` uses `sslidentity`, or asks for strict server checks (`sslaccept=strict`, `sslmode=verify-ca` or `sslmode=verify-full`) without naming a certificate authority file.
3. Add these settings to your existing proxy configuration. Both flags default to false. Set only the second flag to false to hide the tab while keeping the API available. The tab appears in the dashboard that the discovery proxy serves. A control plane dashboard does not show it for a selected data plane.

```yaml
general_settings:
  enable_resource_discovery: true
  show_discovery_tab: true

credential_list:
  - credential_name: finance
    credential_values:
      aws_access_key_id: os.environ/FINANCE_AWS_KEY
      aws_secret_access_key: os.environ/FINANCE_AWS_SECRET
    credential_info: {}
```

4. Each source names one LiteLLM credential: an entry in `credential_list`, or one saved through the `/credentials` API or the dashboard. Give it read-only access. Discovery reads these values and nothing else:

   | Cloud | Values | Access it needs |
   | --- | --- | --- |
   | AWS | `aws_access_key_id`, `aws_secret_access_key` and, for temporary keys, `aws_session_token` | Identity verification, AgentCore runtime list and detail reads. Inventory includes runtimes in transitional and failed states, so check readiness in AWS before using one |
   | Foundry | `tenant_id`, `client_id`, `client_secret` | Agent listing in the project |
   | Vertex AI | `vertex_credentials`: a service account key, as a JSON object, as JSON text or as the path of a file on every replica | Project lookup and reasoning engine listing |

   Other ways of signing in, such as an AWS role or Google workload identity, are not supported, and a scan never falls back to the proxy's own cloud access. A credential that is missing or incomplete refuses a new source, and a scan of an existing one reports `denied` and keeps the last list. `os.environ/NAME` works as it does for models, in `config.yaml` and in a credential an administrator saves, and a name that isn't set is refused.

   Each scan reads a saved credential from the database, so a rotated key is used by the next scan on every replica. A deleted credential can stay usable on another replica that still holds a copy, as it can for models: that copy is dropped at the next reload when `store_model_in_db` is on, and at restart otherwise.

5. Restart the proxy. Set `PROXY_URL` to its base URL and supply a full administrator key through `ADMIN_KEY`. Create a source with your actual account and region.

```sh
curl --fail-with-body -X POST "$PROXY_URL/v1/agents/discovery/sources" \
  -H "Authorization: Bearer $ADMIN_KEY" -H "Content-Type: application/json" \
  -d '{"name":"Finance","provider":"aws_agentcore","credential_name":"finance","account":"123456789012","region":"us-east-1"}'
```

For Foundry use `azure_foundry`, the account subdomain and the exact project name in `account` and `project`. For Vertex use `vertex_ai` with `project`, `project_number` (a string) and `region`. Name a credential for that cloud. The optional `interval_seconds` accepts 60 to 604800 and defaults to 300.

The first scan is due immediately. Check the source scope, last success, retry time and proxy latency before adding more sources. The dashboard shows 25 agents per page. **Refresh** restarts pagination after inventory changes. **Sync** makes the source due at once, or asks for one more check if one is running. It respects provider waits. **Pause** and **Resume** act on one source, **Stop scanning** and **Resume scanning** on every source. Read-only administrators can view inventory.

## Recover a scan

All paths below start at `/v1/agents/discovery`. Send the same administrator header as above. Use `GET /sources` to read the source ID, revision and last result. A failed scan preserves the last inventory. A successful scan moves absent agents to **No longer listed**. Cleanup removes confirmed absences after 30 days.

- For access or scope errors, verify the credential and scope. To pause a source click **Pause**, or send `PATCH /sources/{source_id}` with its current revision and state, for example `{"revision":1,"state":"paused"}`. Set the state to `active` to resume. To replace a scope, retire the old source and create another.
- A page has eight seconds and the scan has five minutes. At one second per page, a scan reads about 15,000 Foundry or Vertex agents with ordinary definitions, or 800 AgentCore runtimes. The distance to the database does not change this. Foundry and Vertex pages hold 100 agents while their definitions average under 80 KB. An AgentCore page holds four runtimes because each one needs its own detail call. Smaller definitions and faster pages can reach more, until the scan uses 30 CPU-seconds, 1,000 pages, 100,000 rows or 32 MiB of normalized data. A source that does not fit keeps failing and never publishes a partial inventory.
- A failed or interrupted scan runs again by itself. Repeated timeouts and temporary errors wait longer each time, up to the source's interval. When a reply from the provider is lost, for example by a read timeout, a dropped connection, a crash, Stop, or pausing, retiring or changing the credential of the source, every source sharing that quota first waits 60 seconds. A provider's own retry time is honored up to 24 hours. **Sync** does not shorten either wait.
- Two things pause a source until you resume it: a resource limit, and three crashes in a row, which includes a proxy that dies during the scan. Check capacity and the source size, then click **Resume** or set the state to `active`.

## Roll out or roll back

Click **Stop scanning** or send `POST /stop` before changing replica configuration. Verify `stopped` with `GET /sources` and confirm that children have exited on every replica. Stop persists across restarts and leaves the inventory readable. Once all replicas agree on the database, registrations, credentials and schema, click **Resume scanning** or send `POST /resume`. Every active source is then due at once. Treat results as stale until each source succeeds.

For database restoration, disable discovery on all replicas first and drain the children. A restored claim expires by itself. A restore can lose a provider's retry time, so the provider may ask for it again. Verify the restored stop flag before reactivation and restart browsing from the first page.

To roll back, stop discovery and verify child exit. Disable both flags. Back up the database. Set `general_settings.disable_prisma_schema_update: true` or `DISABLE_SCHEMA_UPDATE=true` with no config override on every rollback worker. Disable schema jobs before starting the older image. Verify the source count, retry deadlines and inventory count after rollback. Keep the additive tables, the `resource_discovery` setting and its `:initialized` marker together. The marker lets a deployment with no sources detect a lost Stop setting. If the setting goes missing, restore it from a trusted backup before resuming.
