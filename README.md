# PandaVote 🐼🗳️

Voting app (Voting System / Sistem Undian)

## Files (upload ALL to the GitHub repo root)
| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `manifest.json` | Makes it installable as a phone app |
| `sw.js` | Service worker: fast loading and install support (votes are never cached) |
| `logo.png` | PandaVote logo (header and home page) |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` | PandaVote app icons (made from the panda logo) |
| `firestore.rules` | Paste into Firebase → Firestore → Rules (no need to upload to GitHub) |

A web voting system for item contests or people contests. It runs as one `index.html` on GitHub Pages and uses Firebase (Firestore and Google sign-in) to store live data.

## Features

**Admin** (Google sign-in, approved emails only)
- Create, edit, duplicate and delete votings
- Choose whether people vote for **Items** or **People**. Each choice can have a description and a photo, and photos are resized automatically.
- **Voting style**
  - *Equal*: each pick counts as 1 vote.
  - *Ranked*: the 1st choice gets the most points. With max 3 picks, the 1st choice gets 3 points, the 2nd gets 2 and the 3rd gets 1.
- Max picks per voter (1–10) and min picks per voter
- **Open and close times**, with quick lengths (30 min, 1 hour, 1 day, 3 days, 1 week)
- Status: *Scheduled* (opens and closes automatically), *Open now*, *Closed* or *Draft*
- Optional extra voter field, such as Class, Staff ID or Department
- Optional limit of one vote per phone
- Choose when voters see results: live after voting, only after closing, or never
- **Live dashboard**: live bar graph, voter count, countdown, current leader, full-screen mode for projectors, QR code and link to share, a searchable voter list and removal of invalid votes
- **Final report**: winner (ties are handled), graph, ranking table with points and 1st-choice counts, voting activity graph, an optional voter list and signature lines. Print or save as PDF, or download CSV for Excel.

**Phone and app**
- **English / Bahasa Melayu** switch (EN | BM) in the header. The choice is remembered, and the report, CSV and dates follow the chosen language.
- **← Back button** on every page except Home (Vote → Home, Edit → Live, Live → Votings, Report → Live). On the voting page it first goes back from step 2 to step 1. The Android back button also works.
- **☰ Menu** (opens as a bottom sheet on phones): Home, language, dark mode, Install app, Admin, Sign out. Voters don't see the Admin item.
- **Install app**: on Android/Chrome it shows the install prompt. On iPhone it shows the *Share → Add to Home Screen* steps. The app opens full screen with its own icon.
- Interactive touches: vibration on taps (Android), a selection ring that fills as you pick, 1st/2nd/3rd badges, confetti after voting, countdown tiles (days/hours/mins/secs), a live **Leaderboard** where rows slide into the new order as votes arrive, Graph and Share (doughnut) tabs, a "new vote from …" pop-up for admins, and voter cards on phones.

**Show to voters (admin control)**
- Each voting has a **👁 Show to voters** switch, in the Votings list, on the Live page and in the editor.
- Voters only ever see votings that are switched on. New votings start **hidden**.
- Opening PandaVote as a voter:
  - **One voting switched on:** the voter goes straight into it. The first screen asks for their name.
  - **Several switched on:** the voter picks one from a list.
  - **None switched on:** a "No live voting right now" screen appears, and it opens the voting automatically as soon as you switch one on.
- The Firestore rules also block votes on hidden votings.

**History**
- **Admin → History tab:** every closed voting with its winner, voter count and picks. You can search it, open the Report or Live results, and **⬇ Export** a summary CSV of all past votings.
- **Admin tabs:** Shown, All and History.
- **Voter → ☰ → My voting history:** a record on that phone of each vote (title, date, name and choices in order).

**Voter**
1. Scan the QR code or open the app.
2. **Step 1 · Name:** "Enter your name to start voting". The name is remembered on that phone for next time.
3. **Step 2 · Choose:** a "Your picks" tray at the top fills up as you tap (1st, 2nd, 3rd). Tap ⓘ for a big photo and the description. Search appears when there are more than 8 choices.
4. **Step 3 · Confirm:** review your picks. For ranked votings, reorder them with ↑ ↓. Then Submit, with confetti.
4. See the live or final graph, if the admin allows it.

Each name can only vote once. Firestore rules block voting outside the open time, even if someone edits the page.

## Demo mode
If `FIREBASE_CONFIG.apiKey` is empty, the app runs in **demo mode**. Data is kept only in that browser and comes with 2 sample votings. Use **Admin → Enter as demo admin** to try it.

## Going live (about 10 minutes)

1. **Firebase project**: go to https://console.firebase.google.com and click **Add project** (for example `syshhb-voting`).
2. **Firestore**: open Build → Firestore Database → **Create database** and pick the region `asia-southeast1` (Singapore).
3. **Rules**: in Firestore → **Rules**, paste the contents of `firestore.rules`, then click **Publish**. *(Do this again every time `firestore.rules` changes, e.g. v5.)*
4. **Google sign-in**: open Build → Authentication → Get started → Sign-in method → **Google** → Enable.
5. **Web app config**: open Project settings → General → Your apps → **</>** (Web) and register the app. Copy the `firebaseConfig` values into `FIREBASE_CONFIG` at the top of the `<script>` in `index.html`.
6. **GitHub Pages**: create a repo (for example `voting`), upload **all the files listed at the top** (not only `index.html`), then go to Settings → Pages → Branch `main` / root → Save.
   The site URL will be `https://<username>.github.io/voting/`.
