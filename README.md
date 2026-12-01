# GHX VOICE STUDIO

**GHX STUDIO** — AI Voice Cloning Studio

Run the project in either Google Colab or Kaggle. Each platform has its own notebook configured for that runtime.

<p align="center">
  <a href="https://colab.research.google.com/github/GHX-STUDIO-786/GHX-Voice-Studio-/blob/main/GHX_VOICE_STUDIO.ipynb">
    <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
  </a>
  &nbsp;
  <a href="https://www.kaggle.com/notebooks/welcome?src=https%3A%2F%2Fgithub.com%2FGHX-STUDIO-786%2FGHX-Voice-Studio-%2Fblob%2Fcloudflare-kaggle-migration-2026-12-01%2FGHX_VOICE_STUDIO_KAGGLE.ipynb">
    <img src="https://kaggle.com/static/images/open-in-kaggle.svg" alt="Open in Kaggle" height="32">
  </a>
</p>

## Choose your runtime

| Platform | Notebook | Launch |
|---|---|---|
| Google Colab | `GHX_VOICE_STUDIO.ipynb` (original Colab notebook) | [Open in Colab](https://colab.research.google.com/github/GHX-STUDIO-786/GHX-Voice-Studio-/blob/main/GHX_VOICE_STUDIO.ipynb) |
| Kaggle | `GHX_VOICE_STUDIO_KAGGLE.ipynb` (Cloudflare access edition) | [Open / Import in Kaggle](https://www.kaggle.com/notebooks/welcome?src=https%3A%2F%2Fgithub.com%2FGHX-STUDIO-786%2FGHX-Voice-Studio-%2Fblob%2Fcloudflare-kaggle-migration-2026-12-01%2FGHX_VOICE_STUDIO_KAGGLE.ipynb) |

### Kaggle setup

1. Open/import the Kaggle notebook using the button above.
2. In Notebook Settings, enable Internet and select a GPU accelerator (T4/P100, if available).
3. Run the cells in order.
4. Sign in using the registered email accepted by GHX Cloudflare Access.

### Colab setup

1. Click **Open in Colab** above.
2. Select a GPU runtime from Runtime → Change runtime type.
3. Run the notebook cells in order.

## Cloudflare access — Kaggle edition

The Kaggle edition uses the existing GHX Cloudflare Worker:

`POST https://ghx-voice-studio-server.autoflow-ghx.workers.dev/api/access`

It verifies the registered email against existing Cloudflare D1 client records. Google Sheets and Google Apps Script are not used by the Kaggle edition.

## Session safeguards — Kaggle edition

- 10-minute idle auto-disconnect.
- 120-minute maximum session duration, including active generation.
- Manual Disconnect control.

## Project branches

- `main`: original Colab notebook and source.
- `backup-original-working-2026-12-01`: verified snapshot of the original working repository.
- `cloudflare-kaggle-migration-2026-12-01`: Kaggle Cloudflare migration edition and this README.

**Note:** Colab and Kaggle use separate notebooks and separate runtime sessions. Changes made in one notebook do not automatically synchronize to the other. The Colab notebook remains on `main`; the Kaggle edition is maintained on the migration branch.
