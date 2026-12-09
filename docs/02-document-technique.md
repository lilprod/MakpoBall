# MakpoBall — Document technique (DAT / spécifications)

> Version 1.0 — 9 décembre 2026
> Public : développeurs, agents IA, designers, QA, DevOps
> Documents liés : [Étude de faisabilité](01-etude-de-faisabilite.md) · [Découpage des tâches](03-decoupage-taches-agents.md) · [Prompt maître](04-prompt-maitre.md)

---

## Sommaire

1. Vision et périmètre
2. Compétitions couvertes
3. Exigences fonctionnelles
4. Exigences non fonctionnelles
5. Architecture globale
6. Back-end
7. Module vidéo sous licence
8. Application mobile
9. Application Android TV
10. Design system « MakpoBall Luxe »
11. Sécurité et conformité
12. Observabilité
13. Tests et qualité
14. CI/CD et environnements
15. Structure du monorepo
16. Conventions

---

## 1. Vision et périmètre

**Vision** : « Le football mondial en direct, dans une application aussi élégante qu'un produit Apple et aussi rapide qu'un site Vercel. »

**Plateformes** :
- Android 8+ (API 26+) : téléphones et tablettes.
- iOS 16+ : iPhone et iPad. Live Activities à partir d'iOS 16.1, effets « Liquid Glass » natifs à partir d'iOS 26, avec repli en flou classique.
- Android TV / Google TV (phase 4), et tvOS en option.
- Back-office web (Next.js sur Vercel) pour l'administration, le registre des droits et la mise en avant éditoriale.

**Hors périmètre** : paris sportifs, réseau social complet, diffusion de flux non licenciés (**interdit**).

---

## 2. Compétitions couvertes (configurables)

La liste est stockée en base (`competitions.is_enabled`, `priority`). Elle se modifie depuis le back-office, sans nouvelle version de l'application.

| Catégorie | Compétitions (MVP) |
|---|---|
| Angleterre | Premier League, Championship, FA Cup, EFL Cup |
| France | Ligue 1, Ligue 2, Coupe de France, Trophée des champions |
| Espagne | LaLiga, LaLiga 2, Copa del Rey, Supercopa |
| Allemagne | Bundesliga, 2. Bundesliga, DFB-Pokal |
| Italie | Serie A, Serie B, Coppa Italia, Supercoppa |
| Portugal | Liga Portugal, Taça de Portugal, Taça da Liga |
| Autres championnats | Eredivisie, Pro League (Belgique), Süper Lig, Saudi Pro League, MLS, Brasileirão, Liga Profesional (Argentine) |
| UEFA | Ligue des champions, Ligue Europa, Ligue Conférence, Supercoupe, Nations League, Euro et qualifications |
| FIFA | Coupe du monde et qualifications, Coupe du monde des clubs, matchs amicaux internationaux |
| Afrique (CAF) | CAN et qualifications, Ligue des champions CAF, Coupe de la Confédération, CHAN, championnats nationaux choisis |
| Amériques / Asie | Copa Libertadores, Copa Sudamericana, Copa América, AFC Champions League |
| Football féminin | WSL, D1 Arkema, Liga F, Women's Champions League (P2) |

---

## 3. Exigences fonctionnelles

### 3.1 Parcours utilisateur (mobile)

