<div align="center">
  <img src="assets/axiom_icon_transparent.png" alt="Axiom" width="140" />

  # Axiom

  <a href="https://github.com/kshvvvv/AXIOM"><img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=22&duration=2600&pause=900&color=A89AE0&center=true&vCenter=true&width=520&height=40&lines=Plan+your+week.;Protect+your+focus.;Master+the+syllabus.;Study%2C+mastered." alt="Plan your week. Protect your focus. Master the syllabus." /></a>

  <p>
    The study OS for JEE — offline-first, private, and built to feel inevitable.
  </p>

  <p>
    <a href="apk/Axiom-2.0.0.apk"><img src="https://img.shields.io/badge/Download_Android_APK-v2.0.0-6750A4?style=for-the-badge&logo=android&logoColor=white" alt="Download Android APK" /></a>
    &nbsp;
    <a href="https://github.com/kshvvvv/jee_os"><img src="https://img.shields.io/badge/Source-jee__os-181717?style=for-the-badge&logo=github&logoColor=white" alt="Source code" /></a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/version-2.0.0%2B12-1f1f1f?style=flat-square" alt="Version" />
    <img src="https://img.shields.io/badge/platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android" />
    <img src="https://img.shields.io/badge/built-2026--12--29-0A84FF?style=flat-square" alt="Built" />
    <img src="https://img.shields.io/badge/AI_limit-10--15_req%2Fday-FFB020?style=flat-square" alt="AI limit" />
    <img src="https://img.shields.io/badge/storage-local--first-2ea043?style=flat-square" alt="Local-first" />
    <img src="https://img.shields.io/badge/license-proprietary-8b0000?style=flat-square" alt="Proprietary" />
  </p>

  <sub>Built for JEE Main + JEE Advanced. Not another to-do list.</sub>
</div>

<br/>

<div align="center">
  <img src="https://img.shields.io/badge/PLAN-6750A4?style=for-the-badge" alt="Plan" />
  <img src="https://img.shields.io/badge/FOCUS-4A4458?style=for-the-badge" alt="Focus" />
  <img src="https://img.shields.io/badge/MASTER-2B5C8A?style=for-the-badge" alt="Master" />
  <img src="https://img.shields.io/badge/REVIEW-386A20?style=for-the-badge" alt="Review" />
</div>

<br/>

---

## Download

<table>
  <tr>
    <td align="right"><b>Latest</b></td>
    <td><code>v2.0.0+12</code> · "Axiom Material"</td>
  </tr>
  <tr>
    <td align="right"><b>Platform</b></td>
    <td>Android (APK)</td>
  </tr>
  <tr>
    <td align="right"><b>File</b></td>
    <td><a href="apk/Axiom-2.0.0.apk"><b>Axiom-2.0.0.apk</b></a> &nbsp; <sub>89.9 MB</sub></td>
  </tr>
  <tr>
    <td align="right"><b>Built</b></td>
    <td>2026-12-29</td>
  </tr>
  <tr>
    <td align="right"><b>AI limit</b></td>
    <td>10–15 AI requests/day (this build)</td>
  </tr>
</table>

> [!TIP]
> **Updating?** Install the new APK over the existing Axiom/JEE OS app — don't uninstall first, or you'll lose local data.

<br/>

## Why Axiom

Axiom is a personal study operating system for serious JEE prep. It brings your plan, your focus, your revision, and your mistakes into one calm system — so you always know the next right thing to do.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎯 Plan with intent</h3>
      <p>Day & week planner, routines, load guard, and an explainable <b>Next Best Action</b> that tells you what matters now — and why.</p>
    </td>
    <td width="50%" valign="top">
      <h3>⏱️ Protect deep focus</h3>
      <p>Pomodoro/focus sessions, distraction tracking, Study Mode, and home-screen widgets that keep momentum visible.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🧠 Master, don't just study</h3>
      <p>Full JEE syllabus, mock diagnostics, SM-2 spaced repetition for mistakes & flashcards, PYQ tracking, and readiness signals.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🤖 AI that respects your work</h3>
      <p>Companion & planning AI with server-side keys, explicit safety settings, and <b>review-before-apply</b> — no silent changes.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔒 Private by default</h3>
      <p>Local SQLite storage. No account required. Encrypted backup/restore. Your study data stays yours.</p>
    </td>
    <td width="50%" valign="top">
      <h3>✨ Material, but personal</h3>
      <p>Material 3 Expressive design, dynamic color, AMOLED mode, and a UI that feels fast, calm, and deliberate.</p>
    </td>
  </tr>
