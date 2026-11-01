# wit.stalwart

An Ansible role that installs and configures the Stalwart Mail Server on a Linux
host. It installs Stalwart with the vendor installer, manages DKIM key material,
configures either file-based TLS or Stalwart ACME settings, optionally adds a
Piler SMTP relay rule, and enables the Stalwart systemd service.

The role does not configure DNS records, mail users, mailbox data, Piler itself,
or ESET/antivirus integration. It includes `wit.dnstools` for a host-IP check
unless that check is explicitly skipped.

## Requirements

- Ansible with the modules used by the role, including `apt`/`package`,
  `blockinfile`, `command`, `copy`, `file`, `get_url`, `include_role`,
  `replace`, `service`, `slurp`, `stat`, `systemd`, and `template`.
- A Linux target with `curl` and `ca-certificates` package support through the
  Ansible `package` module.
- Root privileges for installation, `/opt/stalwart`, `/etc`, DKIM keys,
  systemd, and TLS private-key operations.
- The `wit.dnstools` role from the parent repository unless
  `common_skip_dns_check: true` is set.
- Existing certificate files when file-based TLS is enabled.
- External inventory variables for DKIM generation: `dkim_domains` and
  `dkim_private_key_path`.

The role metadata declares no dependencies even though the normal entry point
includes `wit.dnstools`.

## Basic usage

```yaml
- name: Install Stalwart
  hosts: mail_servers
  become: true
  roles:
    - wit.stalwart
```

A minimal inventory configuration must provide a hostname and DKIM inputs when
using the default DKIM setting:

```yaml
common_skip_dns_check: true
hostname: "mail.example.com"
dkim_domains:
  - "example.com"
dkim_private_key_path: "/opt/stalwart/etc/dkim/s2025.private"
```

Store DKIM private/public material and other sensitive mail configuration in
Ansible Vault. The role's first DKIM-generation run writes private key material
to a host vault file and intentionally fails so that the vault can be encrypted
before rerunning.

## Task flow

`tasks/main.yml` performs these operations in order:

1. Include `wit.dnstools`'s `checkhostip` task unless
   `common_skip_dns_check | default(false) | bool` is true.
2. Read the installed Stalwart version into
   `stalwart_installed_version_number`.
3. Include `dkim.yml` when the installed version is below v0.16.
4. Include `install.yml`.
5. Include `update.yml` when `stalwart_update_enable | bool`. The update
   tasks in turn include `migrate_v016.yml` for a v0.16 target and
   `migrate_v1.yml` for a v1 target.
6. Include `tls.yml` when the installed version is below v0.16.
7. Include `piler.yml` when the installed version is below v0.16.
8. Include `logging.yml`.
9. Include `service.yml`.

On v0.16 and later, settings live in the data store instead of
`config.toml`, so the file-based DKIM, TLS/ACME and Piler tasks are
skipped; those objects are managed through the WebUI/API and carried
across by the migration tooling.

The role's tasks run on the managed host unless a task explicitly delegates to
localhost. DKIM vault-file creation and updates are delegated to `localhost`.

## Variables

Defaults are defined in `defaults/main.yml`; `vars/main.yml` contains no
variables. Parent `host_vars` and `group_vars` normally supply overrides and
undefined inputs.

### Installation and service

| Variable | Default | Description |
| --- | --- | --- |
| `stalwart_install_dir` | `/opt/stalwart` | Stalwart installation and configuration directory. |
| `stalwart_with_fdb` | `false` | Pass `--fdb` to the vendor installer. |
| `stalwart_service_name` | `stalwart` | Systemd service name. |
| `stalwart_service_user` | `stalwart` | Owner of service TLS/DKIM directories and keys. |
| `stalwart_service_group` | `stalwart` | Group of service TLS/DKIM directories and keys. |

