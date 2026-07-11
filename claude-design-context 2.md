# Nexa — Design, UI & UX Kontext für Claude

> Kopiere diesen gesamten Text als Kontext in Claude (Project Instructions oder erste Nachricht).  
> Fokus: visuelle Sprache, Interaktionsmuster, Screen-Logik, Copy-Ton — nicht Backend-Architektur.  
> Stand: Codebase-Deep-Dive, Juli 2026.

---

## 0. Einzeiler

**Nexa** ist eine deutsche Social-App für echte Offline-Treffen (Events, Communities, Buddies). Design-Sprache: **„Nexa Curated“** — editorial, ruhig, British-Racing-Green-Akzent (`#004225`), solide Flächen statt Glassmorphism, Playfair-Serif-Akzente + DM-Sans-Body. UX-Philosophie: **Commitment vor Chat**, **Kontext vor Feed**, **wenig Reibung aber klare Grenzen**.

**Tagline:** „Offline schlägt Endlos-Chat.“

---

## 1. Design-System: „Nexa Curated“

### Visuelle DNA

| Aspekt | Regel |
|--------|--------|
| **Stil** | Editorial / Magazin — nicht crypto-neon, nicht generic SaaS, nicht TikTok/Instagram |
| **Oberflächen** | Solide `surface` + feine `border` + weicher Schatten — **kein Blur/Glass** (`liquidGlass` Tokens = 0) |
| **Karten-Signatur** | **3px Akzent-Streifen links** (`layout.frameAccentWidth`) auf EventCards, EmptyStates, FrameCards, vielen Blöcken |
| **Ecken** | App-weit **8px** (`radius.sm/md/lg`), Sheets oben **12px** (`radius.xl`), Pills **999px** |
| **Abstände** | 8 / 12 / 16 / 24 / 32 (`spacing.xs`–`xl`), Screen-Rand **16px** (`layout.screenInset`) |
| **Press-Feedback** | `AppPressable`: Opacity 0.92, Scale 0.98 — überall konsistent |
| **Icons** | Ionicons via `NexaIcon`-Wrapper, bevorzugt `-outline` Varianten |
| **Serif-Akzente** | Playfair nur gezielt: `*highlight*`-Marker, Welcome, Event-Hero, Profilnamen — nicht in Tab-Chrome |

### Farben — Light Mode (Standard)

Quelle: `src/theme/nexa-curated-palette.ts`

| Token | Wert | Verwendung |
|-------|------|------------|
| `background` | `#FAFAFA` | App-Hintergrund |
| `surface` | `#FFFFFF` | Karten, Sheets |
| `surfaceElevated` | `#FFFFFF` | Erhöhte Flächen |
| `textPrimary` | `#111111` | Headlines, Titel |
| `textSecondary` | `#6E6E6E` | Meta, Beschreibungen |
| **accent** | **`#004225`** | British Racing Green — CTAs, Links, Akzent-Streifen |
| `accentSoft` | `rgba(0,66,37,0.1)` | Chips, dezente Highlights |
| `accentMuted` | `#5A8F78` | Peer-Vergleiche, gedämpfte Akzente |
| `border` / `hairline` | `#E5E5E5` | Kartenränder, Trennlinien |
| `cardSoft` | `#F4F1EA` | Warme Sekundärfläche, Primary-Button-Text |
| `muted` | `#8E939C` | Tertiär, deaktiviert |
| `golden` | `#C8A24D` | Erfolge, Premium, Streak Level 3 |
| `success` | `#004225` | Erfolg (= Akzent) |
| `warning` | `#C8A24D` | Warnungen |
| `danger` | `#D64545` | Löschen, Destructive |
| `primaryButton` | `#004225` | Primary-Button-Hintergrund |
| `primaryButtonText` | `#F4F1EA` | Text auf Primary |
| `secondaryButton` | `#FFFFFF` | Secondary-Hintergrund |
| `secondaryButtonText` | `#111111` | Secondary-Text |
| `secondaryBorder` | `#111111` | Secondary-Rahmen |
| `scrim` | `rgba(12,16,24,0.38)` | Modal-Overlay |
| `bubbleIncoming` | `#FFFFFF` | Eingehende Chat-Bubbles |
| `bubbleIncomingBorder` | `#E5E5E5` | Chat-Bubble-Rahmen |
| `bubbleOutgoing` | `rgba(0,66,37,0.12)` | Eigene Bubbles |
| `bubbleOutgoingText` | `#004225` | Text eigene Bubbles |
| `segmentTrack` | `rgba(0,0,0,0.04)` | Segmented-Control-Hintergrund |
| `segmentActive` | `#FFFFFF` | Aktives Segment (weiße Pille) |
| `shadow` | `#121A28` | Schattenfarbe |
| `chatPattern` | `rgba(0,66,37,0.08)` | Chat-Hintergrundmuster |
| `statusBarStyle` | `dark` | Status Bar |
| `keyboardAppearance` | `light` | Tastatur |
| `mapStyle` | `light` | Karte |

