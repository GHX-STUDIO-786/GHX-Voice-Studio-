# GHX VOICE STUDIO

**GHX Studio** — AI voice cloning studio.

## Kaggle Edition

The Cloudflare-connected Kaggle notebook is available here:

- [GHX Voice Studio — Kaggle Edition](GHX_VOICE_STUDIO_KAGGLE.ipynb)

### Run on Kaggle

1. Open the notebook in Kaggle.
2. Set Accelerator to GPU (T4/P100) and turn Internet ON.
3. Run Step 1 to verify your registered Gmail with GHX Cloudflare Access.
4. Run Step 2 to install dependencies and verify GPU.
5. Run Step 3 to launch the studio.

## Access control

The Kaggle edition uses the existing GHX Cloudflare Worker endpoint:

`POST https://ghx-voice-studio-server.autoflow-ghx.workers.dev/api/access`

It verifies the registered email against the existing Cloudflare D1 records. Google Sheets, Google Apps Script, Apps Script secrets, and sheet-template setup are not used by the Kaggle edition.

## Session controls

- 10-minute idle auto-disconnect.
- 120-minute maximum session duration, including active generation.
- Manual Disconnect button.

## Branches

- `main`: original Colab version, unchanged.
- `backup-original-working-2026-12-01`: verified original backup snapshot.
- `cloudflare-kaggle-migration-2026-12-01`: Cloudflare/Kaggle migration branch.

The existing Cloudflare Worker and D1 records are not changed by this notebook update.
