# AAP/Satellite before-and-after patch comparison (starter implementation)

Workflow:
1. `pre_patching.yml` (success edge)
2. Existing patching job (ALWAYS edge to post)
3. `post_patching.yml` (success edge to comparison)
4. `compare_patching.yml`

Use the same AAP inventory and the same `dynamic_inventory_group` on all nodes. The group should be narrowly scoped; default `all` is a convenience, not a safety control. Configure real patching with `update_check_only: false` on the existing patch job.

Both capture jobs need a Machine credential for RPM queries and the existing Satellite custom credential that injects `SATELLITE_SERVER_URL`, `SATELLITE_USERNAME`, `SATELLITE_PASSWORD`, and `SATELLITE_VALIDATE_CERTS` as **environment variables** (not extra vars). The execution environment must contain `redhat.satellite` and Python `requests`. The pre/post playbooks rely on the collection's built-in support for these `SATELLITE_*` environment variables; do not define `satellite_url`, `satellite_username`, or `satellite_password` manually. The comparison-only template does **not** need the Satellite credential.

Existing injector example:
```yaml
env:
  SATELLITE_PASSWORD: '{{ password }}'
  SATELLITE_USERNAME: '{{ username }}'
  SATELLITE_SERVER_URL: '{{ host }}'
  SATELLITE_VALIDATE_CERTS: 'false'
```
The `SATELLITE_SERVER_URL` value should be a fully qualified `https://...` URL. AAP runs the Satellite module in the EE for localhost plays so these environment variables should be available. `SATELLITE_VALIDATE_CERTS=false` disables TLS certificate verification; this mirrors your current credential for testing, but prefer trusting your Satellite CA and setting `true` for production.

Uses AAP `set_stats` workflow artifacts. Suitable for a small pilot; installed RPM lists and full errata dictionaries can become large for many hosts. For production, persist snapshots outside the ephemeral EE (such as object storage) and propagate only the storage URLs and checksum in `set_stats`.

The report compares the full installed RPM name+epoch+version+release+arch identifiers, recording which appeared and disappeared. An RPM upgrade normally produces one old and one new entry; this starter does not pair them into one record. For install-only kernels, added entries may not remove older versions.

Satellite `host_errata_info` without content_view/lifecycle_environment returns **installable** errata. Missing advisory IDs or missing collection results must be reviewed. An advisory no longer installable is **not proof** that it was applied. For verified applied advisories integrate the Satellite **Host - Applied Errata** report or correlate updated RPM versions with advisory package NEVRAs.

The comparison does not claim individual patch-job success/failure, because that requires Controller `job_host_summaries` from the specific patching workflow node. Query those separately with an AAP API credential if required.

The `/tmp` CSV lives only in the reporting execution environment. The job output prints the CSV for initial testing; deliver it to durable storage or email for production. Some hosts might be temporarily unavailable or have stale Satellite information immediately after patching. In such cases status is `Unavailable`, never zero.
