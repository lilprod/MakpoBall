# MakpoBall — Découpage des tâches et affectation aux sous-agents

> Version 1.0 — 9 décembre 2026
> Référence technique : [02-document-technique.md](02-document-technique.md)

---

## 1. Organisation des agents

Le projet est piloté par un **agent orchestrateur** (le chef de projet IA). Il lit le backlog ci-dessous, lance les sous-agents dans l'ordre des dépendances, relit leurs livrables et fusionne. Chaque sous-agent reçoit **une seule tâche**, un contexte borné (les sections utiles du document technique) et des critères d'acceptation vérifiables.

### 1.1 Règle d'affectation des modèles

| Niveau | Modèle | Quand l'utiliser | Exemples |
|---|---|---|---|
| 🔴 **Complexe** | **Claude Opus 5.5** | Architecture, concurrence, temps réel, sécurité, natif (Swift/Kotlin), DRM, décisions difficiles à défaire, revue finale | Moteur de différences, passerelle WebSocket, Live Activities, lecteur DRM, navigation TV, revue de sécurité |
| 🟠 **Standard** | **Claude Sonnet 5.5** | Fonctionnalités bien spécifiées, écrans, endpoints CRUD, intégrations documentées, tests d'intégration | Écran Match Center, endpoints REST, adaptateur fournisseur, paywall RevenueCat |
| 🟢 **Simple** | **Claude Haiku 5.5** | Tâches répétitives et mécaniques, faible risque, résultat facile à vérifier | Fichiers de traduction, données de seed, configuration lint, composants de présentation simples, documentation, captures |

**Règles complémentaires** :
- Si un sous-agent 🟢 ou 🟠 échoue deux fois aux critères d'acceptation, l'orchestrateur **réaffecte la tâche au niveau supérieur**.
- Toute tâche touchant à la **sécurité, aux paiements ou aux droits vidéo** est au minimum 🟠 et **relue par Opus**.
- Les tâches sans dépendance entre elles sont **lancées en parallèle** (colonne « Parallèle » ci-dessous).

### 1.2 Rôles d'agents

| Rôle | Modèle par défaut | Responsabilité |
|---|---|---|
| `orchestrator` | Opus 5.5 | Planification, lancement, suivi, arbitrage, fusion |
| `architect` | Opus 5.5 | Socle, contrats, choix techniques |
| `backend-dev` | Sonnet 5.5 (Opus pour le temps réel) | API, workers, base de données |
| `mobile-dev` | Sonnet 5.5 (Opus pour le natif) | Écrans Expo, hooks, navigation |
| `designer-ui` | Sonnet 5.5 | Design system, composants, maquettes |
| `native-dev` | Opus 5.5 | Swift (ActivityKit, WidgetKit), Kotlin (Glance, TV) |
| `qa-engineer` | Sonnet 5.5 | Tests E2E Maestro, k6, plans de test |
| `devops` | Sonnet 5.5 | CI/CD, infrastructure, monitoring |
| `docs-i18n` | Haiku 5.5 | Traductions, README, changelog |
| `reviewer` | Opus 5.5 | Revue de code de chaque PR (correction, sécurité, performance) |

---

## 2. Backlog détaillé

**Légende** : 🔴 Opus · 🟠 Sonnet · 🟢 Haiku · Charge en jours-agent estimés (J) · ∥ = parallélisable avec les autres tâches ∥ de la même vague.

### Phase 0 — Cadrage et socle (vague 0)

