<p align="center">
  <img src="public/icons/icon-192.png" width="96" alt="BCNY Board icon" />
</p>

<h1 align="center">BCNY Board</h1>

<p align="center">
  An installable leaderboard app for the teens I tutor at The Boys' Club of New York.<br/>
  Students check their rank from their home screen; the teacher hands out points and posts announcements. Runs entirely on Firebase's free tier.
</p>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-18-149eca?logo=react&logoColor=white" />
  <img alt="Vite" src="https://img.shields.io/badge/Vite-5-646cff?logo=vite&logoColor=white" />
  <img alt="Firebase" src="https://img.shields.io/badge/Firebase-Auth%20%7C%20Firestore%20%7C%20Hosting-ffca28?logo=firebase&logoColor=black" />
  <img alt="PWA" src="https://img.shields.io/badge/PWA-installable-5a0fc8?logo=pwa&logoColor=white" />
</p>

---

## Why I built it

I tutor in BCNY's Teens & Explorers program, and points are how we keep sessions fun and competitive. Tracking them on paper meant the kids only knew where they stood when I read the list out loud. I wanted something they could open themselves, on their own phones, with no app store involved, and a way for me to reach the whole group without a group chat.

## Features

**Students**
- Sign up with just a **username, first name + last initial, and password**. No email, so the app collects no student contact info
- See their rank front and center, the points gap to the person above them, a top-3 podium, and the full board
- Live updates: the board changes the moment points are awarded
- Install to the home screen on iPhone or Android, with guided instructions per platform
- **Homework:** log how many assignments they finished on a day, with photo proof from the camera or a screenshot
- **Prize:** pick what they want if they finish top 3 (up to $50 for 1st/2nd, $25 for 3rd), with a store link, name, price, or picture
- Announcements tab with an unread badge that stays in sync across their devices, plus an in-app alert when something is posted while the app is open

**Teacher**
- **Board:** one-tap −1 / +1 / +5, or custom amounts with a private reason and per-student history
- **Homework:** review submissions with their proof photos, then approve (points go straight onto the board) or mark not approved
- **Prizes:** every student's picks next to their current rank, top 3 highlighted, with links to the items
- **Students:** everyone who has signed up, with search; choose who appears on the leaderboard
- **Announce:** post a message to every student's Announcements tab, and delete old ones

## Architecture

```mermaid
flowchart LR
  subgraph Phone["Student / teacher phone (PWA)"]
    UI[React app] --- SW[Service worker<br/>install + offline shell]
  end
  UI -- "username / email sign-in" --> AUTH[Firebase Auth]
  UI <-- "realtime listeners" --> FS[(Firestore)]
  HOST[Firebase Hosting] -- "serves app" --> Phone
  RULES{{Security rules}} -.guards.- FS
```

There's no custom backend. All business logic runs in the client, and Firestore security rules are the trust boundary, which keeps the whole app on Firebase's free Spark plan.

| Collection | Contents | Who can read | Who can write |
|---|---|---|---|
| `users/{uid}` | name, email, photo, last-read announcement time | that user, teacher | that user (whitelisted fields only) |
| `leaderboard/{uid}` | display name, photo, points | any signed-in user | teacher |
| `pointsLog/{id}` | delta, reason, timestamp | teacher | teacher (append-only) |
| `homework/{id}` | day, count, note, status, points awarded | that student, teacher | that student creates (pending), teacher reviews |
| `homeworkProof/{id}` | compressed proof photos | teacher | that student creates; deleted after review |
| `prizes/{uid}` | prize picks for the current cycle | that student, teacher | that student |
| `announcements/{id}` | title, body, author, time | any signed-in user | teacher |
| `teachers/{email}` | marks an account as a teacher | that teacher | nobody (set in console) |

## Engineering notes

A few problems that took more than the obvious solution:

- **No student emails.** Firebase Auth needs an email-shaped id, so a username maps to an address under the project's own `firebaseapp.com` host, which has no mailboxes. Students never see it, nothing can be delivered there, and nobody can hijack an account through a reset email. Teachers sign in with their @bcny.org email and a password, and are approved by account ID.

- **Security lives in the rules, not the UI.** Role checks in React only decide which screens to show. Firestore rules enforce everything: students can't change points even with devtools open, profiles accept only whitelisted fields, points must be non-negative integers, and the point log is append-only. Teacher access requires an entry in a `teachers` collection that the app itself can't write to, pinned to the teacher's exact account ID, so nobody can claim a teacher's email by signing up with it. Choosing "Teacher" on the login screen is a request, not a grant.
- **Unread badges without a server.** Each student's profile stores when they last opened Announcements. The badge compares that to post timestamps, so reading on one device clears it everywhere. Server-timestamp estimates keep it correct even before a write is confirmed.
- **Race-free points.** Point changes run in a Firestore transaction that clamps at zero and writes the log entry atomically, so two quick taps never lose an update.
- **Photos without paid storage.** Firebase Storage needs the paid plan, so photos are resized and re-encoded on the phone to fit inside a Firestore document's 1 MB limit, kept in a separate collection so lists stay light, and deleted once a teacher reviews them.
- **Free-tier by design.** Push notifications would require Cloud Functions (paid plan), so announcements live in an in-app feed instead. A conscious tradeoff for a nonprofit program.
- **Works offline.** Firestore's persistent cache plus a network-first app shell mean the board still opens with no signal.

## Project structure

```
src/
  App.jsx            auth state, role routing
  Login.jsx          student username / teacher email sign-in, sign-up, reset
  StudentHome.jsx    rank hero, podium, board, announcements feed
  TeacherHome.jsx    Board / Students / Announce tabs
  Leaderboard.jsx    shared board + podium, realtime hook
  DeviceCards.jsx    install-to-home-screen prompt
  pwa.js             service worker registration, platform checks
  firebase.js        Firebase init, teacher check
public/sw.js         installability + offline cache
firestore.rules      access control
```

## Run your own

<details>
<summary>Setup steps (about 10 minutes, free)</summary>

1. Create a Firebase project. The free **Spark** plan is all you need.
2. Add a **Web app**. Copy `.env.example` to `.env.local` and fill in the config.
3. **Authentication:** enable Email/Password (no other providers needed).
4. **Firestore:** create a database in production mode.
5. **Add teachers:** each teacher picks **Teacher → Sign up** with their `@bcny.org` email. The app then shows their **account ID**. In Firestore, create a document in the `teachers` collection whose ID is their email in lowercase, with a string field `uid` set to that account ID. Only that exact account gets teacher access.
6. Deploy:
   ```bash
   npm install
   npm i -g firebase-tools && firebase login
   firebase use --add
   npm run deploy
   ```

**Good to know**
- Start a new prize cycle by changing `CYCLE` in `src/config.js` and redeploying; old picks stop showing. Teachers can also clear all picks from the Prizes tab.
- Drop the organization's logo at `public/bcny-logo.png` and it appears on the login screen (shown in white on the blue header). Without it, the org name shows as text.
- Removing a student from the board erases their points.
- `npm run dev` runs everything locally against your Firebase project.

</details>

## Roadmap

- Optional push notifications via a free serverless function
- Badges and point categories
- Seasons: weekly or monthly resets with an archive of past winners
- Bulk awards for the whole group after an activity

## Author

**Maximus Bhuiyan**: Columbia 3-2 Pre-Engineering student at CUNY Queens College, tutor at The Boys' Club of New York, and co-founder of Fragmnt NYC.