| ID | Fonctionnalité | Description | Phase |
|---|---|---|---|
| F01 | Accueil « Aujourd'hui » | Matchs du jour regroupés par compétition (les favoris d'abord), filtre En direct / À venir / Terminés, sélecteur de date ±7 jours | P1 |
| F02 | Bandeau « En direct » | Carrousel horizontal des matchs en cours, minute qui défile, score animé | P1 |
| F03 | Page match (Match Center) | En-tête (score, minute, statut), onglets : Résumé (timeline), Compos (terrain 2D), Stats, Classement, Face-à-face, Infos (stade, arbitre, météo), Vidéo (si licence) | P1 |
| F04 | Timeline des événements | Buts, passes décisives, cartons, remplacements, VAR, penaltys, avec icônes et minute | P1 |
| F05 | Compositions | Disposition tactique sur le terrain, remplaçants, absents, notes des joueurs (si disponibles) | P1 |
| F06 | Statistiques de match | Possession, tirs, tirs cadrés, xG (si disponible), corners, fautes, hors-jeu, passes | P1 |
| F07 | Compétitions | Liste par pays et confédération, recherche, page compétition : matchs, classement, buteurs, passeurs, tableau final (coupes) | P1 |
| F08 | Classements | Classement général, domicile et extérieur, forme (5 derniers matchs), zones de qualification et de relégation en couleur, classement live pendant les matchs | P1 |
| F09 | Page équipe | Calendrier, résultats, effectif, statistiques, transferts (P2) | P1 |
| F10 | Page joueur | Profil, statistiques de saison, historique (P2) | P2 |
| F11 | Favoris | Équipes, compétitions, joueurs ; synchronisés avec le compte, ou stockés localement en mode invité | P1 |
| F12 | Notifications push | Coup d'envoi, but, carton rouge, mi-temps, fin de match, penalty, VAR ; réglables par équipe et par match | P1 |
| F13 | Live Activities / Dynamic Island (iOS), notification « en cours » (Android) | Score en temps réel sur l'écran verrouillé | P2 |
| F14 | Widgets | iOS (WidgetKit) et Android (Glance) : prochain match du club favori, scores en direct | P2 |
| F15 | Recherche globale | Équipes, joueurs, compétitions, tolérante aux fautes de frappe | P1 |
| F16 | Compte | Connexion Apple, Google, e-mail (lien magique) ; mode invité complet | P1 |
| F17 | Premium | Abonnement mensuel ou annuel : sans publicité, statistiques avancées, thèmes | P2 |
| F18 | Vidéo en direct (sous licence) | Lecteur DRM, Picture-in-Picture, AirPlay et Chromecast, choix de qualité, commentaires audio si fournis | P3 |
| F19 | Highlights officiels | Vidéos des sources officielles autorisées, rattachées au match | P3 |
| F20 | Paramètres | Langue, fuseau horaire, thème (sombre, clair, auto), format horaire, préférences de notification, RGPD (consentement, export, suppression du compte) | P1 |
| F21 | Mode hors ligne | Dernières données en cache, indicateur « hors ligne » | P1 |
| F22 | Multilingue | FR, EN au MVP ; ES, PT, DE, IT, AR (sens RTL) en P2 | P1/P2 |

### 3.2 Back-office (web)

| ID | Fonctionnalité |
|---|---|
| B01 | Gestion des compétitions activées, de leur ordre et de leur mise en avant |
| B02 | Registre des droits vidéo : compétition, territoires, dates, type (live, différé, highlights), référence du contrat |
| B03 | Gestion des flux : URL d'origine du partenaire, configuration DRM, fenêtre de diffusion, géoblocage |
| B04 | Notifications éditoriales (envoi manuel, ciblage par sujet) |
| B05 | Tableau de bord : utilisateurs actifs, connexions WebSocket, latence d'ingestion, erreurs du fournisseur |
| B06 | Correction manuelle d'un score ou d'un événement (*override*), avec journal d'audit |

---

## 4. Exigences non fonctionnelles

| Catégorie | Exigence |
|---|---|
| Latence | Événement reçu du fournisseur → client : **p95 < 2 s** ; → notification push : **p95 < 5 s** |
| Disponibilité | API et temps réel : **99,9 %** |
| Charge | 100 000 connexions WebSocket simultanées par région ; 5 000 requêtes REST par seconde (avec le CDN) |
| Performance mobile | Démarrage à froid **< 2 s** (appareil de milieu de gamme) ; 60 fps sur les listes ; JS bundle < 6 Mo |
| Consommation | Mode « économie de données » : polling 30 s, images basse définition |
| Accessibilité | WCAG 2.2 AA, VoiceOver et TalkBack, Dynamic Type, contraste ≥ 4.5:1 |
| Sécurité | OWASP MASVS L1, TLS 1.3, secrets jamais présents dans le bundle |
| Internationalisation | Dates et heures selon le fuseau de l'utilisateur, pluriels ICU, prise en charge du RTL |

---

## 5. Architecture globale

```
                     ┌──────────────────────────────┐
                     │  Fournisseur(s) de données    │
                     │  (Sportmonks / API-Football / │
                     │   Sportradar)                 │
                     └──────────────┬───────────────┘
                     polling / webhooks / push
                                    │
┌───────────────────────────────────▼──────────────────────────────────┐
│                      BACK-END MakpoBall (Node.js / TS)                │
│                                                                       │
│  ┌─────────────────┐   ┌────────────────┐   ┌──────────────────────┐ │
│  │ Ingestion worker│──►│ Diff engine    │──►│ Event bus             │ │
│  │ (BullMQ, cron   │   │ (état normalisé│   │ (Redis Streams /      │ │
│  │  adaptatif)     │   │  vs nouvel état│   │  Pub/Sub)             │ │
│  └─────────────────┘   └───────┬────────┘   └───┬───────────┬──────┘ │
│                                │                │           │        │
│                         ┌──────▼──────┐  ┌──────▼─────┐ ┌───▼──────┐ │
│                         │ PostgreSQL  │  │ Realtime   │ │ Notifier │ │
│                         │ (Prisma)    │  │ Gateway WS │ │ FCM/APNs │ │
│                         └──────┬──────┘  └──────┬─────┘ └───┬──────┘ │
│                         ┌──────▼──────┐         │           │        │
│                         │ REST API    │         │           │        │
│                         │ (Fastify)   │         │           │        │
│                         └──────┬──────┘         │           │        │
│  ┌─────────────────┐           │                │           │        │
│  │ Playback service│ jetons DRM signés,         │           │        │
│  │ (P3)            │ contrôle droits/territoire │           │        │
│  └─────────────────┘           │                │           │        │
└────────────────────────────────┼────────────────┼───────────┼────────┘
                          CDN (Cloudflare)        │           │
                                 │                │           │
        ┌────────────────────────▼────────────────▼───────────▼───────┐
        │   Apps Expo : Android · iOS · Android TV (react-native-tvos)│
        └─────────────────────────────────────────────────────────────┘
        ┌──────────────────────────────────────────┐
        │ Back-office + site vitrine : Next.js     │
        │ sur Vercel (design Geist)                │
        └──────────────────────────────────────────┘
```

