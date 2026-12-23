# Apps

Two offline Android apps I design and build in my own time. The source code is private. This repository holds demo videos, screenshots and demo APKs you can install.

| App | What it does | Status | Try it |
| --- | --- | --- | --- |
| [galla-book](#galla-book) | A credit and payment book for grain traders. It follows every truck from dispatch to payment, in English and हिन्दी. | v0.6.0, in testing | [Download APK](https://github.com/abhijeet-chatterjee/apps/releases/download/demo-2026-12-23/galla-book-0.6.0-demo.apk) |
| [LaneScore](#lanescore) | A ball-by-ball cricket scorer for street and gully matches, with house rules, Undo and PDF scorecards. | v0.1.0, pre-release | [Download APK](https://github.com/abhijeet-chatterjee/apps/releases/download/demo-2026-12-23/lanescore-0.1.0-demo.apk) |

Neither app is on the Play Store yet, and neither has outside users yet.

The demo videos play in your browser. This page is also available as a website: [abhijeet-chatterjee.github.io/apps](https://abhijeet-chatterjee.github.io/apps/).

---

## galla-book

<p align="center">
  <a href="https://abhijeet-chatterjee.github.io/apps/media/galla-book/demo.mp4"><img src="media/galla-book/demo.gif" width="300" alt="galla-book demo: dashboard, new dispatch, unloading date, part payment, party khata and Hindi"></a>
  <br>
  <sub>The GIF runs at 2.5× speed. <a href="https://abhijeet-chatterjee.github.io/apps/media/galla-book/demo.mp4"><b>Watch the full demo at normal speed (1:33, MP4)</b></a></sub>
</p>

### The problem

Grain traders in Indian mandis sell truckloads of wheat, rice and paddy to mills on credit. The credit period starts when the truck is unloaded at the mill, not when it leaves, so every bill ends up with its own due date. The trader, or the munim who keeps the books, has to track which truck reached when, what each party still owes and whom to call today. Across dozens of trucks and parties, part payments and overdue bills are easy to miss.

### What galla-book does

- Records each dispatch: party, commodity (Jins), quantity, bill amount, and invoice and vehicle numbers.
- Starts the credit clock on the unloading date and shows the due date (unloading date + credit days) before you save.
- Shows what is due today and what is overdue, and totals the money pending overall, by commodity and by party.
- Records full and part payments without changing the original bill. Each party gets a khata (ledger) where billed = received + pending.
- Drafts a WhatsApp reminder for the most overdue bill, which you check before it opens in WhatsApp.
- Backs everything up to an Excel (`.xlsx`) file.
- Works fully in English and हिन्दी, on phone, tablet and desktop.

### What the demo shows

| Time | What you see |
| --- | --- |
| 0:00 | The dashboard: 1 bill due today, 3 overdue, total pending, in-transit bills and pending by commodity |
| 0:17 | A new dispatch to Sharma Rice Mills: 320 quintal of rice for ₹6,40,000. It is saved as "in transit" because its credit clock hasn't started. |
| 0:38 | Truck SRM-202 is unloaded on 14 Nov with 30 credit days, and the app shows the due date, 14 Dec 2026, before saving |
| 0:59 | Gupta Flour Mills pays ₹2,00,000 against a ₹4,50,000 bill, and the app shows ₹2,50,000 still pending |
| 1:12 | The khata for Gupta Flour Mills: total billed, received and pending |
| 1:24 | The whole app switches to हिन्दी |

### Screenshots

<table>
  <tr>
    <td align="center"><img src="media/galla-book/1-dashboard.png" width="220" alt="Dashboard with due and overdue bills"><br><sub>Dashboard</sub></td>
    <td align="center"><img src="media/galla-book/2-new-dispatch.png" width="220" alt="New dispatch form"><br><sub>New dispatch</sub></td>
    <td align="center"><img src="media/galla-book/3-due-date.png" width="220" alt="Unloading date with the due date preview"><br><sub>Due date preview</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="media/galla-book/4-part-payment.png" width="220" alt="Recording a part payment"><br><sub>Part payment</sub></td>
    <td align="center"><img src="media/galla-book/5-party-khata.png" width="220" alt="Party khata with billed, received and pending totals"><br><sub>Party khata</sub></td>
    <td align="center"><img src="media/galla-book/6-hindi.png" width="220" alt="Dashboard in Hindi"><br><sub>हिन्दी</sub></td>
  </tr>
</table>

### How it's built

- **Offline by design.** React 19 and TypeScript, with data kept on the device in IndexedDB (through Dexie). There is no server and no login. The Android app is a Capacitor 8 build whose release version has no internet permission, so a trader's books never leave the phone.
- **Money is stored in whole paise**, never as decimals, so totals can't drift by a paisa.
- **Layered code.** The business rules (due dates, overdue, part payments) are plain TypeScript with no UI or database code. Lint rules stop one layer from reaching into another and block network calls.
- **Tested.** 3,027 unit tests in 148 files pass, and there are 48 end-to-end test files. The date logic is also tested in two time zones, India and US Pacific, because due dates are where off-by-one-day bugs hide.
- **Small.** The production web build is 194.6 kB gzipped, under the project's 300 kB budget.

### About this recording

Recorded on an Android 16 emulator using the app's test build, which has the same screens as the release build plus a switch that loads sample data. All parties, amounts and phone numbers are made up. The app's date is set to 15 Nov 2026 so that the due and overdue states show. White dots mark each tap.

---

## LaneScore

<p align="center">
  <a href="https://abhijeet-chatterjee.github.io/apps/media/lanescore/demo.mp4"><img src="media/lanescore/demo.gif" width="300" alt="LaneScore demo: match setup, ball-by-ball scoring with Undo, chase, result, scorecard, PDF and player stats"></a>
  <br>
  <sub>The GIF runs at 2.5× speed. <a href="https://abhijeet-chatterjee.github.io/apps/media/lanescore/demo.mp4"><b>Watch the full demo at normal speed (2:22, MP4)</b></a></sub>
</p>

### The problem

Gully cricket runs on house rules: one-tip-one-hand catches, last man stands, re-bowled wides, no LBW. The score usually lives on paper or in someone's head, so one missed ball or a disputed wicket and nobody trusts the total.

### What LaneScore does

- Sets up a match: teams, saved or new players, a rule preset (Standard or Gully, or your own), overs, venue and toss.
- Scores ball by ball: runs, wides, no-balls, byes and wickets, including gully dismissals like one-tip-one-hand, with the fielder and the next batter.
- Fixes mistakes with Undo.
- Follows the chase with the target, balls left and required run rate.
- Locks a finished match so the record can't be changed.
- Builds a full scorecard with batting, bowling, fall of wickets, an over-by-over log and a Man of the match rating.
- Shares the result as a 1080 × 1350 PNG card or a multi-page A4 PDF.
- Keeps match history and lifetime stats for every player, with a manual backup to a file.

### What the demo shows

| Time | What you see |
| --- | --- |
| 0:00 | A new match: two teams of three, the Gully preset, 2 overs, a venue and the toss |
| 0:27 | Picking the openers and the opening bowler |
| 0:29 | Scoring: a wide, a catch with the fielder recorded, the new batter and a change of bowler |
| 0:50 | Over 2, with a mis-tapped four fixed by Undo |
| 1:01 | The chase: target 30, with balls left and the required run rate |
| 1:28 | The result (Lane Lions won by 7 runs), then Finish & lock |
| 1:33 | The scorecard: Man of the match, batting, bowling, fall of wickets and the over-by-over log |
| 1:46 | The PDF scorecard, including the rules the match was played under |
| 2:04 | Match history and one player's lifetime stats |

### Screenshots

<table>
  <tr>
    <td align="center"><img src="media/lanescore/1-openers.png" width="220" alt="Choosing openers and the opening bowler"><br><sub>Openers</sub></td>
    <td align="center"><img src="media/lanescore/2-gully-rules-wicket.png" width="220" alt="Wicket types, including one tip one hand"><br><sub>Gully dismissals</sub></td>
    <td align="center"><img src="media/lanescore/3-live-chase.png" width="220" alt="Live scoring during the chase"><br><sub>Live chase</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="media/lanescore/4-scorecard.png" width="220" alt="Final scorecard with Man of the match"><br><sub>Scorecard</sub></td>
    <td align="center"><img src="media/lanescore/5-pdf-export.png" width="220" alt="A4 PDF scorecard preview"><br><sub>PDF export</sub></td>
    <td align="center"><img src="media/lanescore/6-player-stats.png" width="220" alt="Lifetime player statistics"><br><sub>Player stats</sub></td>
  </tr>
</table>

### How it's built

- **Native Android.** Kotlin and Jetpack Compose. The scoring engine is a separate pure-Kotlin module with no Android code, so it can be tested on its own.
- **Every ball is an event.** The app stores the list of deliveries and rebuilds the score, scorecard and stats from that list. Undo removes the last delivery and rebuilds, so the score always matches the ball-by-ball log. After an Undo, rebuilding a full 50-over match (700 events) takes 0.46 ms at p95.
- **Versioned scoring logic.** Each match records the rules and scoring-logic version it was played under (the PDF shows "Rules version 2 · replay version 6"), so old matches keep their results when the logic changes.
- **Built-in exports.** The PNG card is drawn with Android's Canvas and the PDF with `PdfDocument`. Each preview also has a text version for screen readers.
- **Local only.** Matches are saved in SQLite on the phone. The build in this video asks for no Android permissions, not even internet.
- **Tested.** 233 engine tests in 39 test classes pass with no failures.

### About this recording

Recorded on an Android 16 emulator from a debug build. The teams and players are made up. White dots mark each tap. LaneScore is a working name, and the app is pre-release: QA is still in progress.

---

## Downloads

Demo APKs for Android 8 and later, from the [Releases](https://github.com/abhijeet-chatterjee/apps/releases/tag/demo-2026-12-23) page:

| App | Download | SHA-256 |
| --- | --- | --- |
| galla-book 0.6.0 | [galla-book-0.6.0-demo.apk](https://github.com/abhijeet-chatterjee/apps/releases/download/demo-2026-12-23/galla-book-0.6.0-demo.apk) (1.6 MB) | `ef3d6fc58fb343931161d23e447663d3edfa988c53c32334c3c2baa7f09db600` |
| LaneScore 0.1.0 | [lanescore-0.1.0-demo.apk](https://github.com/abhijeet-chatterjee/apps/releases/download/demo-2026-12-23/lanescore-0.1.0-demo.apk) (11.7 MB) | `a76a00fda15551a3b04a55389099f5ad1f8eb38fc2e958e8b7f2b33946872706` |

The galla-book demo build needs internet: it backs up what you enter to the developer's Google Sheet each night. LaneScore works fully offline.

## Source code

Both repositories are private. I'm happy to walk through the code, the architecture and the tests in an interview.

## How I build

Both apps are built spec-first: a product spec, design handoff, architecture decision records and a test plan come before the code. I direct AI coding agents in separate product, design, build and QA roles, and review their work against those documents.

<sub>Test counts and timings were measured on 23 Dec 2026 (galla-book `ab8a11e`, LaneScore `bc6d14e`).</sub>
