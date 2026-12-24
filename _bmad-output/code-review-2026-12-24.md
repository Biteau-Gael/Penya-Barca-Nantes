# Revue quotidienne — 2026-12-24

## Commits
Aucun nouveau commit : `main` reste à `003faca` (2026-04-13) et `claude/security-review-rYo86` à `d4c82ae` (2026-04-16). Résumé Phase 2 déjà fait (voir `code-review-2026-12-12.md`).

## Constats par criticité (inchangés depuis 2026-12-23)
| Criticité | Constat | État |
|---|---|---|
| 🔴 Critique | Path traversal `/uploads/*` (`app/routes/uploads-files.ts`) | Présent sur `main` ; corrigé dans `d4c82ae`, non mergé |
| 🟠 Haute | Escalade de privilège via le champ `role` de Better Auth | Idem |
| 🟠 Haute | Rate-limit contournable via `X-Forwarded-For` | Présent |
| 🟠 Haute | `api.micro-predictions.ts` : deadline non contrôlée côté serveur, réponse non validée contre `options` | Présent |
| 🟡 Moyenne | `create` sans Zod, `trustedOrigins` vide sans `APP_URL`, pas de headers de sécurité HTTP, conteneur root | Partiellement corrigé dans `d4c82ae` |
| 🔵 Basse | Pas de rate-limit micro-pronos, `JSON.parse` sans try/catch, N+1 à la clôture | Présent |

## Conventions de sécurité
Respectées : `.env` ignoré (seul `.env.example` suivi). Non respectées : points critique et hautes ci-dessus.

## Action recommandée
1. Relire et merger `claude/security-review-rYo86` dans `main`.
2. Sécuriser `api.micro-predictions.ts` (deadline, Zod, validation de l'option).