### Farben — Dark Mode

| Token | Wert |
|-------|------|
| `background` | `#0C0C0C` |
| `surface` | `#161616` |
| `surfaceElevated` | `#1E1E1E` |
| `textPrimary` | `#F4F1EA` |
| `textSecondary` | `#9A9A9A` |
| `accent` | `#3D8B62` |
| `accentSoft` | `rgba(61,139,98,0.15)` |
| `accentMuted` | `#6E9E84` |
| `border` / `hairline` | `#2A2A2A` |
| `cardSoft` | `rgba(61,139,98,0.12)` |
| `golden` / `warning` | `#D4A853` |
| `danger` | `#E87070` |
| `primaryButton` | `#3D8B62` |
| `primaryButtonText` | `#F4F1EA` |
| `secondaryButton` | `#161616` |
| `secondaryButtonText` / `secondaryBorder` | `#F4F1EA` |
| `scrim` | `rgba(0,0,0,0.72)` |
| `bubbleOutgoing` | `rgba(61,139,98,0.22)` |
| `segmentTrack` | `rgba(255,255,255,0.06)` |
| `segmentActive` | `#1E1E1E` |
| `statusBarStyle` | `light` |

**Theme-Umschaltung:** `system` / `light` / `dark` in Settings (`user_settings.theme_mode`), AsyncStorage + Supabase-Sync. Provider: `NexaThemeProvider`.

### Gamification-Farben

**Medaillen** (`src/lib/nexa-medal-colors.ts`):

| Tier | Fill | Ring | Letter |
|------|------|------|--------|
| Bronze | `#E8F0EB` | `#5A8F72` | `#2F6B4F` |
| Silber | `#F4F1EA` | `#8E939C` | `#4A5560` |
| Gold | `#FFF7ED` | `#C8A24D` | `#7A5C12` |
| Diamant | `#E8F5EF` | `#004225` | `#004225` |

**Streak-Levels** (`src/lib/streak-visual.ts`): Grau → Grün → Silber → Gold → BRG (`#004225`) bei 8+ Wochen.

**Community-Default-Akzent** (nur Community-Screens): `#2F8F66` — nicht mit App-BRG verwechseln.

### Typografie

**Geladene Fonts** (`nexa-theme-provider.tsx`):

| Rolle | Font | Gewicht | Fallback |
|-------|------|---------|----------|
| Serif Headline | Playfair Display Italic | 400 | Georgia |
| Serif Regular | Playfair Display | 400 | Georgia |
| Body / UI | DM Sans | 400 | System |

Nur **Gewicht 400** wird als Font-Datei geladen — fette Stellen via `fontWeight` auf System/DM Sans.

**Statische Skala** (`tokens.ts` → `typography`):

```
h1: 32/1.3 ≈ 24.6px
h2: 24/1.25 = 19.2px
title: 18px
body: 16px
caption: 13px
```

**Verwendung in der UI:**

| Kontext | Font | Größe | Gewicht |
|---------|------|-------|---------|
| `ScreenTopChrome` Titel | System (DM Sans) | 26px | 700 |
| Welcome-Headline | Playfair Italic | 40px | 400 |
| Welcome-Subline | DM Sans | 18px | 600 (Akzentfarbe) |
| `HeadlineHighlightText` | Sans + Playfair `*highlight*` | base × **1.24** auf Highlights | — |
| `FeedSectionHeader` | HeadlineHighlightText | 16px | 700 |
| `CategoryHeading` md/lg | DM Sans | 16 / 19px | 700 |
| `EventCard` Titel | DM Sans | 17px | 600 |
| `NexaPrimaryButton` | DM Sans | 15px (13 compact) | 600 |
| Tab-Bar Labels | DM Sans | 12px | 600 |
| ReasonChip | DM Sans | 11px | 600 |
| Kontext-Tags / Kickers | DM Sans | 11px | 700–800, uppercase |
| SegmentedControl | DM Sans | 14px | 500 / 600 (aktiv) |
| Event-Detail Hero | Playfair Regular | — | — |
| Profilnamen (öffentlich) | Erster Name in Playfair | — | `displayNameSerifParts()` |

