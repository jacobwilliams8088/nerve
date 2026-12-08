NERVE - browser game (Orbit, Blackjack, Plinko, Roulette, Odd, Reflex/Signal/Pulse duels, friends, cosmetics shop, crate vault)

Run it: double-click start.bat (Windows), or serve this folder over http://
(not file://) and open index.html. No build step.
  Quick local server:   python -m http.server 8080
  Then open:            http://localhost:8080
  stop the server:      close the black command window

Host it: upload index.html to any static host (Netlify, Vercel, GitHub Pages,
Cloudflare Pages). Firebase sign-in also needs your host domain added as an
authorized domain (see below).

---------------------------------------------------------------------------
WHAT WORKS
---------------------------------------------------------------------------
Standalone (no setup):
  Orbit, Blackjack, Plinko, Roulette, Odd, the shop, the crate vault, saved
  progress, duels between two tabs in the same browser (local demo mode), and
  LIVE real-time tap duels with anyone on another device. Live duels need no
  account and no Firebase setup.

  Roulette uses a single-zero 37-pocket wheel. Bet on individual numbers
  (35:1), red/black, odd/even, low/high (1:1), dozens or columns (2:1). Stack
  chips on as many spots as you like, then spin; the wheel animates to the
  result and a short history keeps the last nine numbers. Standard odds apply.

  Odd is a 30-second visual-search run. Each grid holds one brightest tile and
  one darkest tile; the cue tells you which to hit. A randomiser keeps the cue
  switching between bright and dark without long repeats. Correct picks build
  a combo and add charge; wrong picks cost time and one of three lives. The
  grid grows from 4x4 up to 7x7 and the contrast tightens as your score rises.

  Crates are the exclusive vault under SYSTEM. Signal (600), Prime (1,500) and
  Vault (3,500) roll rare/epic/legendary (and, from Vault, mythic) cosmetics
  from a set of 13 crate-only themes, ball skins, card backs and badges that
  cannot be bought in the Lab. A crate spins a reel to the result. If the
  rolled rarity is already fully collected, the roll converts into a charge
  cache (+250 rare, +700 epic, +1,800 legendary, +5,000 mythic). Unlocks are
  permanent, saved with your progress, and can be equipped from the vault
  collection or the Lab.

  Charge is more rewarding to build: Orbit dots give 8-14, Odd combos pay
  12-30 per hit, and each rank pays a one-time bonus the first time you reach
  it (Subthreshold +250, Threshold +750, Spike +2,000, Myelinated +6,000).
  The hub shows your progress and the next rank bonus.

With Firebase (about 5 minutes, free Spark plan is enough):
  Real Google sign-in, guest accounts, cross-device save sync, live global
  leaderboard, online friend duels by share code/link, and a persistent
  friends list with friend codes, requests, presence and targeted
  challenges.

Accounts are optional. If Firebase signup is blocked for you, skip the setup
below: solo play, saved progress, and live multiplayer still work. Cloud
saves and a global leaderboard are the only things you lose.

NOTE: This copy of index.html is already configured for the nerve-da8d3
Firebase project. The setup steps below are for reference or for moving the
game to a different project.

---------------------------------------------------------------------------
FIREBASE SETUP
---------------------------------------------------------------------------
1. Go to https://console.firebase.google.com and create a project.

2. Add a Web app to the project (the </> icon). Copy the firebaseConfig
   object it shows you.

3. In index.html, search for FIREBASE_CONFIG near the top of the <script>
   block and replace the placeholder values with the ones from step 2:

     const FIREBASE_CONFIG={
       apiKey:"...",
       authDomain:"your-project.firebaseapp.com",
       projectId:"your-project",
       storageBucket:"your-project.appspot.com",
       messagingSenderId:"...",
       appId:"..."
     };

   (You can also set window.FIREBASE_CONFIG before the script runs.)

4. In Firebase Console -> Authentication -> Get started:
     - Sign-in method -> Anonymous -> Enable   (guest play / duels)
     - Sign-in method -> Email/Password -> Enable   (create/login without Google)
     - Sign-in method -> Google -> Enable   (optional one-tap login)

5. In Firebase Console -> Firestore Database -> Create database.
   Start in production mode, then paste the rules from firestore.rules
   (the file next to index.html) into the Rules tab and Publish.

6. Authentication -> Settings -> Authorized domains: add your hosting domain
   (localhost is already there while developing). Google sign-in popups do
   not work from file://, so use http://localhost or your real domain.

7. Reload the game. The hub now shows GUEST or SIGNED IN. Guests can play
   immediately. Use Email to create an email/password account, or Google to
   sign in with Google. Either one links the current guest progress to the
   account so it follows them to other devices.

-----------------------------------------------------------------------
LIVE MULTIPLAYER (NO ACCOUNT NEEDED)
-----------------------------------------------------------------------
The LIVE tile does not use Firebase. It uses a public MQTT relay to sync two
players in real time:

  1. Both players open the game over http:// or https://.
  2. Host: LIVE -> pick a stake -> Create room.
  3. Share the 6-character code or the generated #live-CODE@e link.
  4. Guest: LIVE -> enter the code -> Join.
  5. Host presses Start duel. Both players tap for 10 seconds; most taps wins.
     The stake is deducted on both sides and the winner is paid 2x.

Good to know:
  - The relay is public, so treat room codes as private. Anyone with a code
    can join or watch traffic. Do not send secrets over it.
  - Scores are reported by the browser, so this is for fun with friends, not
    for real-money stakes. A cheat-proof version needs a server that validates
    scores.
  - If a player disconnects for more than 10 seconds mid-duel, the other
    player wins the pot.
  - If the relay is unreachable, try again; the game tries two public brokers.

-----------------------------------------------------------------------
FRIENDS
-----------------------------------------------------------------------
Open SYSTEM -> Friends. Every player gets a 6-character friend code.

  1. Share your code with SHARE INVITE (code + link) or COPY CODE.
  2. The other player opens Friends, enters the code under ADD A FRIEND and
     presses Add.
  3. They open Friends and Accept or Decline the request.
  4. Accepted friends show ONLINE/OFFLINE (a heartbeat every ~45 seconds)
     and their current charge. DUEL opens a small builder: pick Reflex,
     Signal or Pulse plus a stake. You play first, then they accept the
     challenge from their Friends screen and try to beat your score through
     the normal duel flow. Winner takes both stakes.
  5. REMOVE deletes the friendship for both players. CANCEL withdraws a
     request you sent.

Friend codes live in public player profiles, so names do not need to be
unique. In local demo mode friends only see other tabs in the same browser
(the tabs share one profile name), which is useful for testing. Real online
friends need Firebase, and Firestore rules from firestore.rules must be
republished after updating this build.

---------------------------------------------------------------------------
HOW THE DATA IS STORED
---------------------------------------------------------------------------
  users/{uid}/data/save   full game save (JSON + version)
  board/{uid}             name + balance for the top-10 leaderboard
  players/{code}          public player profile keyed by 6-char friend code
                          (uid, name, charge, heartbeat timestamp)
  freq/{from}_{to}        friend request/relationship; status pending or
                          accepted; either side can accept, cancel or remove
  duels/{code}            one friend challenge: game, host score, stake,
                          status (open/done), optional target friend, and the
                          joiner's score/result

Duels settle automatically: the joiner is paid immediately, and the host is
paid when they return to the menu (or reload). Pending host challenges are
remembered per account.

LIVE duels use a public MQTT relay instead of Firestore; they do not require
Firebase, an account, or a database. The room code is the only secret.

---------------------------------------------------------------------------
LOCAL DEMO MODE
---------------------------------------------------------------------------
If FIREBASE_CONFIG is left as placeholders, the game falls back to local
mode. Everything works, and you can test a duel by:
  1. Open the game in tab A, pick a duel, stake, finish it -> you get a code.
  2. Open the code link (#d-CODE) in tab B and finish the duel.
  3. Return to tab A's menu to collect the host result.
Scores and boards stay in that browser only.

Local friends work the same way: open NERVE in two tabs, read the code on
each Friends screen, add the other code, accept the request, then send a
DUEL challenge from one tab and accept it in the other. Local tabs share the
solo save and profile name; Firebase accounts keep separate saves.

---------------------------------------------------------------------------
ENTRY FEE AND REWARDED AD
---------------------------------------------------------------------------
Orbit and Odd cost 10 charge per run (Blackjack, Plinko, Roulette and the
duels already use stakes). If you have less than 10, a prompt offers a short
ad for +50 charge. The menu also shows "Low on charge - watch ad +50" whenever
charge is under 50, so it can't be farmed while you're above that.

The ad is a 5-second placeholder countdown. To use a real rewarded-ad network,
edit rewardedAd() in index.html: show your SDK's ad, then call done() only
after it finishes. Fee and reward are the FEE / AD_REWARD constants nearby.

---------------------------------------------------------------------------
ADS
---------------------------------------------------------------------------
The two boxes labelled "Advertisement" (id adb banner, id adr round-end
rectangle) are placeholders. Paste your ad network's tag into them once it is
hosted on your own domain.