### 5.1 Choix technologiques

| Couche | Technologie | Justification |
|---|---|---|
| Mobile et TV | **Expo (dernier SDK stable) + React Native (nouvelle architecture) + TypeScript** | Une seule base de code ; EAS Build, Submit et Update ; prise en charge de la TV |
| Navigation | Expo Router | Routage par fichiers, deep links |
| État serveur | TanStack Query v5 | Cache, revalidation, mode hors ligne |
| État client | Zustand + MMKV | Léger et persistant |
| Listes | FlashList | Performances sur les longues listes |
| Animations | Reanimated 3 + Moti | 60 fps sur le thread UI |
| Flou et verre | `expo-blur`, `expo-glass-effect` (iOS 26+) avec repli | Rendu « Luxe » |
| Vidéo | `react-native-video` v6 | DRM Widevine et FairPlay, Picture-in-Picture, TV |
| i18n | i18next + `expo-localization` | Pluriels ICU, RTL |
| Back-end | **Node.js 22 LTS, Fastify, TypeScript** | Rapide, même langage que le front |
| ORM et base | Prisma + **PostgreSQL 16** | Données relationnelles (compétitions, équipes, matchs) |
| Cache et bus | **Redis 7** (cache, Pub/Sub, Streams, BullMQ) | Diffusion temps réel, files de tâches |
| Temps réel | Socket.IO (adaptateur Redis) ou uWebSockets.js | Montée en charge horizontale |
| Push | Firebase Cloud Messaging (Android) + APNs (iOS), ou Expo Push en MVP | Notifications par sujet |
| Recherche | PostgreSQL `pg_trgm` (MVP), Meilisearch (P2) | Tolérance aux fautes |
| Web | Next.js (App Router) sur **Vercel** | Back-office et site vitrine |
| Hébergement de l'API et du WebSocket | Fly.io, Railway ou AWS ECS (conteneurs persistants) | Le serverless ne convient pas aux WebSockets longue durée |
| CDN et protection | Cloudflare (cache REST, WAF, protection DDoS) | Pics de charge |
| Paiements | RevenueCat (IAP Apple et Google) | Abonnements multiplateformes |
| Publicité | Google AdMob + CMP (Google UMP) | Conforme RGPD et ATT |
| Monitoring | Sentry, OpenTelemetry, Grafana / Better Stack | Erreurs, traces, alertes |

---

## 6. Back-end

### 6.1 Couche fournisseur (*Provider Adapter*)

```ts
// packages/core/src/providers/FootballDataProvider.ts
export interface FootballDataProvider {
  readonly name: 'sportmonks' | 'api-football' | 'sportradar' | 'mock';
  listCompetitions(): Promise<Competition[]>;
  listFixtures(params: { date?: string; competitionId?: string; live?: boolean }): Promise<Match[]>;
  getMatch(providerMatchId: string): Promise<MatchDetail>;          // événements, compos, stats
  getStandings(competitionId: string, seasonId: string): Promise<Standing[]>;
  getTeam(teamId: string): Promise<TeamDetail>;
  getPlayer(playerId: string): Promise<PlayerDetail>;
  rateLimit(): { perMinute: number; perDay: number };
}
```

- Chaque fournisseur a son adaptateur. Il **convertit** les données dans le modèle interne et garde un `provider_ref` pour faire la correspondance.
- Un adaptateur `mock` rejoue des matchs enregistrés (fixtures JSON). Il sert au développement, aux tests E2E et aux tests de charge.

### 6.2 Ingestion et polling adaptatif

| État du match | Fréquence |
|---|---|
| En cours (1re ou 2e mi-temps, prolongation, tirs au but) | 5 à 10 s (selon le plan du fournisseur) |
| Mi-temps | 30 s |
| Coup d'envoi dans moins de 60 min | 60 s (compositions) |
| Aujourd'hui, pas encore commencé | 10 min |
| Calendrier à J+1 ou plus | 6 h |
| Classements | Après chaque fin de match de la compétition, plus 1 fois par jour |