**Serif-Highlight-Syntax:** Copy nutzt `*Wort*` — geparst von `parseSerifHighlights()` in `src/lib/serif-highlight-text.ts`. Nicht Markdown-Bold.

**Hooks:** `useNexaTheme()`, `useNexaFonts()`, `useNexaThemeControls()`, `useThemedStyles(factory)`.

### Schatten & Elevation

Quelle: `buildNexaTheme()` in `nexa-theme.ts`

| Token | Light | Dark |
|-------|-------|------|
| `cardShadowSoft` | opacity 0.06, elevation 2 | opacity 0.35, elevation 4 |
| `shadows.soft` | opacity 0.06, radius 12, elevation 3 | opacity 0.25 |
| `shadows.floating` | opacity 0.1, radius 24, elevation 10 | opacity 0.4 |
| Android Top-Chrome | elevation 2 | elevation 2 |
| Tab-Bar (Android) | elevation 6 | elevation 6 |

### Layout-Tokens

```
screenInset: 16
tabBarContentHeight: 50
floatingTabBarClearance: 100
topBar.iconSize: 40
topBar.iconGap: 8
frameAccentWidth: 3
interaction.pressedOpacity: 0.92
interaction.pressedScale: 0.98
```

Tab-Bar: **nicht floating** (`floatingTabBar.radius: 0`), solide `surface` + Hairline oben.

---

## 2. UI-Komponenten-Bibliothek

Pfad: `src/components/ui/`

### Primitive & Shell

| Komponente | Rolle |
|------------|--------|
| **`AppScreen`** | Standard-Screen: fester Top-Chrome + ScrollView + Pull-to-Refresh + Tab-Bar-Clearance |
| **`ScreenTopChrome`** | Safe-Area, Titel (26/700 System), Subtitle, Icon-Cluster links/rechts, Badges |
| **`TopActions`** | 40px Icon-Buttons mit Badges + Feature-Tour-Targets |
| **`AppPressable`** | Einheitliches Tap-Feedback (opacity 0.92, scale 0.98) |
| **`CuratedSheet`** / **`GlassModal`** | Bottom-Sheets mit Scrim (solid, kein Blur) |
| **`GlassSurface`** | **Legacy-Name** — solide `surface` + Border |
| **`StickyBottomBar`** | Fixierte Aktionsleiste unten (Event-Detail) |
| **`PlusSheet`** | Globaler „+“-Action-Sheet (Event/Community/QR) |

### Karten & Listen

| Komponente | Rolle |
|------------|--------|
| **`EventCard`** | Kern-Event-Kachel: Bild 120px, 3px linker Grün-Streifen, Ort/Zeit, Join-CTA, Merken-Herz |
| **`FeedEntityCard`** | Generische Feed-Karte mit Kicker, Titel, Meta (Inspo/Discovery) |
| **`FrameCard`** | Curated Card-Shell mit Border + optionalem 3px Akzent-Streifen |
| **`TileCard`** | Kompakte Kachel mit Icon, Titel, Subtitle, Tag |
| **`MetricCard`** | Große KPI-Zahl (44px) |
| **`EmptyState`** | Icon + Titel + Text in Karten-Shell mit Akzent-Streifen |
| **`SkeletonBlock`** / **`EventCardSkeleton`** | Loading-Placeholder mit Puls (700ms) |

### Steuerung & Filter

| Komponente | Rolle |
|------------|--------|
| **`SegmentedControl`** | Pill-Switcher mit optionalen Icons + Badges, Haptic on change |
| **`GridListToggle`** | Grid ↔ Liste |
| **`MapListToggle`** | Karte ↔ Liste (Events-Tab) |
| **`VisibilityToggle`** | Sichtbarkeit on/off mit Label-States |
| **`AppFilterSheet`** | Shared Filter-Framework: Chips, Slider, Toggles, Nav-Rows |
| **`FrostedSearchField`** | Suchfeld (solid, nicht blur) |
| **`GroupedIosForm`** | Settings-ähnliche gruppierte Formularzeilen |

### Typografie & Chips

| Komponente | Rolle |
|------------|--------|
| **`HeadlineHighlightText`** | Sans-Text mit Playfair-Italic `*highlights*` |
| **`FeedSectionHeader`** | Sektions-Titel via HeadlineHighlightText |
| **`CategoryHeading`** | Icon + Section-Heading (md 16px / lg 19px) |
| **`ReasonChip`** | Grüne Pille mit Sparkle-Icon |
| **`NexaPrimaryButton`** | Primary (grün) / Secondary (outline), compact/regular/full |

