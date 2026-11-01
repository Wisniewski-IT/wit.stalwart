# wit.stalwart: AI implementation guide

This file is operational guidance for AI agents modifying the role. The task
files are the source of truth. Read them before changing behavior or claiming
support. Do not infer Stalwart configuration semantics from the old README or
from vendor documentation alone.

## Role boundary

The role manages a Stalwart Mail Server installation on a target host. It:

- Includes the parent repository's `wit.dnstools` host-IP check.
- Installs Stalwart with `https://get.stalw.art/install.sh`.
- Generates a DKIM key and writes key data to a host vault on first generation.
- Configures file-based TLS or a Stalwart ACME block.
- Optionally adds a Piler SMTP relay rule to `config.toml`.
- Enables and starts a systemd service.

It does not publish DNS records, install Piler, provision mailboxes, configure
Sieve rules, reset the admin password, or manage ACME accounts outside the
Stalwart configuration block.

## Source-of-truth map

| Behavior | Source |
| --- | --- |
| Entry point and task order | `tasks/main.yml` |
| Stalwart installer | `tasks/install.yml` |
| Binary update and migration routing | `tasks/update.yml` |
| v0.15 -> v0.16 migration | `tasks/migrate_v016.yml` |
| v0.16.27 -> v1 migration | `tasks/migrate_v1.yml` |
| DKIM generation and vault update | `tasks/dkim.yml` |
| TLS and ACME configuration | `tasks/tls.yml` |
| Piler relay configuration | `tasks/piler.yml` |
| Logging configuration | `tasks/logging.yml` |
| Service management | `tasks/service.yml` |
| Restart handler | `handlers/main.yml` |
| Role defaults | `defaults/main.yml` |
| Role metadata | `meta/main.yml` |
| Molecule setup and verification | `molecule/default/` |
| Parent usage and external variables | Parent `host_vars`, `group_vars`, and playbooks |
| Local modification rules | `.windsurfrules` |

There are no role-local files, plugins, filters, or lookup plugins. The only
functional handler is `restart stalwart`.

## Task graph and execution context

`tasks/main.yml` includes, in order:

1. `wit.dnstools` `checkhostip`, unless
   `common_skip_dns_check | default(false) | bool` is true.
2. Reads the installed binary version into
   `stalwart_installed_version_number`.
3. `dkim.yml` when the installed version is below v0.16.
4. `install.yml` unconditionally.
5. `update.yml` when `stalwart_update_enable | bool`. `update.yml`
   includes `migrate_v016.yml` for v0.16 targets and `migrate_v1.yml`
   for v1 targets, and otherwise performs a same-line binary swap.
6. `tls.yml` when the installed version is below v0.16.
7. `piler.yml` when the installed version is below v0.16.
8. `logging.yml` unconditionally.
9. `service.yml` unconditionally.

On v0.16 and later the DKIM, TLS/ACME and Piler file tasks are skipped
because settings live in the data store, not `config.toml`.

The normal tasks run on the target host. DKIM vault-file creation and
`blockinfile` updates are explicitly delegated to `localhost`. The imported DNS
check follows `wit.dnstools`'s delegation behavior.

There are no tags in the role. Configuration tasks notify the `restart stalwart`
handler; the TLS task flushes handlers after ACME processing.

## Defaults and required external variables

Defaults in `defaults/main.yml`:

