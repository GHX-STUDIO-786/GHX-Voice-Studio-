# GHX VOICE STUDIO

**GHX Studio** — AI voice cloning studio with the Kaggle runtime edition.

## Kaggle edition

The Kaggle notebook is maintained as `GHX_VOICE_STUDIO_KAGGLE.ipynb`. Select a GPU accelerator and enable Internet in Kaggle, then run its three cells in order:

1. Verify your registered Gmail against the GHX Cloudflare access service.
2. Install the runtime dependencies and verify CUDA.
3. Launch the Gradio studio.

## Access control

The Kaggle edition uses the existing GHX Cloudflare Worker:

- Service: `ghx-voice-studio-server`
- Public access route: `POST /api/access`
- Request JSON: `{"email":"registered@gmail.com"}`
- Success response: `{"status":"ok","plan":"…","expires":"…"}`

The Worker checks the existing D1 client records, active status, expiry, and global access switch. Existing D1 data and admin accounts are retained. The Kaggle notebook does not use Google Sheets, Apps Script, a shared secret, or an access code.

## Session controls

- Idle auto-disconnect: 10 minutes without activity.
- Maximum session duration: 120 minutes, including active generation.
- Manual Disconnect button is available in the studio.

The maximum-duration watchdog is enforced even while a generation callback is running. The session clock starts when the Gradio app is ready, so model loading time does not consume the user's active session.

## Repository safety

- `main` remains the original Colab version.
- `backup-original-working-2026-12-01` is the untouched backup snapshot.
- `cloudflare-kaggle-migration-2026-12-01` is the migration work branch.

Do not put Worker secrets, admin passwords, setup tokens, or customer data in this repository.
