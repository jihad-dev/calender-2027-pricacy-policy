# Calendar 2027

An offline Android calendar for 2027 that shows **English (Gregorian), Bangla and Hijri** dates together, with holidays and your own events. Built with Kotlin and Jetpack Compose. No backend, no account, no internet needed.

## Features

- Month view with Gregorian, Bangla and Hijri dates in every day cell
- Day details: full date in all three systems, holidays, your events
- Year view of all 12 months
- Holiday list with filters (All, Government, Religious, National)
- Date converter between the three calendars
- Custom events with reminders (stored on device)
- Home screen widgets (small and medium)
- Languages: বাংলা, English, العربية (with RTL)
- Light, dark and system themes
- Settings: week start day, Hijri date adjustment (-2 to +2 days), numeral style (Bangla, English, Arabic-Indic)

## Tech stack

| Area | Choice |
|---|---|
| Language / UI | Kotlin, Jetpack Compose, Material 3 |
| Architecture | MVVM, StateFlow, Navigation Compose, Hilt |
| Storage | Room (events), DataStore (settings) |
| Widgets / reminders | Jetpack Glance, WorkManager |
| Hijri dates | `java.time.chrono.HijrahChronology` (Umm al-Qura) |
| minSdk | 26 |

## Project structure

```
app/src/main/
  java/.../data/      Room, DataStore, holiday repository
  java/.../domain/    date logic (Gregorian, Bangla, Hijri), models
  java/.../ui/        screens, components, theme
  java/.../widget/    Glance widgets
  java/.../util/
  assets/holidays_2027.json
```

## Getting started

1. Clone the repo and open it in the latest stable Android Studio.
2. Let Gradle sync, then run on a device or emulator (Android 8.0 / API 26 or higher).
3. Run the date tests before changing anything in `domain/`:

```bash
./gradlew test
```

## Where the dates come from

Dates must match official sources, so each calendar has its own:

| Data | Source | Notes |
|---|---|---|
| Government holidays | Public Administration Ministry notification of 5 Nov 2026 | Stored in `holidays_2027.json`, never computed |
| Bangla dates | Bangla Academy revised calendar rules | Boishakh to Ashwin 31 days; Kartik to Chaitra 30 days; Falgun 29 days (30 in a Gregorian leap year); 1 Boishakh = 14 April |
| Hijri dates | Umm al-Qura via `HijrahChronology` | Plus a user adjustment; the default is +1 for Bangladesh |

Moon-dependent dates (Eid, Shab-e-Barat, Shab-e-Qadr, Ashura, Eid-e-Miladunnabi, Buddha Purnima) are marked `"tentative": true` in the holiday JSON. Update them after the official moon-sighting announcement.

### Test anchors

These must always pass:

```
Bangla
2027-01-15 = 1 Magh 1433        2027-02-14 = 1 Falgun 1433
2027-02-21 = 8 Falgun 1433      2027-03-15 = 1 Chaitra 1433
2027-03-26 = 12 Chaitra 1433    2027-04-14 = 1 Boishakh 1434
2027-12-16 = 1 Poush 1434

Hijri (Umm al-Qura, adjustment 0)
2027-02-08 = 1 Ramadan 1448     2027-03-09 = 1 Shawwal 1448
2027-05-16 = 10 Dhul Hijjah 1448   2027-06-06 = 1 Muharram 1449

Bangladesh (adjustment +1)
Eid ul-Fitr = 2027-03-10        Eid ul-Adha = 2027-05-17
```

Hijri events are generated for both Hijri years that overlap 2027 (1448 and 1449), so an event such as 27 Rajab can appear twice.

## Updating holidays

1. Open the official gazette PDF from the Public Administration Ministry.
2. Edit `app/src/main/assets/holidays_2027.json` (fields: `date`, `name_bn`, `name_en`, `name_ar`, `type`, `tentative`).
3. Do not guess lunar Hindu and Buddhist dates. Leave a `TODO` until the gazette confirms them.

## Monetization (optional)

AdMob and Google Play Billing live behind interfaces and are disabled by default. If you enable them, keep the Advertising and Purchases sections in the privacy policy and add the required permissions.

## Privacy

The app collects no personal data. Events, notes and settings stay on the device. See [`privacy-policy.html`](privacy-policy.html).

To host it for free with GitHub Pages: push `privacy-policy.html` to your repo, then go to **Settings → Pages**, choose your branch and the root folder, and use the resulting URL in Google Play Console under **App content → Privacy policy**.

## License

Add your license here (for example MIT), or state that all rights are reserved.