| Variable | Default | Notes |
| --- | --- | --- |
| `stalwart_install_dir` | `/opt/stalwart` | Installation/config root. |
| `stalwart_with_fdb` | `false` | Adds `--fdb` to vendor installer. |
| `stalwart_service_name` | `stalwart` | Systemd unit name. |
| `stalwart_service_user` | `stalwart` | Owner for managed key directories/files. |
| `stalwart_service_group` | `stalwart` | Group for managed key directories/files. |
| `stalwart_tls_enable` | `true` | File-based TLS path gate. |
| `stalwart_tls_cert_name` | `default` | Certificate table name. |
| `stalwart_tls_cert_file` | `/etc/letsencrypt/live/{{ inventory_hostname }}/fullchain.pem` | File certificate path. |
| `stalwart_tls_key_file` | `/etc/letsencrypt/live/{{ inventory_hostname }}/privkey.pem` | File private-key path. |
| `stalwart_tls_subjects` | `[]` | Optional certificate subjects. |
| `stalwart_tls_key_copy_enable` | `true` | Copy key into service directory. |
| `stalwart_tls_key_copy_dest_dir` | `{{ stalwart_install_dir }}/etc/tls` | Destination directory. |
| `stalwart_tls_key_copy_dest_file` | `{{ stalwart_tls_key_copy_dest_dir }}/{{ inventory_hostname }}.key` | Destination private key. |
| `stalwart_acme_enable` | `false` | ACME block path gate. |
| `stalwart_acme_provider` | `letsencrypt` | ACME table/provider name. |
| `stalwart_acme_directory` | Let’s Encrypt production URL | ACME directory. |
| `stalwart_acme_challenge` | `tls-alpn-01` | Challenge name. |
| `stalwart_acme_contact` | `[postmaster@{{ inventory_hostname }}]` | Contact list. |
| `stalwart_acme_domains` | `[{{ inventory_hostname }}]` | Domain list. |
| `stalwart_acme_cache_dir` | `{{ stalwart_install_dir }}/etc/acme` | ACME cache. |
| `stalwart_acme_renew_before` | `30d` | Renewal threshold. |
| `dkim_generate_enable` | `true` | DKIM task gate. |
| `stalwart_piler_relay_enable` | `false` | Piler block state. |
| `stalwart_piler_relay_host` | `localhost` | Relay host. |
| `stalwart_piler_relay_port` | `2525` | Relay port. |
| `stalwart_piler_relay_domain` | `archive.local` | Recipient domain condition. |

Required but not defined by this role's defaults:

- `dkim_domains`: list used to write vault variables.
- `dkim_private_key_path`: DKIM private-key path.
- `hostname` and `hostip` for the included DNS check/parent play context.
- `common_skip_dns_check`: optional DNS-check bypass.

Parent inventory may also define `dkim_selector` and
`dkim_public_key_var_map` for DNS publication, but the local DKIM task does not
read those variables.

## Installation behavior

`install.yml`:

1. Installs `curl` and `ca-certificates` with the target's package manager.
2. Creates `stalwart_install_dir` mode `0755`.
3. Tests `<install_dir>/etc/config.toml` and `config.json` as install
   markers (v0.16+ runs on `config.json`).
4. Downloads `/usr/local/src/stalwart-install.sh` mode `0755` when absent.
5. Runs the script with the install directory and optional `--fdb`, capturing
   output to `<install_dir>/install.log`.
6. Sets the log mode to `0640`.
7. Extracts the initial admin password from stdout or the log and displays the
   login URL, username, and password when installation ran.
8. Ensures `etc`, `logs`, and `data` directories exist mode `0755`.
9. Reloads systemd if `/etc/systemd/system/<service_name>.service` exists.

The installer command uses `creates: <install_dir>/etc/config.toml` and is
additionally skipped when either marker file exists. The role does not remove
the installer, log, or installation.

## DKIM behavior and safety

When `dkim_generate_enable` is true, the task requires externally supplied
`dkim_private_key_path` and generally `dkim_domains`:

1. Create `<install_dir>/etc/dkim` service-owned mode `0750`.
2. Generate a 2048-bit RSA key with `openssl genrsa` if absent.
3. Set key ownership to service user/group and mode `0600`.
4. Read the newly generated private key and derive a base64 public-key payload.
5. Touch `{{ inventory_dir }}/host_vars/{{ inventory_hostname }}/vault.yml` on
   localhost mode `0600`.
