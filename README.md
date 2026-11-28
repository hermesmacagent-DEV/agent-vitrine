# Page Vitrine — Workflow Multi-Agents IA

> **STATUT : PAUSE** — Pause officielle depuis le 28/11/2026 (doctrine v4) : aucun livrable en cours, seuls les crons de supervision déjà recettés continuent. Reprise sur ordre de Seydou.

Page vitrine immersive présentant le workflow d'agents IA spécialisés.

## Équipe

| Agent | Rôle | Outil |
|-------|------|-------|
| PO | Spécifications fonctionnelles | Hermes (GLM) |
| Designer | Maquettes UI/UX | Claude Code (Max) |
| Dev | Code de production | Claude Code (Max) |
| QA | Tests et validation | Hermes (GLM) |

## Stack

- HTML/CSS/JS vanilla (zéro framework)
- Google Fonts (Fraunces + Inter)
- SVG inline (avatars + fil conducteur)
- Intersection Observer (scroll cinématique)
- 100dvh sections, mobile-first

## Structure

```
├── index.html              # Page de production
├── design/                 # Maquettes HTML
├── docs/specs/             # Specs fonctionnelles (PO)
├── docs/design/            # Direction artistique + guide style (Designer)
├── docs/technical/         # Doc technique (Dev)
└── docs/qa/                # Cahiers de tests (QA)
```

## Voir la page

Ouvrir `index.html` dans un navigateur.