### Medien & Feedback

| Komponente | Rolle |
|------------|--------|
| **`ImageGalleryLightbox`** | Vollbild-Galerie: Swipe, Counter, Download |
| **`FadeInView`** | 180ms Opacity-Einblendung |
| **`PagerDots`** | Onboarding: aktiver Dot 26px breit, inaktiv 7px |
| **`UnreadCountBadge`** | Badge (cap 99+) für Chats/Connect |
| **`NexaIcon`** | Ionicons-Wrapper, bevorzugt `-outline` |

### Domain — Events & Momente (`src/components/events/`)

| Komponente | Rolle |
|------------|--------|
| **`EventMomentRecapCard`** | Recap: Bild (aspectRatio cover), Pflicht-Text, Event-Meta; Varianten `feed` / `compact` / `list` |
| **`FeedMomentPost`** | Home-Feed-Moment mit Autor-Header + Recap-Card |
| **`EventMomentLightbox`** | Vollbild-Moment-Lightbox |
| **`MomentShareSheet`** | Recap teilen mit Layout-Presets |
| **`MomentSharePresetView`** | Export-Layouts: classic / immersive / frame (1080×1920) |
| **`JoinEventSheet`** / **`JoinSuccessSheet`** | Commitment-Moment beim Zusagen |
| **`EventBuddyShareSheet`** | Event-Vorschlag an Buddies via Chat |
| **`UnsplashImagePickerSheet`** | Unsplash-Bildauswahl für Events |
| **`EventParticipantAvatars`** | Teilnehmer-Avatar-Reihe |

### Domain — Community (`src/components/community/`)

| Komponente | Rolle |
|------------|--------|
| **`CommunityOverviewTab`** | Dashboard-Baukasten-Rendering |
| **`CommunityGridCard`** / **`CommunityFeedCard`** | Discovery-Karten |
| **`CommunityHeroBrandBlock`** | Immersiver Hero mit Banner-Overlay |
| **`CommunityDisplayTitle`** | Brand Title-Image oder Text |
| **`CommunityEventMomentsCarousel`** | 1 Moment pro Seite, Swipe + Dots (6/8px) |
| **`CommunityChatGalleryBlock`** | Chat-Bilder-Grid (3/5/15 Spalten nach Block-Größe) |
| **`CommunityGalleryBlock`** | Brand-Bilder horizontal (Admin-Upload) |
| **`CommunityBrandEditor`** | Admin Brand-Customization |
| **`CommunityPresenceBlock`** / **`CommunityPresenceEditor`** | Tagline, Werte, Kanäle |
| **`CommunityPreviewStudio`** | Locked-Community-Vorschau |
| **`PersonalizationPaywallSheet`** | Subscription-Gate für Marke/Präsenz/Preview |
| **`CommunityDashboardBuilder`** / **`CommunityDashboardPreview`** | Dashboard-Baukasten |
| **`MemberEngagementBadges`** | Mitglieds-Badges |
| **`CommunityMonthCalendar`** | Monatskalender-Block |

### Domain — Profil (`src/components/profile/`)

| Komponente | Rolle |
|------------|--------|
| **`PublicProfileView`** | Vollständiges öffentliches Profil |
| **`PublicProfileHero`** / **`PublicProfileNexaHeader`** | Hero + Nexa-Branded Header |
| **`PublicProfileActions`** | Connect / Event vorschlagen / Buddy-CTAs |
| **`PublicProfileLatestMoment`** | Neuester Recap auf öffentlichem Profil |
| **`InterestRadarSvg`** | SVG-Interessen-Radar (Vergleich) |
| **`SharedInterestBars`** | Interessen-Intensität Side-by-Side |
| **`ProfileComparisonDifferences`** | Interessen-Deltas |
| **`ProfileErfolgeTab`** | Erfolge-Tab (Medaillen, Streaks) |
| **`ProfileEarnedMedalsCarousel`** | Horizontale Medaillen-Karussell |
| **`ProfileStreakCard`** | Wöchentlicher Aktivitäts-Streak |
| **`ProfileCommunitiesHub`** | 2×2 Hub: Beigetreten / Entdecken / Gemerkt / Eigene |
| **`ProfileEventsHub`** | Events-Hub mit Filter-Ecken |
| **`ProfileEventMemories`** | Neuester Moment + Link zu allen |
| **`ProfileAchievementsWall`** | Erfolge-Wand (global + community) |
| **`BuddyEventFlowSheet`** | Event vorschlagen / Interesse gemeinsam testen |
| **`NexaMedalIcon`** / **`CategoryMedalIcon`** | Medaillen-Visuals |

