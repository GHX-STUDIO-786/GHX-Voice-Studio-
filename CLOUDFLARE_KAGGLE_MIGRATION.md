# GHX Voice Studio — Cloudflare/Kaggle migration notes

## Verified existing backend contract

The deployed Worker `ghx-voice-studio-server` exposes `POST /api/access`. It accepts JSON containing an email address and returns one of these statuses:

- `ok`: client exists, is active, has not expired, and global access is enabled.
- `expired`: client expiry has passed.
- `off`: global access is switched OFF.
- `denied`: no active matching client.

The existing D1 schema includes `clients`, `admins`, `sessions`, `settings`, and `audit_logs`. No schema migration is required for this Kaggle client integration.

## Kaggle client behavior

The notebook should POST only the normalized registered email to:

`https://ghx-voice-studio-server.autoflow-ghx.workers.dev/api/access`

It must not call Google Apps Script or include an Apps Script secret/access code. The public access endpoint does not expose the client list.

## Timer corrections

The runtime watchdog must:
1. Start the session clock only when the Gradio app is ready to launch.
2. Check the 120-minute hard cap on every watchdog cycle, even while generation is busy.
3. Apply the 10-minute idle timeout only when no generation callback is running.
4. Keep manual Disconnect available.

## Data safety

No D1 records, users, admin accounts, Worker secrets, or unrelated Cloudflare services are changed by this notebook migration.
