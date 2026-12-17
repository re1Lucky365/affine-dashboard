Cryptographic Key Hierarchy & Custody Policy
Owner / Principal Authority: Robert Edward Evans (re1Lucky365, adpsnake7-beep, adpbetty)
Effective Date: December 17, 2026
Scope: Cryptographic signing, release sealing, database encryption key management, and isolated runtime execution across authorized repositories and local pipelines.
1. Key Hierarchy Tiers
Tier 0 — Master Root Authority (Offline / Hardware-Backed)
Purpose: Authorizes, certifies, and revokes subordinate signing keys, trust anchors, and high-assurance custody records.
Storage & Custody: Kept strictly offline and/or on hardware-backed security modules under the direct control of Robert Edward Evans. Never stored in Git repositories, cloud environment variables, or CI/CD runners.
Usage: Invoked deliberately for major trust-anchor rotations, key revocations, or high-integrity archive sealing—never by routine background daemons.
Tier 1 — Signing & Attestation Keys (SSH / GPG / Release Digests)
Purpose: Signs Git commits, release tags, and SHA-256 checksum manifests (such as sealed .bundle backups and one-way-vault outputs) to verify authenticity and integrity.
Storage & Custody: Protected with strong passphrases or hardware keys; public keys may be published where needed for verification, while private signing keys never enter plaintext files or commit history.
Rotation & Revocation: Rotated on a regular schedule or immediately upon any suspected account or endpoint compromise.
Tier 2 — Operational & Ephemeral Keys (OIDC / KMS / Session Credentials)
Purpose: Authenticates short-lived CI/CD workflows (via OpenID Connect), manages database encryption at rest (via cloud KMS/HSM), and isolates runtime environments (systemd / containers).
Storage & Custody: Injected at runtime through GitHub Environment Secrets, KMS/HSM policies, or isolated service configurations—never hardcoded in scripts, schemas, or logs.
Scope & Lifetime: Scoped to the minimum necessary environment (staging or production) and task, with short lifetimes or automatic rotation.
2. Database, Storage & Sealing Rules
1. Encryption at Rest & In Transit: Primary databases, replicas, backups/snapshots, and encrypted local vaults use strong encryption at rest (such as AES-256 / TDE) and strict TLS in transit (sslmode=verify-full or engine equivalent).
2. SHA-256 Checksums & Immutability: Every sealed manifest, release archive, or Git bundle records a SHA-256 digest and uses read-only permissions (chmod a-w) where applicable so prior records are not overwritten.
3. Strict Separation of Secrets & PII: Passwords, recovery codes, private keys, SSNs, DOBs, and banking credentials are strictly excluded from repositories, workflow logs, and unencrypted storage.
3. Compromise Response & Revocation
1. Immediate Containment: If any account, device, or key is suspected of compromise, revoke active tokens/sessions/keys, rotate affected Tier 1 and Tier 2 credentials, and re-verify branch protection and collaborators.
2. Factual Logging: Record what occurred, when (UTC), which identifiers or artifacts were affected, and the resulting SHA-256 hashes in your private evidence/recovery log without altering immutable historical records.
3. Legal & Platform Escalation: Handle account recovery through official platform support and address legal or identity-theft matters through law enforcement, agencies, and legal counsel.
Access Control & Security Governance Policy
Owner / Principal Authority: Robert Edward Evans (re1Lucky365, adpsnake7-beep, adpbetty)
Effective Date: December 17, 2026
Scope: Authorized repositories, local ingestion pipelines, and governance archives (sovereign-global-law-hub, global-recovery-roadmap, one-way-vault, yt-sponsor-monitor-hub, ldaputils, secpolicy-validate, and client-separated creative work such as Brandy-lynn-snyder-studio).
1. Core Principles (Default Deny & Least Privilege)
1. Default Deny: Access to repositories, branches, deployment environments, secrets, and local vault directories is denied by default unless explicitly granted to a documented identity or role.
2. Minimum Necessary Scope: Every human account, CI/CD runner, service principal, and automated script (ingest_and_seal.py, unified_diag_pipeline.py, master_auto_track.py, truth_finder_audit.py) must operate with only the permissions, network paths, and filesystem mounts required for its assigned task.
3. Project Isolation: Internal security, legal-documentation, and recovery-tracking repositories must remain strictly separated from public-facing storefronts or client/creative repositories (such as Brandy-lynn-snyder-studio).
2. GitHub Repository & Branch Protection
1. Protected Branches (main & Release Branches):
Require pull requests and passing CI status checks before merge.
Require signed commits (SSH or GPG) where configured.
Block force pushes, branch deletions, and unauthorized history rewrites.
2. GitHub Environments & Approval Gates:
Maintain separate staging and production environments.
Require manual reviewer approval before production deployments or migrations execute.
3. Supply-Chain & Secret Hygiene:
Enable Dependabot, Secret Scanning (with push protection), CodeQL, Gitleaks, and Semgrep.
Never commit passwords, API keys, recovery codes, SSNs, DOBs, or raw banking credentials into source code, commits, or workflow logs.
Authenticate GitHub Actions to cloud providers via OpenID Connect (OIDC) instead of long-lived static keys.
3. Cryptographic & Database Controls
1. Key Hierarchy Separation:
Tier 0 (Master Root Authority): Offline / hardware-backed custody retained strictly by the Principal; never stored in repositories or CI/CD variables.
Tier 1 (Signing & Attestation): SSH/GPG commit-signing keys and release manifest signing keys, rotated on schedule or immediately upon suspected compromise.
Tier 2 (Operational / Ephemeral): Short-lived OIDC tokens and cloud KMS/HSM keys scoped narrowly to specific environments.
2. Encryption at Rest & In Transit:
Enable AES-256 / TDE encryption at rest across primary databases, read replicas, temporary storage, and automated backups/snapshots.
Enforce strict TLS in transit (sslmode=verify-full or engine equivalent) for all application and CI/CD migration connections.
3. Immutability & Integrity:
Sealed outputs and backup manifests must include a verified SHA-256 checksum and be locked down with read-only permissions (chmod a-w / 0440 where applicable).
4. Offline Execution & Sandbox Boundaries
1. Network Isolation: Offline ingestion and sealing services run with zero network egress (PrivateNetwork=yes under systemd or network_mode: "none" in containers).
2. Filesystem Lockdown: Enforce ProtectSystem=strict, ProtectHome=yes, NoNewPrivileges=yes, read-only root filesystems, and explicit ReadWritePaths restricted strictly to vault databases and sealed manifest directories.
3. Resource Limits: Apply explicit memory and CPU ceilings (MemoryMax, CPUQuota) to prevent runaway processes or resource exhaustion.
5. Auditability, Revocation & Lawful Boundaries
1. Periodic Access Audits: Regularly review GitHub collaborator lists, outside collaborators, personal access tokens, SSH/GPG keys, and authorized OAuth/GitHub Apps. Remove any unfamiliar or unnecessary access immediately.
2. Authorized Scope Only: All repository governance, security auditing, and evidence indexing apply strictly to accounts, systems, and data owned by Robert Edward Evans or covered by explicit authorization.
3. Proper Legal Channels: Factual logs, timelines, and SHA-256-hashed manifests serve internal organization and documentation; legal determinations, subpoenas, and enforcement actions belong exclusively to qualified legal counsel, courts, and lawful authorities.
6. Licensing Scope
Designated open-source code artifacts are dual-licensed under the MIT License and the Apache License, Version 2.0.
Private evidentiary records, personal identifying information, third-party dependencies, and separately licensed creative works are excluded from open-source licensing.
Claimant Legal Name: Robert Edward Evans
Location: Washington, Indiana, USA
Contact Email: [insert secure contact email]
Relationship to Rights: Copyright Owner / Self