---

## 3. Navigation & Screen-Chrome

### Tab-Bar (5 Tabs)

| Route | Label | Icon / Besonderheit |
|-------|-------|---------------------|
| `index` | Home | `home-outline` 18→20px |
| `community` | Community | `people-outline` |
| `events` | Events | `calendar-outline` |
| `connect` | **Buddies** | `link-outline` + **roter Dot** bei offenen Anfragen |
| `profile` | Profil | **22px Avatar** mit Accent-Border wenn aktiv |

Tab-Bar: solide `surface`, Hairline oben, soft Shadow (iOS) / elevation 6 (Android).

### Top-Bar (Haupt-Tabs)

Standard links: **Plus** + **Chats** (mit Unread-Badge)  
Rechts: kontextabhängig (Filter, Settings, …)  
SegmentedControl oft in `topControls` statt Titel.

### Screen-Segmente (aktuell)

| Screen | Segmente |
|--------|----------|
| **Home** | `Momente` · `Entdecken` · `Trending` (Default: Entdecken) |
| **Events** | `Entdecken` · `Meine Events` + Map/List-Toggle |
| **Community** | `Entdecken` · `Meine Communities` (Gemerkt → Profil-Hub) |
| **Buddies** | `Finde Buddies` · `Buddies` |
| **Profil** | `Planung` · `Dein Nexa` · `Erfolge` |

### Community-Detail Tabs

`Übersicht` · `Erfolge` · `Chats`

### Community-Manage Tabs (`community/manage/[id]`)

`Basis` · `Marke` · `Präsenz` · `Übersicht` · `Erfolge` · optional `Preview` (bei Event-Gate)

Gated hinter Personalization-Subscription: `Marke`, `Präsenz`, `Preview`.

### Screen-Muster

```
[ScreenTopChrome — fixed]
[ScrollView content — paddingTop dynamisch nach Chrome-Höhe]
[optional overlay / modal / sticky bottom bar]
```

Detail-Screens (Event, Community, öffentliches Profil): eigener Hero-Header statt Standard-Titel.

### Onboarding

```
Welcome → Login (Email/Apple/Google)
→ resume (falls unterbrochen)
→ Intro-Slides (7×, swipe + PagerDots, überspringbar)
→ Discovery-Signale (lokal)
→ Account (Username)
→ Interessen → Intensität → Aktivitäten → Aktivitäts-Details
→ Tabs + optional Feature-Tour (7 Steps: 5 Tabs + Chats + Plus)
```

**Intro-Slides (7):** Nexa · Events · Communities · Chat · Connect · Vertrauen · Start

### Weitere Routes

`event/[id]`, `community/[id]`, `community/manage/[id]`, `community-buddies/[id]`, `chats/[id]`, `profile/[id]`, `profile/my-moments`, `profile/my-communities/[filter]`, `profile-edit/*`, `create-event`, `create-community`, `qr-connect`, `connection-map`, `settings`, `moderation/moments`, Legal-Seiten.

---

## 4. Copy & Voice (UX-Schreiben)

**Zentrale Datei:** `src/lib/nexa-copy.ts`  
**Ton:** Direkt, editorial, leicht provokant — **nie** corporate oder übertrieben freundlich.

### Leitprinzipien

- **Anti-Ghosting:** „Kein Maybe. Kein Ghosting.“
- **Anti-Endlos-Chat:** „Offline schlägt Endlos-Chat.“
- **Commitment:** Zusagen hat Gewicht („Dein Wort zählt“)
- **Leere Zustände:** Ehrlich + Handlungsaufforderung mit leichtem Stich
- **Du-Ansprache**, Deutsch, keine Anglizismen wenn deutsches Wort passt
- **Serif-Highlights:** `*Wort*` in Copy für Playfair-Akzente via `HeadlineHighlightText`

### Beispiel-Copy

| Kontext | Text |
|---------|------|
| Welcome | „Offline schlägt Endlos-Chat.“ |
| Join-Sheet | „Dabei sein“ / „Teilnehmen“ |
| Chat leer | „Stille Post“ |
| Home Momente leer | „Noch keine Recaps“ |
| Home Entdecken leer | „Hier ist noch nichts los“ |
| Events leer (Filter) | „Filter zu eng“ / „Couch ist keine Strategie“ |
| Profil Events leer | „Couch zählt nicht.“ |
| Buddies | „Erst Event, dann Connect — so läuft das.“ |
| Momente-Hook | „Andere haben sich schon *getroffen* — du scrollst noch?“ |