| ID | Tâche | Rôle | Modèle | Dépend de | ∥ | Charge | Critères d'acceptation |
|---|---|---|---|---|---|---|---|
| T0.1 | Initialiser le monorepo pnpm + Turborepo (structure §15), TS strict, ESLint, Prettier, Husky, commitlint | devops | 🟢 Haiku | — | ∥ | 0,5 | `pnpm i && pnpm lint && pnpm typecheck` passent sur un repo vide |
| T0.2 | Définir les types de domaine et l'interface `FootballDataProvider` dans `packages/core` | architect | 🔴 Opus | T0.1 | | 1 | Types couvrant §6.1 et §6.3, documentés en JSDoc, revus |
| T0.3 | Schéma Prisma + migrations + seed (compétitions §2) | backend-dev | 🟠 Sonnet | T0.2 | ∥ | 1 | `prisma migrate dev` OK ; le seed crée les 40+ compétitions |
| T0.4 | Docker Compose local : PostgreSQL 16, Redis 7, Mailpit | devops | 🟢 Haiku | T0.1 | ∥ | 0,5 | `docker compose up` ; sondes de santé vertes |
| T0.5 | Pipeline GitHub Actions (lint, types, tests, build) | devops | 🟠 Sonnet | T0.1 | ∥ | 1 | Pipeline vert sur une PR de test ; cache pnpm actif |
| T0.6 | Jetons du design system « Luxe » (`packages/ui/tokens`), thèmes sombre et clair, polices Geist | designer-ui | 🟠 Sonnet | T0.1 | ∥ | 1 | Storybook RN affichant la palette, la typographie et les espacements |
| T0.7 | Maquettes haute fidélité (Figma) des 8 écrans du MVP + écrans TV | designer-ui | 🟠 Sonnet | T0.6 | | 3 | Maquettes validées par le chef de projet ; dark et light |
| T0.8 | Banc d'essai des fournisseurs de données (Sportmonks vs API-Football) : couverture, latence, coût | architect | 🟠 Sonnet | — | ∥ | 1 | Rapport comparatif chiffré sur 3 journées réelles |

### Phase 1 — MVP live score

#### Lot A — Back-end données (vague 1)

| ID | Tâche | Rôle | Modèle | Dépend de | ∥ | Charge | Critères d'acceptation |
|---|---|---|---|---|---|---|---|
| A1 | Adaptateur `mock` : rejoue des matchs enregistrés en accéléré | backend-dev | 🟠 Sonnet | T0.2 | ∥ | 1 | Rejoue un match complet en 9 min (×10) avec tous les événements |
| A2 | Adaptateur fournisseur choisi (Sportmonks ou API-Football), avec mapping vers le domaine | backend-dev | 🟠 Sonnet | T0.2, T0.8 | ∥ | 3 | Tests de contrat sur des réponses enregistrées ; 100 % des statuts mappés |
| A3 | Workers d'ingestion BullMQ avec polling adaptatif (§6.2), verrous et backoff | backend-dev | 🔴 Opus | A1, T0.3 | | 3 | Aucun appel en double ; respecte le quota ; reprise après crash |
| A4 | **Moteur de différences** + événements de domaine idempotents (§6.3) | backend-dev | 🔴 Opus | T0.2 | ∥ | 3 | 100 % des cas du rejeu détectés ; aucun doublon ; but annulé (VAR) géré ; couverture ≥ 90 % |
| A5 | Publication sur Redis Streams / PubSub + persistance | backend-dev | 🟠 Sonnet | A3, A4 | | 1 | Événements consultables par `seq` sur une fenêtre de 10 min |
| A6 | API REST Fastify : endpoints matchs, compétitions, classements, équipes, joueurs, recherche (§6.5), schémas Zod, OpenAPI | backend-dev | 🟠 Sonnet | T0.3 | ∥ | 4 | Spécification OpenAPI générée ; tests d'intégration ; en-têtes de cache corrects |
| A7 | Classement live (recalculé pendant les matchs) | backend-dev | 🟠 Sonnet | A5 | | 1 | Le classement bouge à chaque but en cours de match ; tests sur les égalités (règles par compétition) |
| A8 | Authentification (Apple, Google, e-mail, invité), JWT et rotation | backend-dev | 🔴 Opus | A6 | | 2 | Tests de sécurité : rejeu de jeton, expiration, révocation |
| A9 | Endpoints `/me`, favoris, préférences, appareils | backend-dev | 🟠 Sonnet | A8 | | 1 | CRUD testé ; fusion des favoris invité vers compte |
| A10 | Génération du client TS `packages/api-client` depuis l'OpenAPI | devops | 🟢 Haiku | A6 | | 0,5 | Script `pnpm gen:api` ; types à jour dans la CI |