The installer downloads `https://get.stalw.art/install.sh` to
`/usr/local/src/stalwart-install.sh` mode `0755`. It installs `curl` and
`ca-certificates`, creates the install directory mode `0755`, and runs the
installer only when neither `<stalwart_install_dir>/etc/config.toml` nor
`config.json` exists (v0.16+ runs on `config.json`).

The installer output is written to `<stalwart_install_dir>/install.log`, whose
mode is set to `0640`. The role parses the generated administrator password
from the output/log and displays it in Ansible output when installation occurs.
Protect logs and disable or review output handling in sensitive environments.

The installer also creates/ensures these directories mode `0755`:

- `<stalwart_install_dir>/etc`
- `<stalwart_install_dir>/logs`
- `<stalwart_install_dir>/data`

The service task enables and starts `stalwart_service_name` with systemd and
reloads the systemd daemon when the service unit exists.

### TLS and ACME

| Variable | Default | Description |
| --- | --- | --- |
| `stalwart_tls_enable` | `true` | Enable TLS configuration path. |
| `stalwart_tls_cert_name` | `default` | Stalwart certificate table name and marker suffix. |
| `stalwart_tls_cert_file` | `/etc/letsencrypt/live/{{ inventory_hostname }}/fullchain.pem` | Certificate file for file-based TLS. |
| `stalwart_tls_key_file` | `/etc/letsencrypt/live/{{ inventory_hostname }}/privkey.pem` | Private key file for file-based TLS. |
| `stalwart_tls_subjects` | `[]` | Optional certificate subjects list. |
| `stalwart_tls_key_copy_enable` | `true` | Copy the private key into the Stalwart installation directory. |
| `stalwart_tls_key_copy_dest_dir` | `{{ stalwart_install_dir }}/etc/tls` | Service-owned key directory. |
| `stalwart_tls_key_copy_dest_file` | `{{ stalwart_tls_key_copy_dest_dir }}/{{ inventory_hostname }}.key` | Copied private-key path. |
| `stalwart_acme_enable` | `false` | Use an ACME configuration block instead of file-based certificate configuration. |
| `stalwart_acme_provider` | `letsencrypt` | ACME provider table name. |
| `stalwart_acme_directory` | Let’s Encrypt production directory | ACME directory URL. |
| `stalwart_acme_challenge` | `tls-alpn-01` | ACME challenge method. |
| `stalwart_acme_contact` | `postmaster@{{ inventory_hostname }}` | Contact list rendered into ACME config. |
| `stalwart_acme_domains` | `{{ inventory_hostname }}` | Domain list rendered into ACME config. |
| `stalwart_acme_cache_dir` | `{{ stalwart_install_dir }}/etc/acme` | ACME cache path. |
| `stalwart_acme_renew_before` | `30d` | Renewal threshold rendered into config. |

When TLS is enabled and ACME is disabled, the role requires both configured
certificate and key files to exist. It can copy the private key to the service
path as root-owned-by-service mode `0640`; the destination directory is mode
`0750`. It then writes a managed certificate block to
`<stalwart_install_dir>/etc/config.toml` with mode `0644`.

When ACME is enabled, the file-based certificate checks and key copy are
skipped. The role removes older managed/flattened Let’s Encrypt configuration,
adds an ACME block to `config.toml`, validates that the selected ACME table does
not occur more than once, and flushes the restart handler.

Do not enable both file-based certificate configuration and ACME for the same
certificate behavior without reviewing the resulting conditions. The ACME path
is selected by `stalwart_acme_enable`, while the certificate block is selected
by `stalwart_tls_enable` and `not stalwart_acme_enable`.

### DKIM

| Variable | Default | Description |
| --- | --- | --- |
| `dkim_generate_enable` | `true` | Enable DKIM directory/key management. |
| `dkim_domains` | Not defined | Domains looped over when writing vault variables. |
| `dkim_private_key_path` | Not defined | 2048-bit RSA private-key path. |
| `dkim_selector` | Not defined | Used by parent inventory/DNS configuration; not read by this role's DKIM task. |

When enabled, the role:

