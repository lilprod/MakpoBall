# MakpoBall

Application de suivi en direct des matchs de football (Premier League, Ligue 1, LaLiga, Bundesliga, Serie A, Liga Portugal, coupes nationales, compétitions UEFA, FIFA, CAF…), pour Android et iOS, puis Android TV.

## Documentation projet

| # | Document | Contenu |
|---|---|---|
| 01 | [Étude de faisabilité](docs/01-etude-de-faisabilite.md) | Faisabilité technique, juridique (droits vidéo) et économique ; risques ; planning |
| 02 | [Document technique](docs/02-document-technique.md) | Architecture, stack, API, temps réel, modèle de données, design system « Luxe », sécurité, tests, CI/CD |
| 03 | [Découpage des tâches](docs/03-decoupage-taches-agents.md) | Backlog de 67 tâches, dépendances, affectation des modèles (Opus / Sonnet / Haiku), vagues |
| 04 | [Prompt maître](docs/04-prompt-maitre.md) | Prompt complet de l'agent orchestrateur + exemples de briefs de sous-agents |

## Stack en bref

Expo / React Native (Android, iOS, Android TV) · Fastify + Node.js · PostgreSQL · Redis · WebSocket · Next.js sur Vercel (back-office) · FCM / APNs.

> La vidéo en direct n'est diffusée qu'à partir de flux **sous licence**, rattachés à un registre des droits. Voir l'étude de faisabilité, §4.