#### Lot B — Temps réel et notifications (vague 2)

| ID | Tâche | Rôle | Modèle | Dépend de | ∥ | Charge | Critères d'acceptation |
|---|---|---|---|---|---|---|---|
| B1 | **Passerelle WebSocket** : topics, `seq`, rejeu, snapshot, limites, adaptateur Redis (§6.6) | backend-dev | 🔴 Opus | A5 | ∥ | 4 | 3 instances ; un client reconnecté ne perd aucun événement ; test k6 à 20 000 connexions sur un nœud |
| B2 | Repli SSE + polling | backend-dev | 🟠 Sonnet | B1 | | 1 | Le client bascule automatiquement si le WS est bloqué |
| B3 | Dispatcher de notifications : FCM, APNs, sujets, préférences, heures silencieuses, déduplication (§6.7) | backend-dev | 🔴 Opus | A5, A9 | ∥ | 3 | Notification de but reçue en moins de 5 s (p95) sur un appareil réel ; zéro doublon sur le rejeu |
| B4 | Modèles de notifications localisés FR/EN | docs-i18n | 🟢 Haiku | B3 | | 0,5 | Tous les types d'événements couverts, pluriels corrects |

#### Lot C — Application mobile (vague 1 à 3)

| ID | Tâche | Rôle | Modèle | Dépend de | ∥ | Charge | Critères d'acceptation |
|---|---|---|---|---|---|---|---|
| C1 | Initialiser l'app Expo (Router, nouvelle architecture, Hermes), dev client, EAS config, variables d'environnement | mobile-dev | 🟠 Sonnet | T0.1 | ∥ | 1 | Build dev Android et iOS fonctionnel sur EAS |
| C2 | Composants de base du design system : `Text`, `Surface`, `GlassView` (avec repli), `Badge`, `Button`, `Icon`, `Skeleton` | designer-ui | 🟠 Sonnet | T0.6, C1 | ∥ | 2 | Storybook ; `reduceTransparency` et `reduceMotion` respectés |
| C3 | Composants métier : `MatchCard`, `LiveHeroCard`, `ScoreHeader`, `StatBar`, `StandingsTable` | designer-ui | 🟠 Sonnet | C2 | | 3 | Conformes aux maquettes à 2 px près ; snapshots de test |
| C4 | `EventTimeline` + `PitchLineup` (terrain 2D en SVG, formations) | mobile-dev | 🔴 Opus | C2 | ∥ | 3 | Toutes les formations courantes (4-3-3, 3-5-2, 4-2-3-1…) ; 60 fps au défilement |
| C5 | Couche données : TanStack Query + client API + persistance MMKV + gestion hors ligne | mobile-dev | 🟠 Sonnet | A10, C1 | ∥ | 2 | Lancement hors ligne affichant les dernières données |
| C6 | Client temps réel : connexion, abonnement aux topics selon l'écran visible, mise à jour du cache Query, reconnexion avec `seq` | mobile-dev | 🔴 Opus | B1, C5 | | 2 | Arrière-plan / premier plan géré ; aucune fuite d'abonnement ; batterie raisonnable |
| C7 | Écran Aujourd'hui (F01, F02) + sélecteur de date | mobile-dev | 🟠 Sonnet | C3, C5 | ∥ | 2 | 300 matchs défilent à 60 fps ; favoris en tête |
| C8 | Écran Match Center (F03-F06) avec onglets | mobile-dev | 🟠 Sonnet | C3, C4, C6 | | 3 | Mise à jour live sans rechargement ; animation de but |
| C9 | Écrans Compétitions, Compétition, Classement (F07, F08) | mobile-dev | 🟠 Sonnet | C3, C5 | ∥ | 2 | Coupes : vue tableau final ; zones colorées |
| C10 | Écrans Équipe et Recherche (F09, F15) | mobile-dev | 🟠 Sonnet | C3, C5 | ∥ | 2 | Recherche avec anti-rebond (*debounce*) et résultats groupés |
| C11 | Favoris + onboarding (choix des clubs au premier lancement) (F11) | mobile-dev | 🟠 Sonnet | C5, A9 | ∥ | 1,5 | Mode invité, puis fusion à la connexion |
| C12 | Connexion Apple, Google, e-mail (F16) | mobile-dev | 🟠 Sonnet | A8, C1 | ∥ | 1,5 | Conforme aux règles d'Apple (Sign in with Apple obligatoire si Google est proposé) |
| C13 | Notifications push côté app : permission, jeton, préférences, deep link vers le match | mobile-dev | 🟠 Sonnet | B3, C11 | | 1,5 | Un tap sur la notification ouvre le bon match, à froid comme à chaud |
| C14 | Réglages, RGPD (CMP), langue, fuseau, thème (F20) | mobile-dev | 🟢 Haiku | C2 | ∥ | 1 | Changement de langue à chaud ; export et suppression du compte fonctionnels |
| C15 | Traductions FR et EN de toute l'interface | docs-i18n | 🟢 Haiku | C7-C14 | | 0,5 | 0 clé manquante (vérification dans la CI) |
| C16 | Accessibilité : libellés, ordre de focus, Dynamic Type | qa-engineer | 🟠 Sonnet | C7-C14 | | 1 | Audit VoiceOver et TalkBack sans blocage |