- Les tâches sont gérées par BullMQ (`ingest:live`, `ingest:fixtures`, `ingest:standings`).
- Un verrou distribué (Redis `SET NX PX`) évite que deux workers traitent le même match.
- En cas de limite atteinte (429), le worker applique un *backoff* exponentiel et passe en mode dégradé (fréquence réduite sur les matchs non favoris).

### 6.3 Moteur de différences (Diff Engine)

1. Il charge le dernier état normalisé du match depuis Redis (`match:{id}:state`).
2. Il compare cet état avec le nouvel état reçu du fournisseur.
3. Il en tire des **événements de domaine** typés :

```ts
type DomainEvent =
  | { type: 'MATCH_STATUS_CHANGED'; matchId: string; from: MatchStatus; to: MatchStatus }
  | { type: 'GOAL'; matchId: string; teamId: string; playerId?: string; assistId?: string; minute: number; extra?: number; score: Score; ownGoal?: boolean; penalty?: boolean }
  | { type: 'GOAL_CANCELLED'; matchId: string; reason: 'VAR' | 'OFFSIDE' | 'FOUL'; score: Score }
  | { type: 'CARD'; matchId: string; teamId: string; playerId: string; color: 'YELLOW' | 'SECOND_YELLOW' | 'RED'; minute: number }
  | { type: 'SUBSTITUTION'; matchId: string; teamId: string; inId: string; outId: string; minute: number }
  | { type: 'PENALTY_MISSED'; /* ... */ }
  | { type: 'LINEUPS_PUBLISHED'; matchId: string }
  | { type: 'STATS_UPDATED'; matchId: string }
  | { type: 'MINUTE_TICK'; matchId: string; minute: number; extra?: number };
```

4. Il persiste l'état dans PostgreSQL et Redis, puis publie sur `events:match:{id}` et `events:global`.
5. **Idempotence** : chaque événement porte un identifiant déterministe, `hash(matchId, type, minute, playerId, seq)`, ce qui évite les notifications en double.

### 6.4 Modèle de données (extrait Prisma)

```prisma
model Competition {
  id           String   @id @default(cuid())
  providerRef  String   @unique
  name         String
  shortName    String?
  type         CompetitionType // LEAGUE | CUP | INTERNATIONAL
  countryCode  String?
  logoUrl      String?
  priority     Int      @default(100)
  isEnabled    Boolean  @default(true)
  seasons      Season[]
}

model Season {
  id            String  @id @default(cuid())
  competitionId String
  label         String  // "2026/2027"
  isCurrent     Boolean
  matches       Match[]
  standings     Standing[]
  competition   Competition @relation(fields: [competitionId], references: [id])
}

model Team {
  id          String @id @default(cuid())
  providerRef String @unique
  name        String
  shortName   String
  code        String? // "PSG"
  crestUrl    String?
  countryCode String?
  venueId     String?
}

model Match {
  id           String      @id @default(cuid())
  providerRef  String      @unique
  seasonId     String
  round        String?
  kickoffAt    DateTime
  status       MatchStatus // SCHEDULED | LIVE_1H | HT | LIVE_2H | ET | PEN | FT | AET | PST | CANC | ABD | SUSP
  minute       Int?
  homeTeamId   String
  awayTeamId   String
  homeScore    Int?
  awayScore    Int?
  homePenScore Int?
  awayPenScore Int?
  venueId      String?
  refereeName  String?
  events       MatchEvent[]
  lineups      Lineup[]
  stats        Json?
  updatedAt    DateTime @updatedAt
  @@index([kickoffAt])
  @@index([status])
}

model MatchEvent {
  id        String   @id // id déterministe (idempotence)
  matchId   String
  type      String
  minute    Int
  extra     Int?
  teamId    String?
  playerId  String?
  payload   Json
  createdAt DateTime @default(now())
  @@index([matchId, minute])
}

model User {
  id         String   @id @default(cuid())
  email      String?  @unique
  authProvider String // apple | google | email | guest
  locale     String   @default("fr")
  timezone   String   @default("Europe/Paris")
  isPremium  Boolean  @default(false)
  favorites  Favorite[]
  devices    Device[]
}

model Favorite {
  id         String @id @default(cuid())
  userId     String
  entityType String // TEAM | COMPETITION | PLAYER | MATCH
  entityId   String
  notifyPrefs Json  // { goals: true, cards: false, kickoff: true, ... }
  @@unique([userId, entityType, entityId])
}

model Device {
  id        String @id @default(cuid())
  userId    String?
  platform  String // ios | android | androidtv
  pushToken String @unique
  liveActivityTokens Json?
}

// --- Phase 3 : registre des droits ---
model BroadcastRight {
  id            String   @id @default(cuid())
  competitionId String
  rightsHolder  String
  contractRef   String
  territories   String[] // codes ISO-3166, ou ["*"] si mondial
  kinds         String[] // LIVE | DELAYED | HIGHLIGHTS
  startsAt      DateTime
  endsAt        DateTime
  streams       StreamSource[]
}

model StreamSource {
  id          String @id @default(cuid())
  rightId     String
  matchId     String?
  originUrl   String  // HLS / DASH fourni par le partenaire
  drm         Json    // { widevineLicenseUrl, fairplayCertUrl, ... }
  availableFrom DateTime
  availableTo   DateTime
  right       BroadcastRight @relation(fields: [rightId], references: [id])
}
```