1. Creates `<stalwart_install_dir>/etc/dkim` owned by the Stalwart service user
   and group, mode `0750`.
2. Generates a 2048-bit RSA key with `openssl genrsa` when the configured key
   does not exist.
3. Sets the key owner/group to the service user/group and mode `0600`.
4. Reads the new private key and derives a PEM public-key payload.
5. Creates `host_vars/<inventory_hostname>/vault.yml` on localhost mode `0600`.
6. Appends private and public DKIM variables for every `dkim_domains` item to
   that file.
7. Fails deliberately with instructions to encrypt the vault and rerun.

The vault update happens only when the key did not exist before the run. The
role does not use `dkim_selector` or `dkim_public_key_var_map` itself; parent
inventory can use those values when publishing DNS records.

### Piler relay

| Variable | Default | Description |
| --- | --- | --- |
| `stalwart_piler_relay_enable` | `false` | Add or remove the managed Piler relay block. |
| `stalwart_piler_relay_host` | `localhost` | SMTP relay host. |
| `stalwart_piler_relay_port` | `2525` | SMTP relay port. |
| `stalwart_piler_relay_domain` | `archive.local` | Recipient domain that triggers relay. |

The Piler task always runs, even when relay management is disabled. It first
removes duplicate/legacy managed blocks, malformed relay headers, existing
matching relay rules, and old `piler-archive` tables/keys. It then uses
`blockinfile` to add or remove the managed block in
`<stalwart_install_dir>/etc/config.toml`.

When enabled, it adds:

```toml
[remote."piler-archive"]
address = "localhost"
port = 2525
protocol = "smtp"

[[session.rcpt.relay.rule]]
if = "rcpt_domain = 'archive.local'"
then = "relay"
```

The file operation uses mode `0644` and creates a backup. The task validates
that duplicate relay tables/flattened rules were not left behind when enabled.
It notifies the `restart stalwart` handler when the block changes.

The role does not deploy Piler. A Sieve rule or equivalent Stalwart mail rule
must direct copies to the relay domain; that configuration is outside this
role.

### Updates and migrations

|| Variable | Default | Description |
| --- | --- | --- |
| `stalwart_update_enable` | `false` | Include `update.yml`. |
| `stalwart_update_version` | `""` | Target version for update/migration. |
| `stalwart_update_backup_data` | `false` | Archive the data directory before a binary swap. |
| `stalwart_update_download_url` | `stalwartlabs/stalwart` release asset | Download URL for the target binary. |

`update.yml` swaps the binary only within a release line (0.x before
v0.16, 0.16.x, 1.x). Crossing into v0.16 delegates to `migrate_v016.yml`
(dump/convert settings, gated recovery-mode switchover). Crossing into
v1 delegates to `migrate_v1.yml`.

#### v0.16.27 to v1 migration

|| Variable | Default | Description |
| --- | --- | --- |
| `stalwart_migrate_v1_tool_version` | `1.0.4` | stalwart-migrate release to install. |
| `stalwart_migrate_v1_state_dir` | `{{ stalwart_migrate_dir }}/v1` | State directory (answers, progress, reports). |
| `stalwart_migrate_v1_target_dir` | `{{ stalwart_install_dir }}/data-v1` | New, empty v1 RocksDB store. |
| `stalwart_migrate_v1_target_config_file` | `{{ stalwart_install_dir }}/etc/config-v1.json` | v1 bootstrap config, installed as `config.json` at switchover. |
| `stalwart_migrate_v1_target_store` | RocksDb at `stalwart_migrate_v1_target_dir` | Target store definition (change for PostgreSQL/MySQL targets). |
| `stalwart_migrate_v1_rate_limit` | `""` | Optional `--max-ops-per-sec` for incremental runs. |
| `stalwart_migrate_v1_run_timeout` | `7200` | Async timeout (seconds) for migration runs. |
| `stalwart_migrate_v1_verify_full` | `false` | Run `verify --full` before starting v1. |
| `stalwart_migrate_v1_switchover_enable` | `false` | Downtime gate: stops v0.16, runs the final copy, swaps binary/config, starts v1. |
| `stalwart_migrate_v1_query_objects` | DkimSignature, PublicKey, AcmeProvider, Certificate, MtaRoute, Domain | Object types dumped via `stalwart-cli query` before and after switchover and compared by count. |
| `stalwart_migrate_v1_get_objects` | MtaStageRcpt | Singleton objects fetched via `stalwart-cli get` before and after switchover. |
| `stalwart_migrate_v1_verify_markers` | DKIM/ACME/Piler-derived strings | Strings that must survive in the post-migration snapshot. |