#### Lot D — Web, infra et qualité (en parallèle des lots A à C)

| ID | Tâche | Rôle | Modèle | Dépend de | ∥ | Charge | Critères d'acceptation |
|---|---|---|---|---|---|---|---|
| D1 | Back-office Next.js sur Vercel (design Geist) : compétitions, overrides, notifications éditoriales (B01, B04, B06) | backend-dev | 🟠 Sonnet | A6 | ∥ | 3 | SSO, rôles, journal d'audit |
| D2 | Site vitrine (landing page) + pages de partage de match `/match/{id}` (Open Graph) | designer-ui | 🟠 Sonnet | A6 | ∥ | 1,5 | Lighthouse ≥ 95 ; liens universels configurés |
| D3 | Infrastructure de production (Fly.io / AWS), Cloudflare, secrets, sauvegardes PostgreSQL | devops | 🔴 Opus | A6, B1 | | 2 | Restauration de sauvegarde testée ; WAF actif |
| D4 | Observabilité : Sentry, OpenTelemetry, tableaux de bord, alertes (§12) | devops | 🟠 Sonnet | D3 | | 1,5 | Une alerte de test est reçue |
| D5 | Tests E2E Maestro des parcours critiques | qa-engineer | 🟠 Sonnet | C7-C13 | | 2 | 5 parcours verts dans la CI EAS |
| D6 | Tests de charge k6 (REST + WS 100 000 connexions) | qa-engineer | 🟠 Sonnet | B1, D3 | | 1,5 | Rapport : p95 < 2 s confirmé ou goulets identifiés |
| D7 | **Revue de sécurité** de bout en bout (API, auth, mobile, infra) | reviewer | 🔴 Opus | A8, D3 | | 1,5 | Aucune vulnérabilité critique ou élevée ouverte |
| D8 | Fiches stores (captures, textes FR/EN, politique de confidentialité) | docs-i18n | 🟢 Haiku | C7-C14 | ∥ | 1 | Fiches complètes pour le Play Store et l'App Store |
| D9 | Soumission sur les stores (EAS Submit), réponses aux reviewers | devops | 🟠 Sonnet | D5, D7, D8 | | 1 | Applications publiées en test interne, puis en production |

### Phase 2 — Premium et expérience avancée