### 6.5 API REST (v1)

Base : `https://api.makpoball.app/v1`. Tout est en JSON, les dates en ISO-8601 UTC. Les réponses publiques sont mises en cache par le CDN (`Cache-Control: s-maxage` + `stale-while-revalidate`).

| Méthode | Endpoint | Cache CDN | Description |
|---|---|---|---|
| GET | `/matches?date=YYYY-MM-DD&tz=Europe/Paris` | 15 s | Matchs du jour groupés par compétition |
| GET | `/matches/live` | 5 s | Matchs en cours |
| GET | `/matches/{id}` | 5 s (live) / 1 h (terminé) | Détail : en-tête, événements, statistiques |
| GET | `/matches/{id}/lineups` | 60 s | Compositions |
| GET | `/matches/{id}/h2h` | 24 h | Face-à-face |
| GET | `/competitions` | 1 h | Liste des compétitions activées |
| GET | `/competitions/{id}` | 1 h | Détail et saison en cours |
| GET | `/competitions/{id}/standings` | 60 s | Classement (live pendant les matchs) |
| GET | `/competitions/{id}/fixtures?round=` | 5 min | Calendrier |
| GET | `/competitions/{id}/top-scorers` | 10 min | Buteurs et passeurs |
| GET | `/teams/{id}` · `/teams/{id}/fixtures` · `/teams/{id}/squad` | 10 min | Équipe |
| GET | `/players/{id}` | 1 h | Joueur |
| GET | `/search?q=` | 5 min | Recherche |
| POST | `/auth/apple` · `/auth/google` · `/auth/email` · `/auth/guest` · `/auth/refresh` | — | Authentification (JWT d'accès de 15 min, jeton de renouvellement en rotation) |
| GET/PUT/DELETE | `/me` · `/me/favorites` · `/me/notification-prefs` | privé | Profil |
| POST | `/me/devices` | privé | Enregistrement du jeton push et du jeton Live Activity |
| POST | `/playback/{matchId}/session` | privé | **P3** : vérifie les droits, le territoire, l'abonnement et le nombre de flux, puis renvoie un manifeste signé et un jeton DRM |
| GET | `/health` · `/ready` | — | Sondes de santé |

- La spécification OpenAPI 3.1 est générée à partir des schémas Zod (`fastify-type-provider-zod`). Le client TypeScript utilisé par les applications en est **généré automatiquement**.
- Pagination par curseur (`?cursor=&limit=`).
- Format d'erreur standard (RFC 9457 *Problem Details*).

### 6.6 Passerelle temps réel (WebSocket)

- URL : `wss://rt.makpoball.app`, authentification facultative (les invités sont acceptés).
- Protocole :

```jsonc
// client → serveur
{ "op": "sub",   "topics": ["match:123", "live:all", "competition:ligue1"] }
{ "op": "unsub", "topics": ["match:123"] }
{ "op": "ping" }

// serveur → client
{ "op": "event", "topic": "match:123", "seq": 4512, "data": { "type": "GOAL", ... } }
{ "op": "snapshot", "topic": "match:123", "data": { /* état complet */ } }
{ "op": "pong" }
```

- Chaque topic porte un numéro de séquence (`seq`). À la reconnexion, le client envoie le dernier `seq` reçu ; le serveur rejoue les événements manquants depuis Redis Streams (fenêtre de 10 min) ou renvoie un `snapshot`.
- Montée en charge horizontale grâce à l'adaptateur Redis. Le transport est forcé en WebSocket seul : pas besoin de *sticky sessions* sur le load balancer.
- Limites : 50 topics par connexion, 20 messages/s en entrée.
- Repli : SSE `GET /v1/stream?topics=`, puis polling REST.

### 6.7 Notifications

- **Sujets FCM** : `team_{id}`, `match_{id}`, `competition_{id}`. L'abonnement se fait côté serveur avec le jeton de l'appareil.
- **APNs** : envoi direct par HTTP/2 (le service gère aussi les Live Activities avec `apns-push-type: liveactivity`).
- **Préférences** : le *dispatcher* filtre selon `notifyPrefs`, les heures silencieuses et la langue de l'utilisateur.
- **Modèles de messages** localisés, par exemple :
  - `⚽ BUT ! PSG 2-1 OM — Mbappé 67'`
  - `🟥 Carton rouge — Rodri (Man City) 54'`
  - `🏁 Terminé : Real Madrid 3-1 Barça`
- **Déduplication** à partir de l'identifiant d'événement ; **débit** limité à 1 000 messages/s (ajustable).

### 6.8 Cache

| Clé Redis | TTL | Contenu |
|---|---|---|
| `match:{id}:state` | 6 h après la fin | État normalisé du match |
| `day:{date}:{tz}` | 15 s | Matchs du jour (agrégat) |
| `standings:{competitionId}` | 60 s | Classement |
| `provider:ratelimit` | glissant | Compteur de quotas |

---

## 7. Module vidéo sous licence (phase 3)

> **Règle absolue** : un flux ne peut être lu **que** s'il est rattaché à un `BroadcastRight` valide (date, territoire, type). Le code **ne permet pas** de saisir une URL libre côté client. Toute source passe par le back-office, avec la référence du contrat obligatoire. Aucun *scraping*, aucune agrégation de liens tiers.

### 7.1 Flux de lecture

1. Le client appelle `POST /v1/playback/{matchId}/session`.
2. Le serveur vérifie :
   - qu'un `BroadcastRight` actif couvre le match ;
   - que le pays (GeoIP, en recoupant avec la boutique du compte) fait partie des territoires ;
   - que l'utilisateur a l'abonnement ou le pass requis ;
   - que le nombre de flux simultanés ne dépasse pas 2.
3. Si tout est valide, il renvoie `{ manifestUrl (signée, 5 min), drm: { type, licenseUrl, certificateUrl, token } }`.
4. Le lecteur `react-native-video` charge le manifeste ; la licence DRM est délivrée par le fournisseur multi-DRM, qui valide le jeton.
5. Un *heartbeat* est envoyé toutes les 60 s (comptage des flux simultanés et analytics QoE).

### 7.2 Fonctionnalités du lecteur

- ABR (HLS et DASH), choix manuel de la qualité, sous-titres et pistes audio.
- Picture-in-Picture (iOS et Android), AirPlay, Google Cast.
- Superposition du score en direct (données WebSocket) pendant la lecture.
- Mesure QoE : temps de démarrage, rebuffering, débit.

---

## 8. Application mobile

### 8.1 Arborescence des écrans (Expo Router)

```
app/
├── (tabs)/
│   ├── index.tsx              # Aujourd'hui (F01, F02)
│   ├── competitions/index.tsx # Compétitions (F07)
│   ├── favorites.tsx          # Favoris (F11)
│   ├── watch.tsx              # Vidéo (P3, masqué par feature flag)
│   └── settings.tsx           # Réglages (F20)
├── match/[id].tsx             # Match Center (F03-F06)
├── competition/[id].tsx       # Compétition + classement (F07, F08)
├── team/[id].tsx              # Équipe (F09)
├── player/[id].tsx            # Joueur (F10)
├── search.tsx                 # Recherche (F15)
├── auth/…                     # Connexion (F16)
├── paywall.tsx                # Premium (F17)
└── player-video/[matchId].tsx # Lecteur (F18)
```

### 8.2 Principes

- **Données** : le client OpenAPI est généré, avec des hooks TanStack Query (`useMatch(id)`, `useLiveMatches()`). Les messages WebSocket mettent à jour le cache de Query via `queryClient.setQueryData`.
- **Hors ligne** : le cache Query est persisté dans MMKV (24 h) ; une bannière « hors ligne » s'affiche si besoin.
- **Feature flags** : récupérés via `/v1/config` (Edge Config de Vercel ou table de configuration), pour activer la vidéo par pays.
- **Deep links** : `makpoball://match/{id}` et liens universels `https://makpoball.app/match/{id}`.
- **Live Activities** : module natif Expo (Swift, ActivityKit) dans `modules/live-activity`, alimenté par APNs.
- **Widgets** : `expo-apple-targets` (WidgetKit) et Glance (Android) via un module natif.
- **Performances** : FlashList, `React.memo` sur les cartes de match, images `expo-image` avec cache disque, Hermes, pas de re-rendu à chaque tick de minute (seul le composant minute s'abonne).

---

## 9. Application Android TV (phase 4)

- Même monorepo, build `EXPO_TV=1` avec `react-native-tvos`.
- Écrans spécifiques dans `apps/mobile/app-tv/` ou un dossier `*.tv.tsx` (extension de plateforme).
- **Navigation au D-pad** : `TVFocusGuideView`, focus visible (agrandissement de 1,08, halo lumineux), aucune cible tactile.
- **Écrans** : accueil en rangées horizontales (« En direct », « Aujourd'hui », « Mes équipes », « Replays »), page match plein écran avec panneau de stats latéral, lecteur plein écran avec score en surimpression.
- **Manifest** : `android.intent.category.LEANBACK_LAUNCHER`, bannière 320×180, `touchscreen required=false`.
- **Performances** : viser les appareils d'entrée de gamme (Mi Box, Chromecast avec Google TV HD), donc moins d'effets de flou, plus d'aplats.

---

## 10. Design system « MakpoBall Luxe »

**Inspirations** : la rigueur typographique et le monochrome de **Vercel (Geist)**, et la profondeur, les matières vitrées et la fluidité du **langage « Liquid Glass » d'Apple**. L'identité reste propre à MakpoBall : on ne copie pas d'interface existante.

### 10.1 Principes

1. **Sombre d'abord** : le football se regarde le soir ; un noir profond fait ressortir les scores.
2. **Le score est roi** : hiérarchie typographique très marquée.
3. **Verre et lumière** : en-têtes, barre d'onglets et feuilles modales en verre dépoli ; le contenu reste mat pour la lisibilité.
4. **Mouvement utile** : animations à ressort (*spring*) sur les changements de score ; jamais d'animation décorative en boucle.
5. **Densité maîtrisée** : style Vercel, grille de 4 pt, beaucoup d'air, séparateurs de 1 px.

### 10.2 Jetons (tokens)

```ts
export const tokens = {
  color: {
    // Fond et surfaces (thème sombre)
    bg:          '#000000',
    surface1:    '#0A0A0A',
    surface2:    '#111111',
    border:      'rgba(255,255,255,0.08)',
    glass:       'rgba(28,28,30,0.55)',   // + flou de 30
    textPrimary: '#EDEDED',
    textSecondary: '#A1A1A1',
    textTertiary:  '#6E6E73',
    // Accents
    accent:      '#D4AF37',  // or « Luxe » : CTA, Premium
    live:        '#FF3B30',  // badge LIVE, minute
    goal:        '#30D158',  // flash de but
    yellowCard:  '#FFD60A',
    redCard:     '#FF453A',
    info:        '#0A84FF',
    // Zones de classement
    zoneUCL: '#0A84FF', zoneUEL: '#FF9F0A', zoneUECL: '#30D158', zoneRelegation: '#FF453A',
  },
  // Thème clair : bg #FFFFFF, surface1 #FAFAFA, textPrimary #0A0A0A, glass rgba(255,255,255,0.6)
  font: {
    display: 'Geist',          // titres et scores (chiffres tabulaires)
    text:    'Geist',          // repli sur SF Pro (iOS) ou Roboto (Android)
    mono:    'Geist Mono',     // minute, statistiques
  },
  size:   { xs: 11, sm: 13, md: 15, lg: 17, xl: 22, xxl: 28, score: 44, scoreHero: 64 },
  radius: { sm: 8, md: 12, lg: 20, xl: 28, pill: 999 },
  space:  [0, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64],
  blur:   { glass: 30, heavy: 60 },
  motion: { spring: { damping: 18, stiffness: 180 }, fast: 150, base: 250, slow: 400 },
};
```

### 10.3 Composants clés

| Composant | Description |
|---|---|
| `MatchCard` | Ligne compacte : écussons 24 px, noms, score en chiffres tabulaires, minute en Geist Mono rouge avec point « live » pulsé |
| `LiveHeroCard` | Carte de 280×160 en verre, dégradé discret aux couleurs des clubs, score de 44 pt |
| `ScoreHeader` | En-tête du Match Center qui se réduit au défilement (*collapsing*) et passe en verre |
| `EventTimeline` | Ligne verticale centrale, événements à gauche (domicile) et à droite (extérieur) |
| `PitchLineup` | Terrain 2D vert très sombre, lignes de 1 px blanches à 15 % d'opacité, pastilles joueurs avec numéro |
| `StatBar` | Barres de comparaison bilatérales animées |
| `StandingsTable` | Tableau dense, colonne de zone colorée de 3 px, forme en pastilles V/N/D |
| `GlassTabBar` | Barre d'onglets flottante en verre, arrondi en pilule |
| `GoalToast` | Bannière animée lors d'un but sur un match suivi, avec retour haptique |
| `PremiumBadge` | Liseré or, sans surcharge |

### 10.4 Accessibilité

- Contraste vérifié sur les surfaces en verre : une couche d'opacité minimale est ajoutée derrière le texte.
- `reduceMotion` : désactive les ressorts et les pulsations.
- `reduceTransparency` (iOS) : remplace le verre par `surface2` opaque.
- Libellés complets pour les lecteurs d'écran, par exemple : « Paris Saint-Germain 2, Marseille 1, 67e minute, en direct ».

---

## 11. Sécurité et conformité

- **Authentification** : JWT d'accès de 15 min signé en ES256, jeton de renouvellement en rotation stocké dans SecureStore / Keychain, révocable.
- **API** : limitation de débit par IP et par utilisateur, validation Zod de toutes les entrées, en-têtes de sécurité, CORS restreint au back-office.
- **Secrets** : jamais dans l'application ; clés du fournisseur de données côté serveur uniquement ; secrets EAS et Vercel ; rotation trimestrielle.
- **Vidéo** : manifestes signés et éphémères, DRM, aucune URL d'origine exposée, filigrane (*watermark*) côté partenaire si le contrat l'exige.
- **Données personnelles** : minimisation (pas de collecte de la position précise ; pays déduit de l'IP), export et suppression depuis l'application, durées de conservation documentées.
- **Mobile** : MASVS L1, *certificate pinning* sur l'API (P2), détection root et jailbreak pour la vidéo seulement (P3).
- **Back-office** : SSO, rôles (admin, éditeur, juridique), journal d'audit des modifications de droits et de scores.

---

## 12. Observabilité

| Signal | Outil | Indicateurs clés |
|---|---|---|
| Erreurs | Sentry (mobile, back-end, web) | Taux de sessions sans crash > 99,5 % |
| Traces | OpenTelemetry vers Grafana Tempo ou Better Stack | Latence fournisseur → client |
| Métriques | Prometheus / Grafana | Connexions WS, retard d'ingestion, 429 du fournisseur, file BullMQ, taux de livraison des notifications |
| Logs | Logs structurés JSON (pino) | Corrélation par `requestId` et `matchId` |
| Alertes | Grafana Alerting / PagerDuty | Retard d'ingestion > 30 s, erreurs 5xx > 1 %, file > 10 000 |

---

## 13. Tests et qualité

| Niveau | Outil | Cible |
|---|---|---|
| Unitaires | Vitest (back-end, core), Jest + React Native Testing Library (mobile) | Couverture ≥ 80 % sur `core` et le moteur de différences |
| Contrat | OpenAPI + tests de schéma (Schemathesis ou Dredd) | Aucun écart entre la spécification et l'implémentation |
| Intégration | Testcontainers (PostgreSQL, Redis) | Ingestion → diff → publication |
| E2E mobile | **Maestro** | Parcours critiques : accueil, match, favoris, notification |
| E2E web | Playwright | Back-office |
| Charge | k6 (REST + WebSocket) | 100 000 connexions WS, p95 < 2 s |
| Rejeu | Adaptateur `mock` qui rejoue un match enregistré en accéléré (×10) | Validation des événements et des notifications |
| Accessibilité | Axe (web), audits VoiceOver et TalkBack manuels | WCAG AA |

---

## 14. CI/CD et environnements

| Environnement | Back-end | Mobile | Web |
|---|---|---|---|
| `dev` | Docker Compose en local + fournisseur mock | Expo Go / *dev client* | `next dev` |
| `preview` | Déploiement par PR (Fly.io / Railway) | Canal EAS Update `preview` | Prévisualisation Vercel |
| `staging` | Fournisseur réel (clé de test) | Build interne (TestFlight / test interne Play) | `staging.makpoball.app` |
| `production` | Multi-région (UE en priorité, puis Afrique de l'Ouest et Amériques) | Stores + EAS Update `production` | `makpoball.app` |

**Pipeline GitHub Actions** : lint (ESLint, Prettier) → vérification de types (`tsc --noEmit`) → tests unitaires → tests d'intégration (Testcontainers) → build → déploiement *preview* → E2E Maestro (EAS Workflows) → promotion manuelle vers la production.

---

## 15. Structure du monorepo

```
MakpoBall/
├── apps/
│   ├── mobile/           # Expo : Android, iOS, Android TV (EXPO_TV=1)
│   ├── api/              # Fastify : REST + playback
│   ├── realtime/         # Passerelle WebSocket
│   ├── workers/          # Ingestion, diff, notifications (BullMQ)
│   └── web/              # Next.js : back-office + site vitrine (Vercel)
├── packages/
│   ├── core/             # Types de domaine, interface Provider, diff engine
│   ├── providers/        # Adaptateurs Sportmonks, API-Football, mock
│   ├── db/               # Schéma Prisma, migrations, seed
│   ├── api-client/       # Client TypeScript généré depuis l'OpenAPI
│   ├── ui/               # Design system « Luxe » (tokens + composants RN)
│   ├── i18n/             # Traductions partagées
│   └── config/           # ESLint, tsconfig, Prettier
├── infra/                # Docker, fly.toml / Terraform, k6
├── docs/                 # Ce dossier
├── turbo.json            # Turborepo
└── pnpm-workspace.yaml
```

---

## 16. Conventions

- **Langage** : TypeScript `strict` partout ; aucun `any` non justifié.
- **Commits** : Conventional Commits (`feat(mobile): …`).
- **Branches** : `main` toujours déployable ; une branche par tâche `feat/<ID-tâche>-<slug>`.
- **Revue** : toute PR d'un sous-agent est relue par l'agent « Reviewer » avant fusion.
- **Définition de « terminé »** : code et tests verts, types OK, documentation à jour, captures d'écran (UI) ou trace (back-end) jointes à la PR, critères d'acceptation de la tâche cochés.