**Regel für neue UI:** Copy aus `NEXA_COPY` erweitern oder exakt denselben Ton treffen — **kein Englisch in der UI**.

**Copy-Namespaces:** `welcome`, `login`, `intro`, `onboarding`, `navigation`, `joinEvent`, `events`, `joinSuccess`, `momentShare`, `home`, `mediaUpload`, `profileVisibility`, `community`, `connect`, `chats`, `profile`, `profileCommunities`, `profileEvents`, `activityBuddies`, `achievements`, `alerts`, `chatRooms` + `INTRO_SLIDES_COPY` + `FEATURE_TOUR_COPY`.

---

## 5. UX-Flows (wichtigste Interaktionen)

### Event beitreten

| Situation | UX |
|-----------|-----|
| Drop-in (`requires_registration = false`) | Direkt zur Event-Detailseite |
| Bereits dabei | Leave-Flow mit Bestätigung |
| QR-Pflicht | Hinweis → QR-Hub |
| Normal | **JoinEventSheet** — Commitment-Text, dann Success-Sheet mit Chat/Ticket |

**Kein vages „Interesse“** — klare Zusage-Sprache („Teilnehmen“).

### Community-Freischaltung

Gesperrte Community: Preview/Teaser sichtbar (`CommunityPreviewStudio`), voller Zugang nach besuchtem Event oder direkter Mitgliedschaft.

### Chat

- **Nur kontextuelle Threads** — kein globaler Fremden-Chat
- Event-Chat nach Join; Community-Räume; Buddy-1:1
- **Bilder-Raum** (`crm_{id}_media`): Bulk-Upload bis 12 Bilder, Bild-Bubbles 220×160
- Bild tippen → Lightbox mit Swipe + Download
- Swipe auf Bubble → Zeitstempel reveal
- Composer: `GlassSurface` unten, Safe-Area-Padding

### Momente / Recaps

| Regel | UX-Umsetzung |
|-------|----------------|
| Nur Teilnehmer dürfen teilen | Button nur wenn joined |
| 1 Recap pro Event | Zweiter Versuch → Hinweis |
| Pflicht-Text 10–120 Zeichen | Composer-Modal mit Live-Vorschau |
| Nach Event-Start | Blockier-Hinweis wenn zu früh |
| Modal schließt sofort nach Post | Upload im Hintergrund, kein Success-Alert |

**Recap-Card:** Bild volle Breite (cover), Recap-Text bold, Event-Titel + Meta darunter.

**Home „Momente“-Segment:** `FeedMomentPost` mit Autor-Header + Recap-Card.

**Moment teilen:** `MomentShareSheet` mit Presets `Klassisch` / `Vollbild` / `Poster` → Export 1080×1920.

**Community-Block `event_moments`:** 1 Moment pro Viewport, Swipe + Dots (6px, aktiv 8px + Accent).

**Profil:** Neuester Moment sichtbar → „Alle Momente“ (`profile/my-moments`) gruppiert nach Event.

### Community-Galerie

- Dashboard-Block `community_gallery` → **`CommunityChatGalleryBlock`** (Chat-Bilder, nicht Brand-Uploads)
- Grid-Dichte: S=3, M=5, L=15 Spalten, 2px Gap, edge-to-edge
- Brand-Bilder separat via `CommunityGalleryBlock` (Admin-Editor)

### Öffentliches Profil

- Route `profile/[id]` mit Radar, Medaillen, Vergleich, Buddy-Actions
- Vorname in Playfair, Rest in Sans (`displayNameSerifParts`)
- Event-Vorschläge via `BuddyEventFlowSheet`

### QR-Hub

Buddy-Connect-QR, Event-Tickets, Scanner — eigenständiger Screen.

---

## 6. Community-Personalisierung (White-Label light)

Modell: `src/lib/community-brand.ts` (`brand_config` JSON)

| Element | Optionen |
|---------|----------|
| **Accent-Farbe** | Hex (Presets: Wald `#2F8F66`, Ozean, Sonnenuntergang, Beere, Schiefer) |
| **Font** | `nexa-standard` (System) · `nexa-editorial` (Playfair Italic) · `modern-sans` (DM Sans) |
| **Banner-Overlay** | `dark` / `light` / `gradient` |
| **Logo-Platzierung** | `card` / `corner` / `center` |
| **Radius** | `soft` (20) / `default` (**14**) / `sharp` (8) |
| **Tone** | `warm` / `neutral` / `sport` |
| **Title-Image** | PNG statt Text-Titel im Hero |
| **Gallery-Images** | Brand-Bilder S/M/L |