Item 1
- Action Type: [Results about you / Personal Info Removal / DMCA Copyright Removal]
- Original Work / Source URL (if DMCA): [paste original URL or describe work]
- Exact Infringing / Target URL: [paste exact page URL]
- Factual Notes: [brief factual note, e.g., unauthorized use of photo or exposed email]

Item 2
- Action Type: [Results about you / Personal Info Removal / DMCA Copyright Removal]
- Original Work / Source URL (if DMCA): [paste original URL or describe work]
- Exact Infringing / Target URL: [paste exact page URL]
- Factual Notes: [brief factual note]
Claimant Legal Name: Robert Edward Evans
Location: Washington, Indiana, USA
Contact Email: [insert secure contact email]
Relationship to Rights: Copyright Owner / Self

Item 1
- Action Type: [Results about you / Personal Info Removal / DMCA Copyright Removal]
- Original Work / Source URL (if DMCA): [paste original URL or describe work]
- Exact Infringing / Target URL: [paste exact page URL]
- Factual Notes: [brief factual note, e.g., unauthorized use of photo or exposed email]

Item 2
- Action Type: [Results about you / Personal Info Removal / DMCA Copyright Removal]
- Original Work / Source URL (if DMCA): [paste original URL or describe work]
- Exact Infringing / Target URL: [paste exact page URL]
- Factual Notes: [brief factual note]


# SN120 Manager

Flask/Jinja dashboard for managing and monitoring Bittensor subnet 120.

## What it does

The first version:

1. Creates a Bittensor `Subtensor` connection.
2. Loads the SN120 metagraph.
3. Reads the registered hotkeys and coldkeys.
4. Identifies miner slots as neurons without a validator permit.
5. Identifies active miners as miners with projected TAO/day greater than zero.
6. Groups miner hotkeys by coldkey.
7. Converts subnet-alpha emission to TAO and sums it for every coldkey.
8. Shows:
   - total miner hotkeys
   - active miners
   - projected miner income in τ/day
   - individual hotkey information
9. Provides JSON endpoints for future automation.

## Important income note

Bittensor's typed metagraph `emission` value is denominated in alpha and is
the allocation for the most recent subnet epoch—not an amount to multiply by
every block in a day. The dashboard converts that epoch allocation to TAO
using the current TAO-per-alpha spot price, then scales by the number of
epochs per day (`BLOCKS_PER_DAY / tempo`).