| ID | Tâche | Rôle | Modèle | Dépend de | Charge | Critères d'acceptation |
|---|---|---|---|---|---|---|
| E1 | Abonnement RevenueCat + paywall + suppression des publicités | mobile-dev | 🟠 Sonnet | P1 | 2 | Achat, restauration et expiration testés en sandbox |
| E2 | Intégration AdMob + consentement UMP + ATT | mobile-dev | 🟠 Sonnet | P1 | 1,5 | Aucune publicité avant consentement ; aucune pour les Premium |
| E3 | **Live Activities et Dynamic Island** (module natif Swift + push APNs `liveactivity`) | native-dev | 🔴 Opus | B3 | 4 | Score mis à jour sur l'écran verrouillé en moins de 5 s ; fin automatique |
| E4 | Notification Android « en cours » (score live) | native-dev | 🔴 Opus | B3 | 2 | Mise à jour sans réveil excessif ; conforme à Android 14+ |
| E5 | Widgets iOS (WidgetKit) et Android (Glance) | native-dev | 🔴 Opus | A9 | 3 | 3 tailles ; rafraîchissement dans le respect des budgets système |
| E6 | Page joueur + statistiques avancées (xG, cartes de chaleur si disponibles) | mobile-dev | 🟠 Sonnet | P1 | 2 | Données affichées quand le fournisseur les fournit, sinon masquées |
| E7 | Langues ES, PT, DE, IT, AR (RTL) | docs-i18n | 🟢 Haiku | P1 | 1 | Mise en page RTL vérifiée par captures |
| E8 | Recherche Meilisearch | backend-dev | 🟠 Sonnet | P1 | 1 | Résultats en moins de 50 ms ; tolérance aux fautes |

### Phase 3 — Vidéo sous licence (**après signature d'au moins un accord de droits**)

| ID | Tâche | Rôle | Modèle | Dépend de | Charge | Critères d'acceptation |
|---|---|---|---|---|---|---|
| V1 | Registre des droits + gestion des flux dans le back-office (B02, B03) | backend-dev | 🔴 Opus | D1 | 3 | Impossible de créer un flux sans droit actif ni référence de contrat |
| V2 | Service de lecture `/playback/session` : droits, territoire, abonnement, limite de flux, URL signée, jeton DRM | backend-dev | 🔴 Opus | V1 | 3 | Tests : pays hors territoire refusé, 3e flux refusé, jeton expiré refusé |
| V3 | Intégration multi-DRM (Widevine, FairPlay) avec le fournisseur choisi | native-dev | 🔴 Opus | V2 | 3 | Lecture DRM sur un Android et un iPhone réels ; capture d'écran bloquée |
| V4 | Lecteur vidéo : ABR, Picture-in-Picture, AirPlay, Cast, score en surimpression, QoE | mobile-dev | 🔴 Opus | V3, C6 | 4 | Démarrage en moins de 3 s en 4G ; rebuffering < 1 % |
| V5 | Highlights officiels rattachés aux matchs | mobile-dev | 🟠 Sonnet | V1 | 1,5 | Uniquement depuis les sources déclarées au registre |
| V6 | Revue juridique et sécurité du module vidéo | reviewer | 🔴 Opus | V1-V5 | 1 | Checklist droits, DRM et géoblocage validée |

### Phase 4 — Android TV

