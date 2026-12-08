# Darvis — setup guide

Darvis is a web app that installs on the Lenovo Tab like a normal app. It must be served over **HTTPS** (Chrome only allows the microphone on secure sites). GitHub Pages works.

## Install
1. Upload all files in this folder to the GitHub repo (Add file → Upload files → Commit changes).
2. Settings → Pages → Branch `main` / `(root)` → Save.
3. On the tab, open the site in **Chrome** → ⋮ → **Add to Home screen**.
4. Open Darvis → tap to wake → parent setup: name, age, Claude API key, PIN.

## Updating
Upload the new files to the same repo (they replace the old ones). Close and reopen Darvis on the tab once.

## What Darvis can do
- **Talk, Homework, Create & Learn, Crafts & Art, Games, Routines** modes
- **Illustrated step-by-step projects**: crafts, drawing lessons, experiments, build challenges. Each step has a picture; he can say "next step", "go back", "repeat", "run" or "close".
- **Drawings** to explain ideas or illustrate his stories
- **Photos** from Openverse (Creative Commons, family-safe filter on)
- **Videos** from YouTube with SafeSearch strict (optional, needs a YouTube key; see below)
- **Tap-to-answer quizzes** with score
- **Drawing lessons** pitched at his level (default **Advanced**: portraits, likeness, values, shading, anatomy, composition). Construction lines show as blue dashes, new lines glow, and the practice pad has a colour picker, 4 pen sizes, eraser and guide toggle. "Show Darvis" gets honest, art-teacher feedback.
- **Code Lab**: beginner coding by building small games (Catch the Star, Dodge the Asteroids…). Each step has Code (new lines in green), Run (plays the game with on-screen buttons) and Edit tabs. Bugs are caught and Darvis gives hints. Games run in a locked sandbox with no internet and no access to Darvis's keys.
- Voice timers and reminders; camera feedback on his creations
- Calm British butler voice that calls him "sir" (changeable in settings)

## Optional: turn on videos
1. Go to console.cloud.google.com, create a project, and enable **YouTube Data API v3**.
2. APIs & Services → Credentials → Create credentials → **API key**.
3. Edit the key: Application restrictions → **Websites** → add `https://jasjam4u.github.io/*`. API restrictions → YouTube Data API v3 only.
4. Paste the key into Darvis → ⚙️ → YouTube API key → Save.
Free quota covers about 100 video searches a day.

## Deeper British voice (Android)
Settings → search "Text-to-speech" → Google engine ⚙️ → Install voice data → English (United Kingdom) → choose a male voice. Restart Darvis. Voice names vary by device.

## Parent controls (⚙️ + PIN)
Name, how Darvis addresses him, art level and notes about his art, voice and accent, AI model, photos on/off, YouTube key, daily chat limit, sleep hours, routines, and full conversation history.

## Good to know
- Timers and reminders only ring while Darvis is open on screen.
- The API keys and PIN are stored in the tablet's browser storage. Use dedicated keys with spend limits.
- `claude-sonnet-5-5` draws noticeably better step pictures than the default `claude-haiku-5-5`, at higher cost.
