# 3-minute demo video script

Record with Chrome (desktop or Android), **mic on**, language **मराठी**, voice reply **on**. Screen-record at 1080p.
Do a dry run first. Speak at normal shop pace. If your voice is picked up badly, tap a chip or sample instead; the
pipeline is identical, and never wait silently on camera.

| Time | Show | Say / do | Narration (your voice) |
|---|---|---|---|
| 0:00–0:15 | App open on a phone-width window | – | "India has a billion voices. A kirana owner or e-Seva operator with a queue at the counter can't stop and type. This is GramPanchayat Sahayak: you talk, it writes." |
| 0:15–0:55 | Tap mic | **"₹5000 cha fertilizer stock update kar"** → it asks which fertilizer → **"युरिया"** → "kiti goni" → **"pannas"** → slip shows ✓ rows → **"ho"** | "Mixed Marathi, English and a rupee amount in one breath. It asks only what is missing, reads back, and only then saves. Watch the Urea row update." |
| 0:55–1:20 | Tap **Simulate a noisy mic** (or really play shop noise) | – | "Bad hearing is the real enemy. Here the engine is only 45% sure. It does **not** guess; it asks 'I heard Kitaknashak, correct?'. Wrong stock is worse than slow stock." Tap **नाही**, say **"dap"**. |
| 1:20–1:45 | Mic | **"Ramesh la 500 udhari lihi"** → amber "Ramesh Patil?" → **"ho"** → **"ho"** | "It matches the customer from the existing ledger, confirms the partial name, and updates the khata." |
| 1:45–2:25 | Mic | **"Mala ek schemecha form bharaycha ahe"** → **"pm kisan"** → name → village → mobile in two chunks → last 4 Aadhaar → **"adich ekar"** → **"nahi"** → **"gaon"** → **"Daund"** → **"ho"** | "A real government form by voice. Digits can be said in chunks, land in 'adich ekar', and a correction is one word. Only the last four Aadhaar digits are ever kept." Show the Forms tab with the saved ID. |
| 2:25–2:45 | Mic | **"undo"** then **"aajcha hisab"**; switch to **Hindi** and say **"यूरिया 20 बोरी बिक्री"** | "Everything is undoable, and the daily summary is spoken. Marathi, Hindi, English: one tap." |
| 2:45–3:00 | Terminal or README | `docker compose up` | "One command, no API keys, tests included. It runs on the browser's own speech engine today, and any Indic ASR can slot in tomorrow. Thank you." |

**Tips:** keep the *Under the hood* panel closed except for one 3-second flash during the noisy-mic beat. Upload to
YouTube as **Unlisted**, title: *GramPanchayat Sahayak: voice-first assistant for rural shops (Scaler × Wispr Flow)*.
