# MakpoBall — Étude de faisabilité

> Version 1.0 — 9 décembre 2026
> Rédigé par : Chef de projet MakpoBall
> Statut : à valider par le sponsor

---

## 1. Résumé exécutif

MakpoBall est une application mobile (Android, iOS), puis Android TV, de **suivi en direct des matchs de football** : scores, événements minute par minute, compositions, statistiques, classements, notifications. À terme, elle doit aussi permettre de **regarder des matchs en direct**.

| Volet | Faisabilité technique | Faisabilité juridique / financière | Verdict |
|---|---|---|---|
| Scores et données en direct (live score) | ✅ Élevée | ✅ Données sous licence d'un fournisseur (30 € à 1 500 €/mois pour démarrer) | **GO, c'est le MVP** |
| Notifications, widgets, Live Activities | ✅ Élevée | ✅ Aucun obstacle | **GO** |
| Résumés vidéo / highlights | ✅ Élevée | ⚠️ Seulement via des sources officielles (chaînes YouTube officielles, partenaires sous licence) | **GO sous conditions** |
| Streaming de matchs en direct | ✅ Faisable techniquement (HLS/DASH + DRM) | ❌ Droits TV très chers et exclusifs par territoire | **GO seulement avec des flux sous licence** |
| Application Android TV | ✅ Élevée (même base de code) | Mêmes règles que pour le streaming | **GO en phase 4** |

**Recommandation** : lancer d'abord une application de **live score de qualité supérieure**. Elle est légale, monétisable et techniquement maîtrisée. On conçoit dès le départ une couche de lecture vidéo **neutre vis-à-vis du fournisseur**, qui **n'accepte que des flux sous licence** (DRM, géoblocage, droits par territoire). On l'active compétition par compétition, au fil des accords de droits.

---

## 2. Analyse des applications citées en référence

| Application | Ce qu'on retient | Ce qu'on **ne reproduit pas** |
|---|---|---|
| Mikka Football | Liste des matchs du jour claire, accès rapide au direct, navigation par compétition | Les flux vidéo dont l'origine n'est pas licenciée |
| Hola Football | Page match riche (score, événements, compos), nombreux championnats couverts | Les liens de streaming non autorisés |
| Cricfy TV | Approche « chaînes » / multi-sports, expérience TV simple | La rediffusion non autorisée de chaînes payantes |

