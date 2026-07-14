Requirements for ViralityScope (v1.3.0)

System
┌─────────────┬─────────────────────────────────────────────────────────────────────────────────────┐
│ Requirement │ Details                                                                             │
├─────────────┼─────────────────────────────────────────────────────────────────────────────────────┤
│ OS          │ Windows 10/11 (64-bit) — what it’s packaged for                                     │
├─────────────┼─────────────────────────────────────────────────────────────────────────────────────┤
│ RAM         │ ~4 GB free recommended (audio analysis + Python)                                    │
├─────────────┼─────────────────────────────────────────────────────────────────────────────────────┤
│ Disk        │ ~500 MB–1.5 GB free (app + venv + packages)                                         │
├─────────────┼─────────────────────────────────────────────────────────────────────────────────────┤
│ CPU         │ Any modern multi-core; analysis is CPU-bound                                        │
├─────────────┼─────────────────────────────────────────────────────────────────────────────────────┤
│ GPU         │ Not required                                                                        │
├─────────────┼─────────────────────────────────────────────────────────────────────────────────────┤
│ Network     │ Only needed for first pip install, optional AI, and optional FFmpeg helper download │
└─────────────┴─────────────────────────────────────────────────────────────────────────────────────┘

Software (required)
┌─────────────┬──────────────────────────────────────────────────────────────────────────────┐
│ Requirement │ Details                                                                      │
├─────────────┼──────────────────────────────────────────────────────────────────────────────┤
│ Python      │ 3.10 or newer (3.11–3.12 ideal)                                              │
├─────────────┼──────────────────────────────────────────────────────────────────────────────┤
│ PATH        │ python / py available in terminal (“Add python.exe to PATH” when installing) │
├─────────────┼──────────────────────────────────────────────────────────────────────────────┤
│ Browser     │ Chrome, Edge, Firefox, etc. (UI is at http://127.0.0.1:8787)                 │
├─────────────┼──────────────────────────────────────────────────────────────────────────────┤
│ pip / venv  │ Comes with Python; first run creates .venv                                   │
└─────────────┴──────────────────────────────────────────────────────────────────────────────┘

Python packages (installed automatically)
From requirements.txt:

• fastapi — web API
• uvicorn[standard] — local server
• python-multipart — file uploads
• numpy — audio math
• librosa — feature extraction
• soundfile — audio decode
• openai — optional xAI client
• python-dotenv — .env loading
• pydantic — API models
• aiofiles — async file helpers
• imageio-ffmpeg — FFmpeg helper for some formats

Ports / permissions
┌──────────────┬────────────────────────────────────────┐
│ Requirement  │ Details                                │
├──────────────┼────────────────────────────────────────┤
│ Port 8787    │ Must be free for the local server      │
├──────────────┼────────────────────────────────────────┤
│ Firewall     │ Allow local loopback (usually default) │
├──────────────┼────────────────────────────────────────┤
│ Write access │ Folder for install + uploads/ + .venv  │
└──────────────┴────────────────────────────────────────┘

Audio formats supported
• MP3, WAV, FLAC, OGG, M4A, AAC, WMA
• Also accepts some MP4 / WEBM containers with audio

Optional (not required for core scoring)
┌────────────────────────┬────────────────────────────────────────────────────────────┐
│ Optional               │ Details                                                    │
├────────────────────────┼────────────────────────────────────────────────────────────┤
│ XAI / SpaceXAI API key │ XAI_API_KEY in .env for richer AI write-ups (console.x.ai) │
├────────────────────────┼────────────────────────────────────────────────────────────┤
│ XAI_MODEL              │ Defaults to grok-4.5                                       │
├────────────────────────┼────────────────────────────────────────────────────────────┤
│ Internet after install │ Not needed for local analysis/feedback without AI          │
└────────────────────────┴────────────────────────────────────────────────────────────┘

Installer paths
• Portable: Python + double-click run.bat
• Installer zip: Python + installer\Install-ViralityScope.bat
