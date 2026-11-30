# HomeRadio AI setup (Windows)

The AI DJ is optional. Without it the station plays the template breaks exactly as before.

## 1. Install Ollama and a model
In PowerShell:
```powershell
winget install Ollama.Ollama
ollama pull llama3.1:8b
```
Use the model name that matches `[ai.models]` in your `radio.toml`. Ollama listens on `http://localhost:11434` by default, which matches the example config.

Then copy the `[ai]` sections from `radio_ai_example.toml` into `radio.toml`. `homeradio_ai.py` sits next to `radio.py`; it is imported automatically, and `homeradio_chat.py` is loaded lazily when chat is used.

## 2. Voices
The default voice is Windows System.Speech (PowerShell), which needs no install. Set `engine = "windows"` and a voice name to choose one. Other engines run as small local servers:
- **Kokoro**: Kokoro-FastAPI on port 8880. Runs fine on CPU.
- **Chatterbox**: chatterbox-tts-api on port 4123. Wants a GPU. It can clone a voice from a short sample.
- **Piper** and a custom **command** engine are also supported. The command engine runs a shell command as arbitrary code, so only use commands you wrote yourself.

If a voice server is down or a render fails, the station uses its normal voice for that break. It never leaves dead air.

## 3. Test each piece before wiring it in
Run these from the station folder. They read `radio.toml` by default; add `--config` to point elsewhere.
```powershell
python homeradio_ai.py break                      # the DJ writes a sample break
python homeradio_ai.py voice                      # renders a test voice clip
python homeradio_ai.py facts --artist "Fleetwood Mac"
python homeradio_ai.py phone-in                   # writes a sample phone-in
python homeradio_ai.py plex                       # checks the Plex connection
```

## 4. How radio.py uses the AI module
You don't need to wire anything in by hand. `radio.py` creates one `Station` object from `homeradio_ai.py` and calls it at these points:
- **Song choice:** `choose_song(pool)` picks from the candidates. It never returns a 1-star song.
- **Ratings:** `rating_changed()` runs after any star rating is saved.
- **Song changes:** `note_track()` tells the AI which song just started and which is next.
- **Breaks:** `wants_to_talk(kind, persona)` decides whether a break gets talk. `write_break(ctx, persona)` writes the text in a background thread. Playout uses it only if it's ready in time; otherwise the template plays.
- **Speaking:** `speak(text, persona, out_path)` renders a break or voice-over. It returns nothing on failure, and playout falls back.
- **Phone-ins:** `phone_in_due()` and `make_phone_in(ctx, persona, out_path)`, checked at song boundaries. A return of None means skip it.
- **Health:** `health()` feeds the `/health` page.

## Notes
- **1-star songs** are never chosen again. Rating a song higher in the app lifts the ban.
- **Ratings** steer rotation: lower-rated songs come up less often, higher-rated ones a bit more. Similar-song picks were removed.
- **The DJ** can only state facts found word-for-word on Wikipedia. Any break that names a song not in the break, or that has links or formatting, is thrown out and the template plays instead.
- **Headlines and time checks** are read word-for-word by `radio.py`. The DJ only mentions them if they are passed in.
- **Timeouts:** the model waits `timeout_seconds` (default 120) under `[ai]`. Background lookups use `background_timeout_seconds`.
