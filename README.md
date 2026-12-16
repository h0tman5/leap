<p align="center">
  <img src="docs/banner.png" alt="Leap: know when to push and when to rest" width="100%">
</p>

<p align="center">
  <a href="../../releases/latest"><b>Download the APK</b></a> ·
  <a href="#getting-started">Get started</a> ·
  <a href="#features">Features</a> ·
  <a href="#accuracy-honestly">Accuracy</a>
</p>

---

**Leap** turns the heart-rate, sleep and HRV data from an **Amazfit Helio Strap** (or another watch or ring through Health Connect) into three daily scores, and tells you what to do with them. With only a phone, the journal, breathing, sounds, logs and weather still work.

| | |
|---|---|
| 🟢 **Recovery** 0–100% | overnight HRV, resting heart rate, breathing and sleep, compared with *your* normal |
| 🔵 **Sleep** | what you slept vs. what you needed, sleep debt, stages, consistency |
| 🟣 **Strain** 0–21 | minute-by-minute heart rate, plus every workout |

Then it helps you **change one small thing at a time**: each week it looks back, shows what lined up with your better days, and gives you one thing to try.

No account. No subscription. No server of its own. Leap scores your data on your phone. [PRIVACY.md](PRIVACY.md) lists the few things that can leave it.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/screens/accuracy_dark.png">
    <img src="docs/screens/accuracy.png" width="100%" alt="179 days the model never saw: Leap's recovery prediction against Whoop's own score, average error 5.97 points, 87% in the same zone">
  </picture>
</p>

<p align="center">
  <img src="docs/screens/home.jpg" width="24%" alt="Home: Leap Age, weather and recovery">
  <img src="docs/screens/recovery.jpg" width="24%" alt="Recovery and what moved it">
  <img src="docs/screens/train.jpg" width="24%" alt="Strain today and a suggested session">
  <img src="docs/screens/trends.jpg" width="24%" alt="Trends and the month">
</p>
<p align="center">
  <img src="docs/screens/breathe.jpg" width="24%" alt="Breathing exercises">
  <img src="docs/screens/leap_age.jpg" width="24%" alt="Leap Age and what drives it">
  <img src="docs/screens/peak_flow.jpg" width="24%" alt="Peak flow log">
  <img src="docs/screens/phone_only.jpg" width="24%" alt="Home with only a phone">
</p>
<p align="center"><sub>Screens show made-up demo data. The accuracy figures come from one real Whoop export.</sub></p>

## Features

**Change one small thing at a time**
- **Your week**: how it went, what lined up with your better days, and one small thing to try. It comes from your own history: a clue, not proof
- **One tap to start it**. The next look back says what came of it. No shame when a week is hard

**Every day**
- **Home**: your recovery and one call for the day ("push", "steady" or "rest") with a strain target
- **Morning page**: last night, the day ahead and what to do first
- **Calm mode**: one thing at a time. Built to cut down on compulsive checking
- **Weather**: rain, air, what to wear, and severe weather alerts in the US
- **Live heart rate**: a beating bpm pill on every screen while Leap is open, and a Live page with zone, calories per minute, energy and more
- **Any heart-rate device**: stream from the Helio Strap, or pick any chest strap or arm band that speaks the standard Bluetooth heart-rate service. Chest straps also give beat-to-beat timing, and with one Leap shows live HRV
- **Breathe**: paced breathing that measures how far your heart rate swings with each breath, before and after
- **Sounds** for sleep, focus and calm
- Three themes (Dark, True black, White), a home-screen widget and a share card

**Training**
- **Today's session**: a suggested workout from your recovery, your last 7 days' load and the sports you actually do
- **Live workouts**: strain builds in real time, heart-rate zones, keeps going with the screen off
- Workout history with names, effort and notes

**Sleep**
- Sleep planner: tonight's need from your debt and today's strain, bedtime options and a wake alarm that can also buzz the strap
- Tomorrow forecast: move the bedtime slider, see the predicted recovery
- Naps, sleep edits, 7-night stats, calendar

**Insights**
- Journal with habit impact: which habits actually move your recovery
- Experiments: test one change (say, magnesium) on balanced on/off days
- Weekly report, Trends you can scrub with a finger, Leap Age
- **Build your own score** from 11 inputs, and check whether it means anything
- Optional AI coach (Grok, Claude, ChatGPT or Gemini) with your own key