| ID | Tâche | Rôle | Modèle | Dépend de | Charge | Critères d'acceptation |
|---|---|---|---|---|---|---|
| TV1 | Configuration `react-native-tvos` / `EXPO_TV=1`, manifest Leanback, bannière | mobile-dev | 🟠 Sonnet | P1 | 1 | Build qui s'installe sur un émulateur et un appareil Android TV |
| TV2 | **Système de focus D-pad** et composants TV (rangées, cartes focalisables) | native-dev | 🔴 Opus | TV1 | 3 | Navigation sans piège de focus ; retour cohérent |
| TV3 | Écrans TV : accueil, match, compétitions, réglages | mobile-dev | 🟠 Sonnet | TV2 | 3 | Lisibilité à 3 m ; conforme aux règles de qualité Android TV |
| TV4 | Lecteur TV plein écran + télécommande (lecture, pause, avance) | native-dev | 🔴 Opus | V4, TV2 | 2 | Contrôles de la télécommande fonctionnels |
| TV5 | Tests sur appareils d'entrée de gamme et optimisation | qa-engineer | 🟠 Sonnet | TV3 | 1,5 | 60 fps sur la navigation, ou dégradation propre |
| TV6 | Publication Play Store (piste TV) | devops | 🟢 Haiku | TV5 | 0,5 | Application TV en test interne |

---

## 3. Récapitulatif par modèle

| Modèle | Nombre de tâches | Charge estimée (J) | Part |
|---|---|---|---|
| 🔴 Opus 5.5 | 20 | ≈ 52,5 | Le cœur risqué : temps réel, natif, sécurité, DRM, TV |
| 🟠 Sonnet 5.5 | 38 | ≈ 65,5 | Le gros des fonctionnalités |
| 🟢 Haiku 5.5 | 9 | ≈ 6 | Socle, traductions, fiches stores |
| **Total** | **67** | **≈ 124** | |

> Les charges sont des ordres de grandeur pour un sous-agent assisté d'une revue humaine. Elles ne tiennent pas compte des délais externes (stores, contrats, fournisseurs).

---

## 4. Ordonnancement (vagues)

```
Vague 0 : T0.1 → (T0.2 ∥ T0.4 ∥ T0.5 ∥ T0.6 ∥ T0.8) → (T0.3 ∥ T0.7)
Vague 1 : A1 ∥ A2 ∥ A4 ∥ A6 ∥ C1 → C2 ∥ C5 ; A3 → A5 ; A10
Vague 2 : B1 ∥ B3 ∥ A7 ∥ A8 → A9 ; C3 ∥ C4 ; D1 ∥ D2
Vague 3 : C6 → C8 ; C7 ∥ C9 ∥ C10 ∥ C11 ∥ C12 ∥ C14 ; B2 ; B4 ; D3 → D4
Vague 4 : C13 ; C15 ; C16 ; D5 ∥ D6 ∥ D7 ∥ D8 → D9   ⇒  🚀 Lancement du MVP
Vague 5 : E1 … E8  (Premium)
Vague 6 : V1 … V6  (seulement si un contrat de droits est signé)
Vague 7 : TV1 … TV6
```

**Chemin critique du MVP** : T0.1 → T0.2 → A4 → A5 → B1 → C6 → C8 → D5 → D9.

---

## 5. Modèle de brief pour un sous-agent

L'orchestrateur utilise ce gabarit pour chaque délégation :

```markdown
# Mission : {ID} — {Titre}
Rôle : {role}   Modèle : {modèle}   Branche : feat/{ID}-{slug}

## Contexte
MakpoBall est une application de suivi de matchs de football en direct (Expo/React Native + Fastify/Node + PostgreSQL + Redis).
Sections du document technique à lire : docs/02-document-technique.md §{x}, §{y}.
Code déjà livré utile : {chemins}.

## Objectif
{Description précise de ce qui doit exister à la fin.}

## Contraintes
- TypeScript strict, aucune dépendance nouvelle sans justification dans la PR.
- Respect des conventions §16 et du design system §10 (si UI).
- Aucune source vidéo non déclarée au registre des droits. Aucun scraping de flux tiers.
- Ne modifie pas les fichiers hors de : {périmètre}.

## Critères d'acceptation
- [ ] {critère 1}
- [ ] {critère 2}
- [ ] Tests ajoutés et verts ; `pnpm lint && pnpm typecheck && pnpm test` passent.

## Livrable
PR en brouillon avec : résumé, captures (UI) ou traces (back-end), points ouverts.
Rends compte en 10 lignes maximum : fait / non fait / risques.
```