</table>

<br/>

## How it works

```text
You plan  →  Axiom organizes  →  You focus  →  Axiom tracks & adapts
   │              │                  │                    │
   │              │                  │                    └─ insights, streaks, SRS reviews
   │              │                  └─ Pomodoro / Study Mode / distractions logged locally
   │              └─ day/week schedule, load guard, Next Best Action
   └─ tasks, routines, syllabus, goals (stored in local SQLite)
```

- **Local-first core.** Your planner, syllabus, sessions, mistakes, and settings live in on-device SQLite. The app works without an account.
- **Optional AI, explicit control.** AI features (Companion, Planning, Study Coach) go through a Cloudflare Worker proxy with server-side Gemini keys. Requests are checked with Firebase App Check, and AI actions are review-before-apply — nothing is applied silently.
- **Private by design.** Wellbeing data stays isolated. Context is sent only when the relevant module permission allows it. Backups are passphrase-encrypted.

<br/>

## Under the hood

| Layer | What powers it |
| --- | --- |
| **App** | Flutter (Dart) · Material 3 / M3 Expressive · `dynamic_color` |
| **State & navigation** | Riverpod · go_router |
| **Local data** | SQLite (`sqflite` / `sqlite3`) · encrypted backup/restore · local notifications |
| **AI & backend** | Cloudflare Workers proxy · Gemini · Firebase App Check |
| **Device features** | Home widgets · foreground focus timer · Study Mode (UsageStats) · local audio · QR/pairing |

<br/>

## What's inside

| Area | Highlights |
| --- | --- |
| **Planner** | Day/Week timetable · routines · load guard · week planning drafts · quick-add & batch actions |
| **Focus** | Pomodoro timer · foreground service · session notes · distraction & pause reasons · ambient sound |
| **Academics** | JEE Main + Advanced syllabus · mock diagnostics · mistake → SRS loop · flashcards/formulas · PYQs |
| **Companion** | Chat · memory with permissions · streaming responses · transparency log |
| **Insights** | Streaks · 12-week heatmap · focus windows · estimate-vs-actual · weekly review |
| **Widgets** | Countdown · check-in · revisions · study hours · Material 3 dark surfaces |

<br/>

## Install

1. On your Android phone, download **[`Axiom-2.0.0.apk`](apk/Axiom-2.0.0.apk)**.
2. Tap the downloaded file and allow installs from your browser/file manager if Android asks.
3. Open Axiom and finish the first-run setup.

<details>
<summary><b>Updating from a previous version</b></summary>
<br/>
Install the new APK over the existing app (same package). Your local data is preserved. Do <b>not</b> uninstall first unless you intentionally want a clean slate.
</details>

<details>
<summary><b>Windows builds</b></summary>
<br/>
Windows desktop packages will be published in <code>windows/</code> when ready. Source builds are available from the main repo.
</details>

<br/>

## Source

This repository hosts **release binaries only**.

- Source code & development: **[kshvvvv/jee_os](https://github.com/kshvvvv/jee_os)**
- Issues & roadmap: tracked in the source repo

<br/>

## License

Copyright &copy; 2026 **kshvvvv**. All rights reserved.

The binaries in this repository are proprietary. You may download and use an official release for personal, non-commercial use.
No permission is granted to copy, modify, redistribute, reverse engineer, or exploit the releases. See [`LICENSE`](LICENSE).

---

<div align="center">
  <img src="assets/axiom_icon_transparent.png" alt="Axiom" width="44" />
  <br/>
  <sub><b>Axiom</b> — study, mastered.</sub>
  <br/>
  <sub>© 2026 kshvvvv</sub>
</div>
