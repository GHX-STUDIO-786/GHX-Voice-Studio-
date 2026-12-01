# GHX VOICE STUDIO

**Advanced AI Voice Studio** by **GHX Studio** — Voice Cloning & Text-to-Speech in 600+ languages.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/GHX-STUDIO-786/GHX-Voice-Studio-/blob/main/GHX_VOICE_STUDIO.ipynb)
[![License](https://img.shields.io/badge/license-Private-red.svg)]()
[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)]()
[![Gradio](https://img.shields.io/badge/UI-Gradio-orange.svg)]()

---

## Features

| Feature | Detail |
|---|---|
| **Text to Speech** | 600+ languages, voice design presets |
| **Voice Cloning** | 3–10 sec reference audio, zero-shot |
| **Save Voice** | Save cloned voices and reuse in TTS |
| **Subtitles** | Optional SRT generation |
| **Output** | 320 kbps MP3 download |
| **Access control** | Paid / subscription access through GHX Cloudflare Server |

## Quick Start

1. Click **Open in Colab** above (or open `GHX_VOICE_STUDIO.ipynb`).
2. Choose **Runtime → Change runtime type → T4 GPU** and save.
3. In **Step 1**, enter your registered Gmail and run the cell.
4. Wait for **ACCESS GRANTED**.
5. Run **Step 2**. First launch downloads dependencies and the voice model.
6. Open the public **.gradio.live** link and use the studio.

### Requirements

- Google Colab account with a GPU runtime.
- Gmail registered and active in the GHX Cloudflare Admin Panel.
- Internet access enabled in the runtime.

### Support

- **WhatsApp:** [0341-4657696](https://wa.me/923414657696)

---

## GHX Cloudflare Access System

The notebook uses the existing production Worker:

- **Service:** GHX VOICE STUDIO SERVER
- **Access endpoint:** `POST https://ghx-voice-studio-server.autoflow-ghx.workers.dev/api/access`
- **Request:** JSON containing the registered email: `{"email":"client@gmail.com"}`
- **Authorization:** Existing Cloudflare D1 client record, active flag, expiry, and global access switch.

Google Sheets, Google Apps Script, Apps Script deployment URLs, and shared Apps Script secrets are no longer used by the Colab notebook.

### Manage clients

1. Open the existing [GHX Voice Studio Admin Panel](https://ghx-voice-studio-server.autoflow-ghx.workers.dev/admin).
2. Sign in with your existing Admin / Owner account.
3. Add or update the client email, plan, expiry date, and active status.
4. Use the existing global access control to enable or disable access service-wide.

The existing Cloudflare Worker, D1 database, client records, admins, passwords, and access-management features are retained. Manage access from the Admin Panel; do not create a replacement database or Apps Script.

### Access behavior

- Active client with valid expiry → access granted.
- Expired client → access denied as expired.
- Inactive or missing client → access denied.
- Global access OFF → service unavailable for all clients.

The notebook also preserves Colab Google-account matching. Regular users must enter the same Gmail they use to sign in to Colab. The configured GHX owner account can perform the existing admin-view check for a client's access.

---

## Repository files

```
GHX-Voice-Studio-/
├── GHX_VOICE_STUDIO.ipynb   # Main Google Colab notebook
└── README.md                # Setup and access documentation
```

## License & use

Private tool by **GHX Studio**. Only clone voices you have permission to use. Unauthorized redistribution is not allowed.

---

**Developed by GHX Studio** · WhatsApp [0341-4657696](https://wa.me/923414657696)
