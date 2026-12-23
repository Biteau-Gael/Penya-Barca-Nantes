# Revue quotidienne — 2026-12-23

## Commits
Aucun nouveau commit depuis la revue du 2026-12-22 : `main` reste à `003faca` (2026-04-13) et `claude/security-review-rYo86` à `d4c82ae` (2026-04-16). Le résumé Phase 2 a déjà été fait (voir `code-review-2026-12-12.md`).

## Constats par criticité (état sur `main`, revérifié)
| Criticité | Constat | État |
|---|---|---|
| 🔴 Critique | Path traversal `/uploads/*` (`app/routes/uploads-files.ts`) | Présent sur `main`. Corrigé dans `d4c82ae`, non mergé |
| 🟠 Haute | Escalade de privilège via le champ `role` de Better Auth | Idem |
| 🟠 Haute | Rate-limit contournable via `X-Forwarded-For` | Présent |
| 🟠 Haute | `api.micro-predictions.ts` : `deadlineSeconds` jamais contrôlé côté serveur, réponse non validée contre `options` | Présent. `deadlineSeconds` vient du formulaire (ligne 24) sans borne |
| 🟡 Moyenne | `create` sans Zod, `trustedOrigins` vide sans `APP_URL`, pas de headers HTTP de sécurité, conteneur root | Partiellement corrigé dans `d4c82ae` |
| 🔵 Basse | Pas de rate-limit sur les micro-pronos, `JSON.parse` sans try/catch, N+1 à la clôture | Présent |

## Conventions de sécurité
Respectées : `.env` ignoré et absent du dépôt (seul `.env.example` est suivi) et `.claude/` ignoré.
Non respectées : les points critique et haute ci-dessus.

## Action recommandée
1. Relire et merger `claude/security-review-rYo86` dans `main`.
2. Dans `api.micro-predictions.ts`, ajouter la vérification de deadline, la validation Zod et la validation de l'option choisie.