**Point d'attention majeur** : ces applications sont connues pour diffuser des flux **sans détenir les droits**. Elles sont régulièrement retirées du Play Store et de l'App Store, bloquées par les FAI (en France, l'Arcom ordonne des blocages ; LaLiga, la Premier League et beIN poursuivent activement ces services), et leurs éditeurs s'exposent à des poursuites pour contrefaçon. **MakpoBall reprend leurs bonnes idées d'ergonomie, pas leur modèle de diffusion**, et garde sa propre identité visuelle.

---

## 3. Faisabilité technique

### 3.1 Données football en direct

Le marché propose des API qui couvrent plus de 1 000 compétitions, avec une latence de quelques secondes :

| Fournisseur | Couverture | Latence typique | Coût indicatif | Usage conseillé |
|---|---|---|---|---|
| **API-Football (api-sports.io)** | Plus de 1 100 ligues et coupes | ~15 s (rafraîchissement) | 0 à ~40 $/mois (Pro), plans supérieurs ensuite | Prototype et MVP |
| **Sportmonks Football API** | Plus de 2 500 ligues | Quelques secondes | De ~40 €/mois à plusieurs centaines d'€/mois | MVP puis croissance |
| **football-data.org** | Environ 12 compétitions majeures (gratuit) | Différé possible | Gratuit / faible | Développement et tests uniquement |
| **Sportradar / Stats Perform (Opta)** | Mondiale, données officielles | Moins d'1 à 3 s, push | Sur devis (de 10 k€ à plus de 100 k€/an) | Échelle, crédibilité, paris |

> Les prix sont indicatifs et doivent être confirmés auprès des fournisseurs pendant la phase 0.

**Conclusion** : faisable. L'architecture prévoit une **couche d'adaptation** (*provider adapter*) pour changer de fournisseur sans toucher aux applications.

### 3.2 Multiplateforme : Android, iOS, puis Android TV

- **React Native + Expo** (SDK récent, nouvelle architecture) : une seule base de code TypeScript pour Android et iOS.
- **Android TV / tvOS** : le fork `react-native-tvos`, pris en charge par Expo (`EXPO_TV=1`), réutilise **70 à 80 % du code** : la logique, l'API et l'état sont partagés, seuls les écrans « 10 pieds » et la navigation au D-pad sont spécifiques.
- **Alternative étudiée** : Flutter. Il est écarté parce que l'écosystème JS/TS est commun avec le back-end et le back-office (Next.js sur Vercel) et qu'Expo apporte EAS Build, EAS Update et les mises à jour à distance.

### 3.3 Temps réel

- Ingestion par *polling* intelligent : 5 à 15 s sur les matchs en cours, 1 h ou plus hors match, ou par *webhooks* et *push* quand le fournisseur le permet.
- Diffusion aux clients par **WebSocket** (Socket.IO / uWebSockets), avec repli en **SSE** et en polling.
- Objectif : **moins de 5 s** entre la réception d'un événement chez nous et son affichage ou sa notification.

### 3.4 Vidéo en direct (sous licence uniquement)

- Formats : HLS (iOS, Android, TV) et DASH (Android, TV).
- DRM : **Widevine** (Android, Android TV) et **FairPlay** (iOS), via un service multi-DRM (BuyDRM, EZDRM, Axinom, PallyCon, etc.).
- Lecteur : `react-native-video` v6, qui gère la DRM, l'ABR, le Picture-in-Picture et la TV.
- Distribution : un CDN vidéo du partenaire ayant les droits, ou un CDN propre (Mux, AWS MediaPackage + CloudFront) si les flux nous sont livrés.
- Autorisation : jetons de lecture signés et éphémères, géorestriction par IP / pays, limite de flux simultanés.

**Conclusion** : faisable techniquement, avec un effort moyen à élevé. **Bloquant non technique : les droits.**

---

## 4. Faisabilité juridique

### 4.1 Droits de diffusion

- Les droits TV des grands championnats sont **exclusifs par territoire** et se négocient en **centaines de millions, voire en milliards d'euros par saison** (Premier League, LaLiga, Ligue 1, Serie A, Bundesliga, Ligue des champions).
- Diffuser un match sans licence relève de la **contrefaçon** : retrait des stores, blocage des domaines, poursuites civiles et pénales, saisie des revenus publicitaires.
- **Voies légales réalistes pour MakpoBall** :
  1. **Live score uniquement** au lancement : les données factuelles sous licence d'un fournisseur sont légales.
  2. **Partenariats de distribution** avec des détenteurs de droits ou des plateformes OTT (renvoi vers leur application, ou intégration du flux par contrat de sous-licence).
  3. **Compétitions « accessibles »** : championnats nationaux de second rang, ligues africaines, féminines, jeunes ou régionales, matchs amicaux. Les droits y sont négociables directement auprès des fédérations et ligues, souvent pour des montants modestes.
  4. **Contenus officiels gratuits** : chaînes officielles des ligues et clubs (YouTube et autres intégrations autorisées) pour les résumés et les conférences de presse.
- Le code doit **interdire techniquement** l'ajout d'une source vidéo non déclarée dans le registre des droits (voir document technique, §7).

### 4.2 Données et marques

- Les logos de clubs et de compétitions sont des marques protégées. On les utilise uniquement s'ils sont fournis sous licence par le fournisseur de données, sinon on affiche des écussons génériques ou les initiales.
- Les données « officielles » (Opta, Sportradar, Genius Sports) peuvent être exigées pour certains usages (paris).

### 4.3 RGPD et stores

- RGPD : consentement (CMP) pour la publicité et l'analytics, minimisation des données, DPA signé avec chaque sous-traitant, droit à l'effacement.
- Apple : le contenu numérique (abonnement premium) doit passer par l'achat in-app ; App Tracking Transparency (ATT) s'applique à la publicité.
- Google Play : règles « Media & Video » et « Intellectual Property » (des preuves de droits seront demandées pour le streaming).

---

## 5. Faisabilité économique

### 5.1 Coûts estimatifs (hors droits vidéo)

| Poste | MVP (6 premiers mois) | Croissance (par mois) |
|---|---|---|
| API de données football | 40 à 300 €/mois | 300 à 2 000 €/mois, ou plus de 10 k€/an pour Sportradar |
| Infrastructure (API, WebSocket, Redis, PostgreSQL) | 50 à 200 €/mois | 500 à 3 000 €/mois selon l'audience |
| CDN, images, monitoring (Sentry, logs) | 0 à 100 €/mois | 200 à 800 €/mois |
| Comptes stores | 99 $/an (Apple) + 25 $ une fois (Google) | — |
| Expo EAS (builds, mises à jour) | 0 à 99 $/mois | 99 à 999 $/mois |
| Multi-DRM + CDN vidéo (phase 3) | — | À l'usage (Go servis), 0,5 k€ à 10 k€ ou plus par mois |

### 5.2 Modèle de revenus

1. **Freemium + publicité** (AdMob, bannières natives et interstitiels non intrusifs) dans les écrans de scores.
2. **MakpoBall Premium** (abonnement via RevenueCat) : sans publicité, statistiques avancées, alertes illimitées, widgets et Live Activities avancés, thèmes.
3. **Pass vidéo** (phase 3) : par compétition ou par match, selon les accords de droits, avec partage de revenus avec le détenteur des droits.
4. **Affiliation** : renvoi vers les diffuseurs officiels (commission par abonnement).

---

## 6. Risques et mitigations

| # | Risque | Probabilité | Impact | Mitigation |
|---|---|---|---|---|
| R1 | Absence de droits vidéo pour les grands championnats | Élevée | Élevé | MVP sans vidéo, compétitions accessibles, partenariats OTT, affiliation |
| R2 | Coût ou limites de l'API de données | Moyenne | Moyen | Couche d'adaptation, cache Redis agressif, polling adaptatif |
| R3 | Pics de charge (derbies, finales) | Élevée | Élevé | WebSocket horizontal (Redis pub/sub), CDN, tests de charge à 100 k connexions |
| R4 | Rejet par les stores | Moyenne | Élevé | Aucune source vidéo non licenciée, preuves de droits, respect des règles IAP |
| R5 | Latence perçue face aux concurrents | Moyenne | Moyen | Fournisseur premium quand l'audience le justifie, push serveur, mise à jour optimiste |
| R6 | Fragmentation Android TV (D-pad, performances) | Moyenne | Moyen | Phase dédiée, tests sur appareils réels (Chromecast avec Google TV, Shield, Mi Box) |
| R7 | Conformité RGPD et ATT | Faible | Élevé | CMP certifiée, revue juridique avant lancement |

---

## 7. Planning macro

| Phase | Contenu | Durée estimée |
|---|---|---|
| **P0 — Cadrage** | Choix du fournisseur de données, design system, maquettes, architecture, CI/CD | 2 à 3 semaines |
| **P1 — MVP live score** | Matchs du jour, page match, compétitions, classements, équipes, favoris, notifications | 8 à 10 semaines |
| **P2 — Premium** | Abonnement, Live Activities / Dynamic Island, widgets, statistiques avancées, multilingue étendu | 4 à 6 semaines |
| **P3 — Vidéo sous licence** | Registre des droits, lecteur DRM, back-office des flux, highlights officiels | 6 à 8 semaines, **après signature d'au moins un accord** |
| **P4 — Android TV** | Interface 10 pieds, navigation D-pad, lecteur TV, publication Play Store TV | 4 à 6 semaines |

**Durée totale jusqu'à la v1 mobile complète (P0 à P2)** : environ 4 à 5 mois, avec une équipe réduite assistée par des agents IA.

---

## 8. Décision attendue du sponsor

1. Valider le **MVP sans streaming** (P0 à P2).
2. Valider le budget du fournisseur de données (recommandation : **Sportmonks** ou **API-Football Pro** pour démarrer).
3. Mandater une **démarche commerciale et juridique** pour obtenir au moins un accord de droits vidéo avant de lancer P3.