**Runtime:** `useCommunityAccentPalette(brandAccent)` → accent, soft, softStrong, border, selectedDay.

**Paywall** (`PersonalizationPaywallSheet`): Marke, Präsenz, Erfolgs-Studio, Preview-Studio — Preis aus `community-subscription.ts`.

Community-Akzent durchzieht Chips, Icons, Progress, Erfolge auf Community-Screens.

---

## 7. Community-Dashboard („Baukasten“)

Apple-Widget-ähnlich, konfigurierbar pro Community.

### Block-Größen

| Größe | UI-Label | Layout |
|-------|----------|--------|
| `compact` | **S** | Halbe Breite — zwei nebeneinander |
| `standard` | **M** | Volle Breite |
| `tall` | **L** | Volle Breite, mehr Höhe |

### Wichtige Blöcke

| Block | Inhalt |
|-------|--------|
| `next_event_hero` | Große Hero-Kachel nächstes Event |
| `announcements` | Aktuelle Ankündigung |
| `events_upcoming` / `events_past` | Event-Listen |
| `event_moments` | Teilnehmer-Recaps, Swipe + Dots |
| `community_gallery` | Chat-Bilder-Grid 3/5/15 |
| `member_stats` | Status, Streak, Badges |
| `buddy_suggestions` | Vernetzungsvorschläge |
| `today_active` | KPI „Heute“ |
| `calendar` | Monatskalender |
| `presence` | Tagline, Werte, Kanäle |

**Leere Blöcke:** immer erklärender Satz, nie leerer weißer Kasten.

---

## 8. Screen-by-Screen UX-Notizen

### Home (`/(tabs)/index`)

- Segmente: **Momente** · **Entdecken** · **Trending**
- Momente: `FeedMomentPost` + `HeadlineHighlightText` Hook
- Entdecken: Inspo-Sektionen + `FeedEntityCard` / `EventCard`
- Trending: beliebte Events in der Nähe
- Plus-Sheet für schnelle Erstellung

### Events (`/(tabs)/events`)

- Map/List-Toggle
- Segmente: Entdecken · Meine Events
- `AppFilterSheet` (Aktivität, Ort, Datum, Community, Gruppengröße)
- EmptyStates je nach Filter-Situation

### Community (`/(tabs)/community`)

- Segmente: Entdecken · Meine Communities
- Grid/List-Toggle + Filter-Sheet
- `CommunityGridCard` mit Cover + Logo
- Gesperrte Communities: Lock-Overlay + Preview

### Buddies (`/(tabs)/connect`)

- Segmente: Finde Buddies · Buddies
- Aktivitäts-Auswahl → Buddy-Vorschläge
- Anfragen ein/ausgehend
- `connection-map` optional

### Profil (`/(tabs)/profile`)

- Segmente: **Planung** · **Dein Nexa** · **Erfolge**
- Planung: Events-Hub, Communities-Hub
- Dein Nexa: Avatar, Bio, Interessen-Radar, Momente
- Erfolge: Medaillen, Streak, Achievements-Wall
- Routes: `profile/my-moments`, `profile/my-communities/[filter]`

### Event-Detail (`/event/[id]`)

- Hero (Playfair), Datum, Ort (Maps), Teilnehmer-Avatars
- Sticky Actions: Join/Leave, Chat, Merken, Teilen
- QR-Ticket wenn Check-in aktiv
- Sektion Event-Erinnerungen + Recap-Composer als Bottom-Sheet

### Community-Detail (`/community/[id]`)

- Immersiver Hero (`CommunityHeroBrandBlock`)
- Tabs: Übersicht · Erfolge · Chats
- Dashboard-Blöcke, Member-Stats, Admin-Plus für Admins

### Öffentliches Profil (`/profile/[id]`)

- `PublicProfileView` mit Vergleich, Medaillen, Buddy-CTAs

---

## 9. Feedback, Loading, Fehler

| Situation | Pattern |
|-----------|---------|
| Laden | `ActivityIndicator` in Accent oder `EventCardSkeleton` |
| Pull-to-Refresh | `AppScreen` `onRefresh` |
| Erfolg | Haptics (`hapticSuccess`), `NexaToast` (180ms fade+slide) oder `NexaAlert` |
| Fehler | `NexaAlert` mit deutscher Message aus `user-facing-errors.ts` |
| Destructive | Roter Text/Button, Bestätigungs-Dialog |
| Momente posten | **Kein** Erfolgs-Alert — Modal zu, Liste aktualisiert sich |

### Haptics (`src/lib/haptics.ts`)

