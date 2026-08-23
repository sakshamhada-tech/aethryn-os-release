# Aethryn OS

A voice-controlled layer for macOS. Talk to your Mac to open apps and folders, search your files, control Spotify, and manage system settings — no typing or clicking required.

Aethryn OS doesn't replace your keyboard and trackpad — it adds a voice shortcut alongside them, for whenever your hands are busy or reaching for the mouse is more effort than it's worth.

## Download

Grab the latest binary from [Releases](../../releases/latest).

## Requirements

- macOS (Apple Silicon or Intel)
- A working microphone
- Internet connection (speech recognition and Spotify run through cloud APIs)
- Spotify Premium (only needed for playback control commands)

## Running it

```bash
chmod +x AethrynOS
./AethrynOS
```

The first time you run it, macOS will prompt you to grant a few permissions — approve each one:

| Permission | Needed for |
|---|---|
| Microphone | Hearing your voice commands |
| Accessibility | The keyboard activation shortcut and system controls |
| Files and Folders | Opening/searching Desktop, Documents, Downloads, etc. |

## Waking it up

Aethryn OS starts idle, waiting to be activated:

- **Say "Aethryn"** (or "Hey Aethryn")
- **Or press the activation key** (default: `v`)

Once active, it listens for commands until 5 seconds of silence pass, then goes back to sleep automatically. Say **"quit"** at any time to shut it down completely.

## What you can say

Commands are matched by keyword, not full natural language — say them close to the phrasing below for the best results.

### Files, folders & apps

| Say | Result |
|---|---|
| "open desktop" / "documents" / "downloads" / "pictures" / "music" / "movies" / "applications" | Opens that folder |
| "open safari" / "notes" / "mail" / "spotify" / etc. | Launches the app directly |

### Searching files

| Say | Result |
|---|---|
| "search for [name]" | Finds files with that name, anywhere in your home folder |
| "search all [extension] files" | e.g. *"search all dmg files"* — finds every file with that extension |
| "search all [extension] files in [location]" | e.g. *"search all dmg files in downloads"* |
| "search for [name] file in [location]" | e.g. *"search for report file in documents"* |
| "find files containing [word]" | Searches inside file contents, not just filenames |

All results open together in one Finder window.

### Spotify

| Say | Result |
|---|---|
| "play [song name]" | Plays that song — defaults to the original version |
| "play [song] by [artist]" | Disambiguates when multiple songs share a title |
| "play [song] slowed / instrumental / remix / acoustic" | Plays that specific variant instead |
| "play liked songs" | Plays your actual Liked Songs collection |
| "pause" / "resume" | Pauses or resumes playback |
| "next" / "previous" | Skips forward or back |

*Spotify must already be open (even just paused) on a device before playback commands will work.*

### Spotify setup (required before Spotify commands will work)

Spotify integration needs your own free developer credentials — Aethryn OS doesn't ship with any embedded API keys, so each user connects their own Spotify account.

1. Create a free app at [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard)
2. Add this exact Redirect URI to the app's settings: `http://127.0.0.1:8888/callback`
3. In the **same folder as the AethrynOS binary**, create a file named `.env` containing:
   ```
   SPOTIFY_CLIENT_ID=your_client_id_here
   SPOTIFY_CLIENT_SECRET=your_client_secret_here
   SPOTIFY_REDIRECT_URI=http://127.0.0.1:8888/callback
   ```
4. The first time you run a Spotify command, a browser window opens for you to log in and authorize the app — this only happens once.

### System controls

| Say | Result |
|---|---|
| "mute" / "unmute" | Mutes or restores system volume |
| "volume up" / "volume down" | Adjusts volume in steps |
| "take a screenshot" | Saves a screenshot to your Desktop |
| "lock screen" | Locks your Mac |
| "empty trash" | Empties the Trash |
| "sleep display" | Puts your display to sleep |

### Browser

| Say | Result |
|---|---|
| "go to [website]" | Opens that site — recognizes common names like "instagram," "github," "youtube" |
| "search the web for [query]" | Runs a Google search |

## Known limitations

- Voice recognition is cloud-based, not local — commands are sent to Google's speech API for transcription
- Invented or uncommon names (brand names, non-English titles) are sometimes misheard, since the recognizer isn't tuned for them
- Delete, rename, and move file operations aren't voice-enabled yet
- Background music can interfere with hearing commands clearly — lower volume or use headphones for best results

## License

See [LICENSE](./LICENSE).