6. Append private/public variables for every domain in `dkim_domains`.
7. Fail deliberately, instructing the operator to encrypt the vault and rerun.

The vault-writing path only runs when the key did not exist at the initial stat.
Do not remove the deliberate failure or expose the generated key in output.
The task itself does not publish DNS and does not read `dkim_selector`.

## TLS and ACME behavior

### File-based TLS

Runs when `stalwart_tls_enable` is true and `stalwart_acme_enable` is false.
It requires both `stalwart_tls_cert_file` and `stalwart_tls_key_file` to exist.
When key copying is enabled, it creates the service key directory mode `0750`,
copies the private key as service user/group mode `0640` with backup, and uses the
copy path in the config.

It manages a `certificate.<stalwart_tls_cert_name>` block in
`<install_dir>/etc/config.toml` with certificate path, private-key path,
`default = true`, and optional JSON-encoded subjects. Changes notify restart.

### ACME

Runs when `stalwart_acme_enable` is true. It skips file checks and key copying,
removes old managed/flattened Let’s Encrypt entries, writes an
`acme.<stalwart_acme_provider>` block containing directory, challenge, contact,
domains, cache, and renew-before values, then validates duplicate provider
sections. Changes notify restart and the task flushes handlers.

The role configures Stalwart's ACME settings; it does not provision an ACME
account or verify external DNS/TLS challenge prerequisites.

## Piler relay behavior

`piler.yml` always runs. Before writing state, it removes duplicate managed
blocks, malformed rule headers, orphan markers, matching relay rules, flattened
relay rules, and old `piler-archive` table/key forms.

`stalwart_piler_relay_enable: true` writes a mode `0644` managed block to
`<install_dir>/etc/config.toml`:

```toml
[remote."piler-archive"]
address = "<stalwart_piler_relay_host>"
port = <stalwart_piler_relay_port>
protocol = "smtp"

[[session.rcpt.relay.rule]]
if = "rcpt_domain = '<stalwart_piler_relay_domain>'"
then = "relay"
```

When false, the managed block is absent. The task backs up the file and notifies
`restart stalwart`. When enabled, it reads the resulting file and fails if it
detects duplicate relay tables or duplicate flattened relay conditions.

The role does not deploy Piler or create a Sieve rule that sends messages to the
relay domain.

## Update and migration behavior

`update.yml` reads the installed version (`stalwart_version_result`) and
routes on it:

- Same release line (0.x before v0.16, 0.16.x, 1.x) with a different
  target version: binary swap (backup, stop, unarchive, start, version
  assert). Suppressed while either migration switchover flag is set.
- Target >= v0.16 and < v1: `migrate_v016.yml` (settings dump/convert
  via the management API, then a gated downtime switchover replaying
  `export.json` in recovery mode; `stalwart_migrate_switchover_enable`).
- Target >= v1: `migrate_v1.yml`.

`migrate_v1.yml` wraps `stalwartlabs/stalwart-migrate`, which copies a
v0.16.27 store into a new, empty v1 store read-only on the source:

1. Asserts installed >= 0.16.27 and < 1.0.
2. Installs `xz-utils`, creates `stalwart_migrate_v1_state_dir`
   (root `0700`), installs `stalwart-migrate` to
   `<install_dir>/bin/stalwart-migrate`, and renders
   `stalwart_migrate_v1_target_store` (default RocksDB at
   `stalwart_migrate_v1_target_dir`) into
   `stalwart_migrate_v1_target_config_file`.
3. Fails while `answers.toml` is absent: `stalwart-migrate prepare` is
   interactive-only and is an operator step (read-only, no downtime).
   `prepare --non-interactive` then validates it on every run.
4. Runs incremental `stalwart-migrate run` asynchronously
   (`stalwart_migrate_v1_run_timeout`), with `--owner <uid>:<gid>` of
   the service user and optional `stalwart_migrate_v1_rate_limit`
   (`--max-ops-per-sec`), then shows `status` and `report --severity
   error`. Pre-stages the `stalwart_update_version` binary tarball in
   the state dir (stalwart tarballs hold the binary at top level; the
   migrate tarball needs `--strip-components=1`).
