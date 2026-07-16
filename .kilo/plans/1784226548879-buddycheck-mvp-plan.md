# BuddyCheck – Implementierungs-Blaupause (Voll-MVP)

## Ziel
Eine Flutter-App (iOS + Android) mit Firebase-Backend, die User täglich um 6:00 Uhr
random mit einem Buddy für 24h verpartnert. Fokus: Ziel setzen → Chatten/Check-in →
Streak. Free-Tier mit sanfter Werbung, Premium via RevenueCat werbefrei.

## Bestätigte Design-Entscheidungen
- **Scope:** Voll-MVP (Flutter-Client + Firebase).
- **Matching:** Tages-Pool, Cron um 6:00 Uhr paart random (gefiltert nach Sprache/Zeitzone).
  Späte Joiner warten bis zum nächsten 6-Uhr-Cron.
- **Odd-User:** Fallback auf **Bot-Buddy** (vordefinierte Check-in-Prompts), damit jeder einen Partner hat.
- **Free/Paid:** Free = 1 Match/Tag + Werbung am Matchscreen. Premium (4,99 €/Monat, RevenueCat)
  = unbegrenzte Buddys, Farbthemen, Stamm-Buddy-Modus, werbefrei.
- **Identität:** Firebase Anon-Auth + eindeutiger **Buddy-Pass-Code** pro User. Einladung via
  Deeplink/Code verknüpft beide Accounts temporär (1 Woche Premium für beide).

## Architektur

### Firebase-Projekt
- Firebase Auth: `signInAnonymously()` beim Erststart.
- Firestore als primäre DB.
- Cloud Functions (scheduled, `functions/v2` + `scheduler`): `dailyMatch` um 6:00 UTC (pro Zeitzone-Slot).
- FCM für Push bei neuem Match und Check-in.
- (Optional) Remote Config für Werbe-Frequenz & Feature-Flags.

### Datenmodell (Firestore)
```
users/{uid}
  uid, passCode, language, timezone, fcmToken,
  isPremium, premiumUntil, createdAt,
  currentStreak, longestStreak, lastMatchDate

pools/{YYYY-MM-DD}            // Tages-Pool, nach language+timezone partitioniert
  members: [uid...]
  status: "open" | "matched"

matches/{matchId}
  uidA, uidB, date, language, expiresAt (=date+24h),
  isBot (B=False), botScriptRef (wenn isBot)

chats/{matchId}/messages/{msgId}
  senderUid, text, createdAt, type ("text" | "checkin" | "win" | "system")

goals/{matchId}
  uidA_goal, uidB_goal, setAt

buddyPasses/{code}
  inviterUid, invitedUid, claimedAt, rewardUntil
```

### Cloud Function `dailyMatch`
1. Pro `language+timezone`-Bucket: lese `pools/{date}` members.
2. shuffle; paare aufeinanderfolgend; bei ungerader Anzahl → letzter bekommt Bot-Buddy
   (schreibe `matches` mit `isBot=true`, `botScriptRef`).
3. Setze `users.{uid}.lastMatchDate`, erstelle `chats`, sende FCM an beide.
4. Markiere `pools.{date}.status = "matched"`.
5. Cron via `scheduler` mit Timezone-Slots (z. B. je kontinentaler Zeitzone ein Job).

### Bot-Buddy
- Collection `botScripts` mit Tages-Prompts (z. B. „Hast du dein Ziel erreicht? 💪“).
- Cloud Function antwortet auf User-Check-in mit kuratiertem Prompt; keine echte KI nötig.

## Flutter-Client (lib/)
- `main.dart` – Firebase init, Router, Theme (Free/Premium-Themes).
- `features/auth/` – anon sign-in + PassCode-Erzeugung/Local-Store.
- `features/goals/` – DailyGoalScreen (Ziel eingeben, vor 6-Uhr-Cron).
- `features/match/` – MatchScreen (zeigt Buddy, sanfte Ad-Platzierung im Free-Tier via Banner).
- `features/chat/` – ChatScreen (nur Text/Check-in/Win, 24h-Timer, Auto-Delete UI nach expiresAt).
- `features/streak/` – StreakWidget + Sharepic (365-Tage-Streak via `screenshot` + `share_plus`).
- `features/premium/` – RevenueCat-Integration (`purchases_flutter`), Paywall, Entitlement-Gating.
- `features/invite/` – Buddy-Pass generieren/teilen (`share_plus`) + Deeplink-Claim (`uni_links`/`app_links`).
- `services/` – firestore, fcm, revenuecat, remote_config Wrapper.
- `widgets/` – wiederverwendbare UI (Streak, AdBanner, CheckinButton).

### Wichtige Flows
- **Onboarding:** anon login → PassCode erstellen → Ziel für heute setzen → „Wartet auf 6-Uhr-Match“.
- **Daily:** Push bei Match → Chat öffnen → Check-in senden → Win-Emoji → Streak++ bei beidseitigem Check-in.
- **Expiry:** nach 24h Chat schreibgeschützt, dann lokal ausgeblendet (Server behält für Analytics minimal).
- **Invite:** Buddy-Pass teilen → Freund claimt Code → beide 7 Tage Premium (Cloud Function verifiziert).

## Dependencies (pubspec.yaml)
`firebase_core, firebase_auth, cloud_firestore, firebase_messaging, firebase_functions,
purchases_flutter, app_links, share_plus, screenshot, google_mobile_ads (oder Admob-Banner),
flutter_local_notifications, provider/riverpod (State), intl (Zeitzonen).`

## Risiken / Hinweise
- **DSGVO:** Anon-Auth + keine Pflicht-Profile; Chat nach 24h serverseitig löschen (TTL-Rule).
  Datenschutzhinweis im Onboarding.
- **6-Uhr-Cron pro Zeitzone:** mehrere Scheduler-Jobs oder einen Job, der Buckets iteriert.
- **Werbung:** AdMob-Account & Consent (EU) nötig; vorerst sanfter In-App-Hinweis statt AdMob falls nicht verfügbar.
- **RevenueCat:** iOS/Android Store-Keys & Entitlement „premium“ konfigurieren.
- **Skalierung:** Firestore-Queries auf `pools/{date}` partitioniert – gut für hohe Last.

## Validierung
- Lokal: `flutter run` mit Firebase-Emulator (Auth/Firestore/Functions).
- Unit/Widget-Tests für Matching-Shuffle (ungerade Anzahl → Bot), Streak-Logik, PassCode-Claim.
- Manuell: 2 Test-User anlegen, 6-Uhr-Cron emulieren (Function manuell triggern), Chat + Check-in + Expiry prüfen.
- Premium: RevenueCat Sandbox-Purchase → Werbung ausgeblendet, Stamm-Buddy verfügbar.

## Umsetzungs-Reihenfolge (Tasks)
1. Firebase-Projekt + Flutter-App scaffold (`flutter create buddycheck`).
2. Anon-Auth + User-Doc + PassCode.
3. Goal-Screen + Pool-Beitritt.
4. Cloud Function `dailyMatch` (Shuffle + Bot-Fallback) + FCM.
5. MatchScreen + ChatScreen (24h-Timer, Auto-Delete).
6. Streak + Sharepic.
7. AdMob-Banner (Free) + RevenueCat Premium/Paywall.
8. Buddy-Pass Invite + Deeplink-Claim.
9. DSGVO-Cleanup (TTL, Hinweis) + Emulator-Tests.
