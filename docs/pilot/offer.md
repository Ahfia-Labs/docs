# AHFIA agency pilot

**Draft for discussion.** This offer is intended for agency owners who use Close and want a clearer view of sales activity, cash and team performance.

## What the pilot includes

The pilot agency gets AHFIA at no charge for **[pilot length to confirm]**. The owner can connect AHFIA to Claude using OAuth and try read-only questions about the agency's scorecard, cash, calls and lead activity. The pilot covers one agency connection; additional scope is to confirm.

## What we ask in return

- Connect the agency through OAuth and use the connector with real workflows.
- Join a 15-minute feedback conversation each week during the pilot.
- Give permission for AHFIA to use anonymized numbers from the pilot in its parity evaluation, which compares answers with the agency's source records. No names or identifying details should be included.

Confirm the exact pilot term and the anonymization approach with the agency before starting.

## Setup in under 10 minutes

1. An owner signs in to AHFIA and confirms the correct agency.
2. In Claude, open **Settings > Connectors > Add custom connector**.
3. Enter `https://app.ahfia.com/api/mcp`; leave advanced settings empty.
4. Select **Connect**, sign in to AHFIA, choose the agency, and approve.
5. Ask a sample question such as “Show me our scorecard for the last seven days.”

Allow a few minutes for sign-in and agency selection. Actual setup time depends on account access and whether AHFIA has finished syncing data.

## Data and privacy

- **Read-only:** The connector provides ten read-only tools. It cannot edit or delete AHFIA or Close records.
- **Agency and member access:** The authorization is for the agency the owner selects. Members see only their own rows; agency-level views depend on the person's AHFIA role.
- **Revocation:** Disconnect AHFIA under Claude's **Settings > Connected apps**, or revoke the connected app in AHFIA settings. Access ends when authorization is revoked.
- **Audit log:** AHFIA records connector activity for security and troubleshooting. **Confirm the exact audit fields, retention period, and whether prompts or returned data are recorded before offering this pilot.**
- **Anonymized parity evaluation:** Use only data that has been de-identified. Confirm what is retained, who can access it, and the retention period before collecting evaluation data.

## To confirm before inviting an agency

- Pilot length and start/end dates.
- Whether the free pilot covers one agency and which AHFIA plan/features it includes.
- Audit-log fields and retention.
- Anonymization method, access controls, and retention for parity-evaluation data.
- Named contact for weekly feedback and the exact setup/sign-in requirements.