| Funktion | Verwendung |
|----------|------------|
| `hapticSelection` | Segmented Control, Merken, Profil-Actions |
| `hapticSuccess` | Join, QR Check-in, Connect Accept |
| `hapticWarning` | Leave Event, Connect Reject |
| `hapticLight` | Chat-Timestamp, Discovery |

### Animationen

| Pattern | Dauer |
|---------|-------|
| `FadeInView` | 180ms opacity |
| `SkeletonBlock` Puls | 700ms loop |
| `NexaToast` | 180ms fade + translateY |
| `PagerDots` / Carousel | statische Breitenänderung |
| `AppPressable` | instant scale/opacity |

Kein Heavy-Bounce — editorial, subtil.

---

## 10. Accessibility & Platform

- Safe Areas überall (`useSafeAreaInsets`)
- Keyboard: `KeyboardAvoidingView` in Chat + Recap-Composer
- iOS/Android: leichte Platform-Unterschiede bei Keyboard-Offset
- Bilder: `expo-image` mit `cachePolicy="memory-disk"` auf Recaps/Galerie
- Status Bar + Keyboard folgen Theme-Palette
- Dark Mode: `Appearance.setColorScheme(resolvedMode)`

---

## 11. Was Nexa UI **nicht** ist

- Kein TikTok/Instagram-Feed mit endlosem Bild-Scroll
- Kein Glassmorphism / Heavy-Blur (bewusst entfernt)
- Kein Neon-Gradient-Startup-Look
- Kein englisches UI
- Kein „vielleicht“-Button bei Events
- Chat-Bilder ≠ Momente — getrennte Buckets, getrennte UX
- Playfair nicht überall — nur gezielte Serif-Akzente
- Community-Akzent `#2F8F66` ≠ App-BRG `#004225`

---

## 12. Dateien für Design-Fragen

```
src/theme/nexa-curated-palette.ts    — Farben Light/Dark (Source of Truth)
src/theme/nexa-theme.ts              — Theme-Builder, Shadows, Segments
src/theme/tokens.ts                  — Spacing, Radius, Layout, Typography
src/providers/nexa-theme-provider.tsx  — Fonts, Dark-Mode, Appearance-Sync
src/providers/nexa-toast-provider.tsx  — Toast-Feedback
src/lib/nexa-copy.ts                 — Alle UI-Texte + Intro + Tour
src/lib/serif-highlight-text.ts      — *highlight*-Parser, displayNameSerifParts
src/lib/community-brand.ts           — Community-Branding-Modell
src/lib/community-dashboard.ts       — Dashboard-Block-Definitionen
src/lib/nexa-medal-colors.ts         — Medaillen-Farben
src/lib/streak-visual.ts             — Streak-Level-Farben
src/lib/moment-share-presets.ts      — Share-Layouts
src/lib/haptics.ts                   — Haptic-Feedback
src/components/ui/                     — Primitive
src/components/events/                 — Recaps, Join, Share
src/components/community/              — Overview, Galerie, Branding
src/components/profile/                — Profil, Public Profile, Medaillen
app/(tabs)/                            — Hauptscreens
app/event/[id].tsx                     — Event-Detail
app/community/[id].tsx                 — Community-Detail
app/profile/[id].tsx                   — Öffentliches Profil
app/chats/[id].tsx                     — Chat + Media-Raum
```

---

## 13. Prompt-Vorlagen für Claude

### UX/UI-Beratung

```
Du bist UX/UI-Berater für Nexa (deutsche Offline-Social-App).
Design-System: Nexa Curated — British Racing Green #004225, Playfair-Serif-Akzente + DM Sans Body,
solide Karten mit 3px linkem Akzent-Streifen, 8px Radius, editorialer Ton.
Home-Segmente: Momente · Entdecken · Trending. Tab „Buddies“ (nicht Connect).

[Lies docs/claude-design-context.md oder füge dieses Dokument ein.]

Meine Frage: …
```

### Brand Identity

```
Erstelle Nexa Brand Identity exakt nach dem aktuellen App-Stand.
Primärfarbe: #004225 (British Racing Green), Dark: #3D8B62.
Fonts: Playfair Display Italic (Serif-Akzente) + DM Sans (Body).
Warme Sekundärfläche: #F4F1EA. Golden: #C8A24D.
Stil: Editorial/Magazin, solide Flächen, 3px Akzent-Streifen, 8px Radius.
Kein Glassmorphism, kein Neon, kein englisches UI.

[Lies docs/claude-design-context.md Abschnitte 0–1.]
```