7. **Authorized domain**: in Authentication → Settings → **Authorized domains**, add `<username>.github.io`.
8. Open the site, go to **Admin → Sign in with Google**, and create your first voting.

### Changing admins
Edit both places so they match:
- `ADMIN_EMAILS` in `index.html`
- the email list in `firestore.rules`, then publish the rules again

## Data structure (Firestore)
```
polls/{pollId}
  title, description, type (item|people), style (equal|ranked),
  maxVotes, minVotes, openAt, closeAt, status (auto|open|closed|draft),
  showResults (after_vote|after_close|never), extraLabel, extraRequired,
  oneVotePerDevice, candidates[{id,name,desc,photo}], createdAt, updatedAt
polls/{pollId}/votes/{voteId}   (voteId = "v_" + name|extra in lowercase)
  name, nameKey, extra, choices[candidateId in order], deviceId, createdAt
```

## Notes and limits
- **Names are not verified.** Someone could type another person's name. Use the extra field (Class or Staff ID) and check the voter list before you sign the report. You can remove a suspicious vote from the live dashboard.
- "One vote per device" is stored in the phone's browser. Someone could get around it with incognito mode. The name rule is enforced by the server.
- The vote list (names and choices) can be read by anyone who has the Firebase project ID. For secret ballots, ask for a version that hides names from voters.
- Photos are saved inside the voting document. Keep each voting under about 40 photos.
- Firestore free tier: 50k reads and 20k writes per day. That is enough for school-size votes, but a projector showing live results for hours adds reads.

## Change log
- **2026-12-04 (v5.4)**: Fun **waiting lobby** when no voting is shown: tap-the-panda with speech bubbles (confetti every 10 taps), floating emojis, live clock and date, rotating tips (EN/BM), a **Get ready** name box (auto-filled when voting starts) and a 30-second **Catch the bamboo** mini-game with best score. When you switch a voting on, waiting phones jump in with confetti, a chime and vibration.
- **2026-12-04 (v5.3)**: **Votes per phone/device** setting (1, 2, 3, 5, 10 or Unlimited; default **2**). After voting, a "➕ Vote for another person" button lets the next person use the same phone with their own name. Each name can still vote only once. Shows "This phone has used X of Y votes".
- **2026-12-04 (v5.2)**: If Firebase cannot load, the app now shows an error with a Retry button instead of silently falling back to demo mode. The version and mode (Live/Demo) are shown at the bottom of the ☰ menu.
- **2026-12-04 (v5.1)**: Connected to Firebase project **pandavote** (live mode, demo mode off).
- **2026-12-03 (v5)**: **Show to voters** switch (voters only see the votings you switch on; one voting = straight in; none = waiting screen). Voter flow is now 3 steps: Name → Choose (picks tray, ⓘ details, search) → Confirm (reorder). Admin tabs Shown, All, History, with winner summaries and history CSV export. "My voting history" on each phone. Better phone layout. **Firestore rules updated: publish them again.** Demo data reset (demo key vs_demo_v2).
- **2026-12-03 (v4)**: Renamed to **PandaVote**, with the panda logo in the header, home page, install pop-up and all app icons. Added an "Install the PandaVote app" card on the home page (Android: install prompt; iPhone: Add to Home Screen steps). Cache bumped to vs-v4.
- **2026-12-03 (v3)**: Turquoise theme (app colours, icons, install colour). Service worker cache bumped to vs-v3 so phones get the new look.
- **2026-12-03 (v2)**: English/BM languages, installable phone app (manifest, service worker, icons), header back button, bottom-sheet menu, live leaderboard animation, graph and doughnut tabs, countdown tiles, confetti, vibration, phone voter cards, share button, "new vote" alerts. Fixed initials (e.g. "Year 10" now shows Y10).
- **2026-12-03**: First version (admin, voter, live graph, schedule, final report, CSV, demo mode).
