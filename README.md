# WANG Radio — HomeRadio station and Android companion app

HomeRadio is a self-hosted internet radio station that plays your own music collection. The WANG Radio Android app plays it on your phone and in Android Auto, with album artwork and star ratings.

## Run the station (Windows PC)
You need:
- **Python 3.11 or newer** (the code uses the standard library only, so there is nothing to `pip install`). Get it from python.org or `winget install Python.Python.3.12`.
- **ffmpeg and ffprobe on your PATH.** Run `winget install ffmpeg`, then open a new terminal.
- Optional: **Ollama** or another model server, for the AI DJ. See `AI_SETUP.md`.

Steps:
1. Put this folder somewhere permanent, for example `T:\sync\PROJECTS\homeradio_files`.
2. Copy `radio_example.toml` to `radio.toml` in the same folder. Edit it: set `[paths] music` to your music folder, and set `[stream] password` to something only you know.
3. Start the station with `python radio.py`, or double-click `WANG Radio.bat`. Open `http://localhost:8000` (or the port you set) to hear it.
4. If the station is silent, that is the default. `play_only_when_listening = true` keeps it quiet until someone connects. Set it to `false` in `[stream]` to play with nobody listening.

`radio.toml` holds your passwords and tokens, so keep it private and don't commit it. For the AI DJ, copy the `[ai]` sections from `radio_ai_example.toml` into `radio.toml`.

## Get the Android APK
The APK is built automatically by GitHub Actions. You don't need Android Studio.
1. Fork this repository on GitHub, or make your own copy of it (keep the hidden `.github` folder).
2. Open the **Actions** tab of your copy. The **Build WANG Radio APK** job runs automatically and takes about 5 minutes.
3. Open the finished run and download **WANG-Radio-apk** under *Artifacts*. Unzip it to get `WANG-Radio.apk`.
4. Copy the APK to your phone and tap it to install. Android asks you to allow installs from that source; allow it.

You can also build it in Android Studio: **Open** the `app` project folder, then choose **Build → Build APK(s)**.

## Stations
The app opens on the **station list**. It shows every station the server runs, one per music folder set up in `[[channels]]` in `radio.toml`, each with its current song. Tap one to tune in. The station you're tuned to has an orange **Your station** tag and full-colour artwork; the others show in black and white. On the player screen, tap the back arrow or the station name to go back to the list. In Android Auto, the stations appear as a list, and you pick one there.

## Connect the app to your station
- **Easiest:** when the station starts, tap **Open in WANG Radio** on the ntfy notification on your phone. The app fills in the station address and password, then opens the station list. Do this again whenever the Cloudflare link changes.
- **By hand:** tap the settings button (top right), fill in **This phone** with the station address and the `password` from `radio.toml`, then tap **Save connection**.

## Station settings
The settings button (top right on every screen) opens **Settings**:
- **This phone:** the station address and password this phone uses.
- **Every setting in `radio.toml`**, grouped by section the same way as the file, with any comments from the file shown as help. On/off settings are switches; lists like `music = [...]` are edited as text. Changed settings turn orange; tap **Save changes** at the bottom. Passwords and tokens are never shown; leave one blank to keep it.

Saving writes `radio.toml` on the station PC (the old one is kept as `radio.toml.bak`). Changes apply after you **restart the station**. If a change would break the file, it isn't saved and the app says why.

Who can change settings:
- **At home (same Wi-Fi as the station):** it just works.
- **Away from home** (through the Cloudflare link): add `admin_password = "something"` under `[stream]` in `radio.toml` and restart the station. The app asks for it once and remembers it. Without it, the app shows *Settings open only on your home network*.


## Android Auto
Android Auto only shows apps installed from the Play Store unless you turn on unknown sources. Do this once on your phone:
1. Open **Settings → Apps → Android Auto → Additional settings in the app**.
2. Tap **Version** about 10 times until developer mode turns on.
3. Open **⋮ → Developer settings** and turn on **Unknown sources**.
4. Restart Android Auto. WANG Radio then appears in the car's app list.

