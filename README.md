# NERVE

A single-file browser game. Orbit, Blackjack, Plinko, Roulette, Odd, Reflex/Signal/Pulse duels, live tap duels, a cosmetics Lab, a crate vault, and a friends system — all in one `index.html` with no build step.

**Play online:** https://jacobwilliams8088.github.io/nerve/

> First load can take a few seconds while GitHub Pages publishes the site.

---

## Run locally

No install, no build:

```powershell
# from this folder
python -m http.server 8080
```

Then open <http://localhost:8080>. Or double-click `start.bat` on Windows.

Use `http://`, not `file://` — Firebase sign-in and the live relay need a real origin.

## What's inside

### Solo games
- **Orbit** — hold to swing, release to fly, bank your pot before you crash.
- **Blackjack** — standard hit/stand rounds against the dealer.
- **Plinko** — drop the ball and ride the multipliers.
- **Roulette** — single-zero 37-pocket wheel. Straight numbers (35:1), red/black, odd/even, low/high (1:1), dozens and columns (2:1). Stack chips, spin, and review the last nine results.
- **Odd** — 30-second visual search. Find the brightest or darkest tile before the cue flips. Three lives, combo scoring, grid grows from 4×4 to 7×7.

### Progression
- Charge is the currency. Rank bonuses pay once when you reach each tier: Subthreshold +250, Threshold +750, Spike +2,000, Myelinated +6,000.
- **Lab** cosmetics: themes, ball skins, card backs, and name badges.
- **Crate vault**: Signal (600), Prime (1,500), and Vault (3,500) crates roll 13 crate-only exclusives. Duplicate rolls convert into charge caches (+250 / +700 / +1,800 / +5,000).
- Progress saves locally and, with Firebase configured, syncs across devices.

### Multiplayer
- **Duels** — Reflex (reaction time), Signal (memory chain), and Pulse (stop the sweep). Host sets a score, challenger tries to beat it; winner takes both stakes.
- **LIVE** — real-time tap duel over a public MQTT relay. No account required.
- **Friends** — 6-character friend codes, requests, presence, charge display, one-click duel challenges, and removal.

## Friends

Open **SYSTEM → Friends**.

1. Share your code with **Share invite** or **Copy code**.
2. The other player enters it under **Add a friend**.
3. Accept or decline the request.
4. Friends show **ONLINE/OFFLINE** (heartbeat every ~45s) and current charge. **Duel** opens a builder — pick a game and stake, play first, then your friend accepts the challenge from their Friends screen.
5. **Remove** deletes the friendship for both sides.

Friend codes live in public profiles, so display names do not need to be unique. In local demo mode, friends are limited to tabs in the same browser. Real online friends need Firebase.

## Firebase setup

The game works without Firebase. To enable Google/guest accounts, cloud saves, the global leaderboard, and online friends:

1. Create a project at <https://console.firebase.google.com>.
2. Add a Web app and copy its `firebaseConfig`.
3. Replace `FIREBASE_CONFIG` near the top of the `<script>` block in `index.html` (or set `window.FIREBASE_CONFIG` before the script runs).
4. Enable **Anonymous**, **Email/Password**, and optionally **Google** sign-in.
5. Create a Firestore database and publish `firestore.rules` (see below).
6. Add your hosting domain under **Authentication → Settings → Authorized domains**. For GitHub Pages that is `jacobwilliams8088.github.io` (just the hostname, no path).

This copy is already configured for the `nerve-da8d3` Firebase project. See `README.txt` for the full walkthrough.

## Publish Firestore rules

The rule set in `firestore.rules` covers private saves, the leaderboard, public friend profiles (`players/{code}`), friend relationships (`freq/{from}_{to}`), and duels.

**Option A — Firebase Console**

Firestore Database → **Rules** → paste `firestore.rules` → **Publish**.

**Option B — GitHub Actions**

If you want to deploy rules from GitHub, grant the `gh` CLI the `workflow` scope (or add a workflow in the web editor) and use a service account:

1. In Google Cloud, create a service account for the project with the **Firebase Rules Admin** role.
2. Create a JSON key for it.
3. In GitHub: **Settings → Secrets and variables → Actions → New repository secret**, name it `FIREBASE_SERVICE_ACCOUNT`, and paste the JSON.
4. Add a manual workflow that runs `firebase deploy --only firestore:rules --project nerve-da8d3` with `GOOGLE_APPLICATION_CREDENTIALS` pointing at the key.

Until the new rules are published, the Friends screen will show a permission message.

## Entry fee and rewarded ad

Orbit and Odd cost 10 charge per run. If your balance is below 10, the game offers a short ad for +50 charge. The hub also shows a low-charge prompt under 50, so it cannot be farmed while you are above that threshold.

The ad is a 5-second placeholder countdown. To use a real rewarded-ad network, edit `rewardedAd()` in `index.html`: show your SDK's ad, then call `done()` only after it completes. `FEE` and `AD_REWARD` are constants next to it.

The two "Advertisement" boxes (`adb` banner and `adr` round-end rectangle) are placeholders. Paste your ad network's tag there once the game is hosted on your domain.

## Data layout

| Path | Purpose |
| --- | --- |
| `users/{uid}/data/save` | Full game save (JSON + version) |
| `board/{uid}` | Leaderboard name + balance |
| `players/{code}` | Public profile keyed by friend code |
| `freq/{from}_{to}` | Friend request/relationship (`pending` or `accepted`) |
| `duels/{code}` | Challenge state, stakes, scores, optional target friend |

Duels settle automatically: the joiner is paid immediately; the host collects when they return to the menu.

LIVE duels use a public MQTT relay and never touch Firestore.

## Local demo mode

With no Firebase config, everything falls back to local storage:

- Duels work between two tabs via a shared save and a `#d-CODE` link.
- Friends work between two tabs: read each tab's code, add it in the other, accept, then send a duel challenge.
- Local tabs share the solo save and profile name; Firebase accounts keep separate saves.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The entire game — markup, styles, and logic |
| `firestore.rules` | Firestore security rules |
| `firebase.json` / `.firebaserc` | Firebase CLI project config |
| `start.bat` | Windows local server launcher |
| `README.txt` | Long-form setup guide |
| `nerve.zip` | Downloadable build |

## License

Personal project. No license granted for redistribution unless stated otherwise.