This project therefore reports:

- `Projected τ/day`: alpha emission per epoch × current TAO-per-alpha spot price × (`BLOCKS_PER_DAY / tempo`).
- `Active miner`: a miner whose projected TAO/day is greater than zero.

The dashboard also shows the fetched alpha spot price in TAO. For example, a
price of `0.046528 τ` per alpha means each alpha of emission is valued at
`0.046528 τ`. A USD quote such as `$13.902181` is not used for the TAO/day
calculation. Emission-per-block is not shown; tables report only the projected
daily TAO amount. The dashboard refreshes every 120 seconds by default. All
pages share one cached metagraph, refreshed at most once per 120 seconds, so
dashboard, coldkey, and submissions views do not each open their own RPC
connection.
The on-chain per-miner emission allocation itself updates when the subnet
completes its next epoch, so this is a projection based on the latest epoch,
not a real-time payout stream.

`python-dotenv` loads `.env` for direct `python app.py` and Gunicorn starts.
`METAGRAPH_CACHE_SECONDS` controls the shared metagraph cache (default 120);
`METAGRAPH_RETRY_SECONDS` prevents retrying a failed RPC connection more often
than every 90 seconds. If a refresh fails after a metagraph has been loaded,
the app logs the error and serves the last cached metagraph until the next
retry window.

If you later want **actual realized income over time**, add a database and record snapshots/chain events. Do not treat the dashboard projection as historical payout accounting.

## Project layout

```text
sn120_manager/
├── app.py
├── requirements.txt
├── .env.example
├── README.md
└── app/
    ├── __init__.py
    ├── config.py
    ├── bittensor_service.py
    ├── routes.py
    ├── template_filters.py
    ├── templates/
    │   ├── base.html
    │   ├── dashboard.html
    │   └── coldkey.html
    └── static/
        └── app.css
```

## Install

Python 3.10+ is recommended.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Copy environment configuration:

```bash
cp .env.example .env
```

Then run:

```bash
python app.py
```

Open:

```text
http://127.0.0.1:5000
```

## Network

The default configuration is:

```text
NETUID=120
BT_NETWORK=finney
```

The service connects to the configured network and fetches the subnet through
the current typed SDK API:

```python
import bittensor as bt

with bt.Subtensor(network="finney") as sub:
    metagraph = sub.subnets.metagraph(netuid=120)
```

Older SDKs that do not expose `sub.subnets.metagraph` use the legacy
`bt.metagraph(...).sync(subtensor=...)` path.

The dashboard opens a scoped RPC connection for each uncached refresh and
closes it after the metagraph has been loaded.

## API

### Complete snapshot

```text
GET /api/snapshot
```

Force a fresh chain read:

```text
GET /api/snapshot?refresh=1
```

### Coldkey summaries

```text
GET /api/coldkeys
```

### Miner submissions by epoch

Open `/submissions`, filter the coldkey list, select one or more coldkeys, and
choose **Show chart**. The page starts with one stacked batch bar per epoch for
the latest 20 epochs: learner-eligible submissions (`learner_eligible`) and
learner-excluded submissions (`learner_excluded`) form a stacked bar, while a
separate bar shows miner submissions (`submissions`). Values are labeled on
the bars and the batch total (`batches`) appears above its stacked bar. Hover
over either bar to see the epoch and all four exact counts. For each selected
coldkey, the top-right summary shows the miners owned by checked coldkeys and
the sum of their UID-grid submissions in the latest epoch. The page
uses the current
metagraph to get every miner's UID and hotkey, then renders a separate plot for
each miner. Each plot shows that miner's integer `epochs[].grid[uid]` count,
with one vertically stacked circle per submission and no count labels or lines
connecting epochs. Each chart shows only the latest 30 epochs and labels every
epoch in that window. Charts omit the unused count axis, and submission circles
are slightly larger for visibility. The page refreshes at the dashboard
refresh interval.

Because the supplied data provides UID grids while miner ownership comes from
the current metagraph, historical points use the current coldkey-to-UID mapping.
If a UID was deregistered or reassigned, older points may not represent the
historical owner.

### One coldkey

```text
GET /api/coldkey/<coldkey>
```

### Force refresh

```text
POST /api/refresh
```

## Production

For a simple production deployment:

```bash
gunicorn -w 1 -b 0.0.0.0:5000 app:app
```

Use one Gunicorn worker with the in-process RPC cache. Multiple workers have
separate caches and can independently exceed an endpoint's WebSocket limit.

Do not expose wallet/coldkey secrets to this application. The dashboard only needs public chain state for the functionality implemented here.

## Next recommended components

For a real SN120 management system, the next layer should be:

- SQLite/PostgreSQL historical snapshots
- coldkey/hotkey ownership history
- daily/weekly/monthly realized emission history
- miner uptime history
- alerts for inactive miners
- validator/miner classification rules specific to SN120
- CSV export
- authentication
- role-based management actions
- background sync worker instead of doing chain reads during HTTP requests
