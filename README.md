# GHX VOICE STUDIO

**GHX Studio** — AI voice cloning studio.

## Migration branch

This branch prepares the Kaggle edition for the existing GHX Cloudflare access backend. The updated notebook artifact is supplied separately as `GHX_VOICE_STUDIO_KAGGLE.ipynb`; it should be committed to this branch after the notebook artifact is reviewed and downloaded.

## Cloudflare access contract

- Existing Worker: `ghx-voice-studio-server`
- Public route: `POST /api/access`
- JSON request: `{"email":"registered@gmail.com"}`
- The Worker checks the existing D1 client record, active state, expiry, and global access switch.

The Kaggle notebook no longer uses Google Sheets, Apps Script, an Apps Script secret, or an access code. Existing D1 clients/admins and the Worker are not modified by this notebook-side migration.

## Session safeguards

- Idle timeout: 10 minutes when no generation is running.
- Hard session cap: 120 minutes, including active generation.
- Session timer begins when the Gradio app is ready; model startup time is excluded.
- Manual Disconnect remains available.

## Branch safety

- `main`: original Colab version, untouched.
- `backup-original-working-2026-12-01`: backup snapshot of the original working repository.
- `cloudflare-kaggle-migration-2026-12-01`: Cloudflare/Kaggle migration branch.

Never commit Worker secrets, admin passwords, setup tokens, or customer data.