5. Switchover (`stalwart_migrate_v1_switchover_enable`): checks the
   admin credentials against the live API first
   (`stalwart-cli query Principal`, aborts before downtime), snapshots
   `stalwart_migrate_v1_query_objects` / `stalwart_migrate_v1_get_objects`, stops the service, backs up
   the binary and `etc`, runs `run --final --yes`, optionally
   `verify --full` (`stalwart_migrate_v1_verify_full`), installs the
   binary and `config.json`, starts v1, re-snapshots and asserts every
   `stalwart_migrate_v1_verify_markers` string found in the baseline is
   still present (DKIM selector/domains, ACME provider/domains,
   `piler-archive`, relay domain). Also prints the IMAPS certificate
   subject/issuer and bound sockets.

The v0.16 store is never modified; reverting before v1 serves users is
a binary/config swap-back. Afterwards `stalwart-migrate rollback` uses
the same state directory, which must be kept. `stalwart-migrate prepare`
cannot run non-interactively the first time — do not try to wrap it in
expect/script; leave it as the documented operator step.

## Service and handler behavior

`service.yml` enables and starts `stalwart_service_name` with systemd and
`daemon_reload: true`. The handler restarts the same unit when TLS or Piler
configuration changes.

## Idempotency and side effects

- Installation and DKIM generation use `creates` markers.
- TLS and Piler use block markers plus cleanup regexes to avoid duplicates.
- TLS key copies and configuration blocks can create backups.
- Piler disabled mode removes the managed block but also performs cleanup
  replacements against the existing Stalwart config.
- DKIM first generation writes plaintext key material to a vault file and then
  fails intentionally; the operator must encrypt and rerun.
- Installer output includes an initial administrator password and is stored in
  an install log with mode `0640`.
- Disabling TLS/ACME/DKIM does not provide a general rollback of old settings or
  generated key files.

## Testing and limitations

The Molecule scenario uses a privileged Docker Ubuntu 22.04 image, skips the DNS
check, and defaults to `role_name: wit.ansible-tpl` instead of `wit.stalwart`.
Its verifier only prints a message and asserts true; it does not test the
installer, DKIM, TLS, ACME, Piler, or systemd behavior.

The role metadata contains a template description and an old Ubuntu 20.10
platform entry. It does not establish a complete supported-OS matrix.

## Safe modification workflow

1. Read `tasks/main.yml` and the task file responsible for the feature.
2. Trace all variables to defaults, parent inventory, config-file edits, and
   handler notifications.
3. Preserve DKIM's vault-write-and-fail safety flow unless explicitly changing
   that workflow after security review.
4. Preserve TLS/ACME mutual conditions and Piler cleanup regexes.
5. Do not add DNS, Piler, mailbox, or licensing behavior based on README text;
   inspect the implementation and parent roles first.
6. Keep generated private keys, admin passwords, and TLS keys out of logs,
   examples, and unencrypted files.
7. Do not run an Ansible playbook or Molecule during documentation-only work.

## Known discrepancies

- No role dependency is declared even though `wit.dnstools` is included.
- `dkim_generate_enable` defaults true, but `dkim_domains` and
  `dkim_private_key_path` have no role defaults.
- The role metadata is template/obsolete compared with the actual installer and
  configuration tasks.
- Molecule converge/verifier fixtures do not exercise `wit.stalwart`.
- The README previously documented only ports, login hints, and Piler usage;
  it did not describe DKIM, TLS/ACME conditions, cleanup, or side effects.

## Safe verification

Use checks that do not execute an Ansible playbook:

```text
yamllint .
ansible-lint .
```

The Makefile's `lint` target runs those commands. Parse fenced YAML examples and
inspect the role repository diff for documentation-only changes.