In the car you get artwork, song title and artist, play/stop, five ★ buttons, ⏮ back and ⏭ next. The stars come first, so Android Auto puts them in the main spots next to play/stop. Back and next come after the stars, and on smaller car screens they may sit behind the ⋯ (more) button. Steering-wheel next and back buttons still work.

**Rating in the car:** tap a star to rate the song; it's saved right away. ★ (1 star) plays the record scratch and skips the song.

## Station IDs
At breaks the station plays a random station ID. With no `station_ids` setting in `radio.toml`, it plays from two folders next to `radio.py`: `RadioIDs` (the permanent IDs) and `DailyIDs` (a fresh batch, replaced each day — yesterday's files removed, today's added). Both are rescanned at every break, so a new daily batch is on air with no restart and no config change. Daily audio files are git-ignored, so they never end up in the repository. To use other folders, set `station_ids` under `[paths]` (or per channel) to one folder or a list of folders; relative paths are taken from the folder `radio.py` lives in. An `ids.txt` in the first folder adds spoken IDs, one per line, read in a random voice. A fresh daily batch can also be dropped in a staging folder (`DailyIDsStaging` next to `radio.py` — the drop point when the station folder is shared between computers — or `~/WaingDailyIDs`; `[paths] daily_ids_staging` to use one specific folder, `""` to turn it off): files named `waing-YYYY-MM-DD-01.mp3` and so on, plus a `waing-YYYY-MM-DD.manifest.json` written last listing each file and its size. The station checks the staging folders at startup and every few minutes, and once a complete batch is there it copies it into `DailyIDs`, removes the previous day's batch, and clears the staging folder — useful when the program delivering the batch cannot write to `DailyIDs` directly.

## Controls
- **⏭ Next:** the station plays `next.mp3`, then the next song.
- **⏮ Back:** the station plays `back.mp3`, then the previous song. Press it again to keep going further back.
- **1 star:** saves the rating, plays `record_scratch.mp3`, then skips to the next song.
- **Previously / Up next:** shown under the controls, with artwork.

The three sound effects go in a folder called `assets` next to `radio.py`. These controls change the station itself, so anyone else listening hears the skip too. After Next or Back the app reconnects to the stream, so you hear the new song within a second or two instead of after the old song's buffered audio runs out.

## Star ratings and Plex
Tap 1–5 stars in the app or the web player (or the ★ buttons in Android Auto). Tapping the same star again clears the rating. The station saves the stars in `ratings.json` (every rating is also logged in `ratings_log.csv`) and copies them to Plex. Songs rated 1–2 stars come up less often and 4–5 stars a bit more; turn that off with `[ratings] influence_rotation = false`. This is one way only: ratings you change in Plex aren't read back.

To connect Plex, fill in the `[plex]` section of `radio.toml` with your Plex address and token. The station log shows "Plex connected" at startup and "Plex: rated …" each time a rating goes through. The station finds each song in Plex by its file path. If Plex sees your music under a different path, for example through a network share, it matches by file name instead.

## Dark mode
Settings → **This phone → Appearance**: **Match Android** (default; follows the phone's dark theme, including scheduled switching), **Light** or **Dark**. Dark mode keeps the same stamped look, with light ink and borders on near-black paper, and the same orange accent.

## Up next
Tap **Skip** on the *Up next* row to have the station pick a different song before it plays. Like Next and Back, this changes the station for everyone listening.

## Look
The app uses the same parchment-and-charcoal design as the web player: square corners, thick black borders, hard shadows, one orange accent (the play button, your stars, your station, changed settings), Fraunces serif titles and spaced DM Sans capitals. The fonts are built into the app.

## Artwork
For each song, the station uses the cover art embedded in the music file. If there isn't any, it uses `cover.jpg`, `folder.jpg` or `front.jpg` from the song's folder. During station breaks, or when a song has no art, the app shows the WANG Radio logo. You can also set your own fallback image with `logo = "C:/path/logo.png"` in `radio.toml`.