**Health extras**
- Logs for medication, food and blood pressure
- Overnight blood oxygen and finger-oximeter spot checks
- Peak-flow tracking with asthma-plan zones (imports the ePEF app)
- Health Connect both ways: send your nights and workouts out, or read another wearable in
- An encrypted backup on your phone every day

## How it works

```
Helio Strap ──▶ Gadgetbridge ──▶ exported database ──▶ Leap
                (open-source        (a folder on          (reads it, scores it,
                 companion app)       your phone)            shows it)

Other watch / ring ──▶ its own app ──▶ Health Connect ──▶ Leap
```

Leap never talks to Amazfit's servers. It reads the database that [Gadgetbridge](https://gadgetbridge.org) exports and asks Gadgetbridge to sync each time you open it. Live heart rate uses the strap's standard Bluetooth heart-rate signal.

## Getting started

1. **Download** the latest `Leap-vX.Y.Z.apk` from [Releases](../../releases/latest) and install it (Android 8.0+; allow "install unknown apps" for your browser or file manager).

**With a Helio Strap**

2. Pair the strap with **Gadgetbridge** (you need the strap's auth key; see the Gadgetbridge docs for Zepp OS devices).
3. In Gadgetbridge: turn on **auto-export** of the database to a folder, and turn on the **Intent API** sync and export triggers. For the wake buzz on the strap, also allow debug commands.
4. In Leap: pick **Amazfit or Helio strap** in the setup and choose that export folder. Later it is under **You → Strap**.
5. Wear the strap for about a week; recovery needs a baseline. (On first open, Leap shows this setup as a checklist and ticks steps off as you go. A first habit starts right away; your own #1 lever comes after about 3 weeks.)

**With another watch or ring**

2. Let your device's app (Samsung Health, Google Health, Oura, Garmin…) share with **Health Connect**. In Google Health, which was Fitbit, it is under **Connections → Partner apps**.
3. In Leap: pick **Another watch or app** in the setup, or open **You → Watch and health data** later, and allow the permissions (allow "past data" for more than 30 days).
4. Leap shows what it found for each metric. Scores settle after about two weeks.

Have a Whoop export? Import the ZIP in Settings to keep your history and personalise the scores.

## Stay updated

[Obtainium](https://github.com/ImranR98/Obtainium) can install new versions for you. Add this address to it: `https://github.com/h0tman5/leap`. An update installs over the old version and keeps your data.

## Accuracy, honestly

- Leap's formulas were fitted on a long run of real Whoop data and checked on months the fit never saw.
- The Helio Strap's HRV reads about 15% below Whoop's; Leap corrects for it. Resting heart rate matches.
- The strap misses some awake time and deep sleep. Leap corrects awake time and *estimates* deep sleep, labelled as an estimate.
- Other wearables: Leap uses each device's own numbers, with no corrections, against your own normal. HRV and sleep stages differ most between brands.
- Live HRV is not possible **with the Helio Strap**: it sends heart rate about once a second, without beat-to-beat timing. Pair a chest strap instead (Settings → Live heart rate from) and Leap reads real beat-to-beat intervals, so live HRV works.
- The strap keeps only a few weeks of data. Sync at least every 2–3 days.

## Privacy

- Leap has no account and no server of its own. There are no ads and no trackers.
- The Coach is off until you add your own AI key. Then it sends what it needs to the AI company you picked.
- Weather sends a rough place and no health data.

The full list is in [PRIVACY.md](PRIVACY.md).

## Feedback

Found a bug or have an idea? [Open an issue](../../issues). Device reports (which strap or watch, what works, what doesn't) are especially welcome.

## Disclaimer

Leap is free to download and use. The app's source code is not public. See [LICENSE](LICENSE) and [PRIVACY.md](PRIVACY.md). Leap is an independent project and **not a medical device**. Don't use it to diagnose or treat anything. It is not affiliated with or endorsed by WHOOP, Amazfit / Zepp Health or Gadgetbridge; those names only describe compatibility.

## Credits

- [Gadgetbridge](https://gadgetbridge.org) does the hard work of talking to the strap
- [Haze](https://github.com/chrisbanes/haze) for frosted-glass blur
- [Manrope](https://fonts.google.com/specimen/Manrope) typeface