The migration is a copy: `stalwart-migrate` reads the v0.16 store
read-only and writes a new v1 store. Sequence:

1. Set `stalwart_update_version` to the v1 release and run the playbook.
   It installs `stalwart-migrate`, writes the v1 target config and stops
   while `answers.toml` is missing.
2. Run the interactive step once on the host as root (read-only, no
   downtime): `stalwart-migrate prepare --source
   /opt/stalwart/etc/config.json --state /opt/stalwart/migration/v1`.
3. Re-run the playbook for incremental `run` passes; repeat as often as
   needed while v0.16 keeps serving mail.
4. For the maintenance window set
   `stalwart_migrate_v1_switchover_enable: true`. The switchover takes a
   settings snapshot, stops v0.16, runs `run --final`, installs the v1
   binary and `config.json`, starts v1 and compares the snapshot so
   DKIM, ACME and Piler objects are proven present. It fails before the
   service stops when the `stalwart_admin_password` credentials are
   rejected.

Rollback: the v0.16 store is never modified, so before v1 serves users
a revert is binary/config swap-back plus restart; after v1 has served,
`stalwart-migrate rollback` rebuilds a v0.16 store from the same state
directory. Keep `stalwart_migrate_v1_state_dir` until v0.16 is retired.

## Tags, handlers, and execution

The role defines no task tags. The functional handler is `restart stalwart`,
which restarts `stalwart_service_name` with systemd and privilege escalation.
TLS and Piler configuration changes notify it. The TLS task also flushes
handlers after ACME processing.

Most tasks execute on the managed host. Only DKIM vault file creation and
updates explicitly delegate to `localhost`; the included `wit.dnstools` task
may delegate according to its own implementation.

## Idempotency and side effects

- Installation uses `config.toml` as its `creates` marker.
- DKIM key generation uses the private-key path as its `creates` marker.
- TLS and ACME configuration use `blockinfile`/`replace` cleanup before writing
  managed blocks.
- Piler configuration removes old matching forms before writing one managed
  block.
- File copies use backups for TLS keys and configuration blocks.
- Disabling TLS, ACME, DKIM, or Piler does not generally remove all previously
  created files or settings; Piler explicitly removes its managed relay block
  when disabled.
- The first DKIM generation run intentionally fails after writing vault content.
- The installer log and displayed initial admin password are sensitive side
  effects that require operational protection.

## Testing and limitations

The Molecule scenario uses a privileged Docker Ubuntu 22.04 image, skips the DNS
check, and defaults to role name `wit.ansible-tpl` rather than `wit.stalwart`.
Its verifier only prints a message and asserts true; it does not test Stalwart,
DKIM, TLS, ACME, or Piler behavior.

The role metadata describes only Ubuntu 20.10 and the description is a template
placeholder. The actual tasks use generic package/systemd modules but no
complete operating-system compatibility matrix is implemented.

The role has no automatic DNS publishing, ACME account provisioning beyond the
Stalwart config block, Piler installation, mailbox provisioning, or password
reset functionality. Review the vendor installer and existing config before
using it on a production mail host.

## Safe validation

These checks do not execute an Ansible playbook:

```text
yamllint .
ansible-lint .
```

The Makefile's `lint` target runs those commands. For documentation-only work,
parse fenced YAML examples, inspect the role repository diff, and report
pre-existing lint failures separately.
