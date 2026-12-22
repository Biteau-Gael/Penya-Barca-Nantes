# Revue quotidienne — 2026-12-22

## Commits
Aucun nouveau commit sur `main` (HEAD `003faca`, 2026-04-13) ni sur la branche `claude/security-review-rYo86` (`d4c82ae`, 2026-04-16). Résumé Phase 2 déjà fait : voir `code-review-2026-12-12.md` et `code-review-2026-12-20.md` (branche `claude/sharp-fermi-tzdgv0`).

## Constats par criticité (état sur `main`)
| Criticité | Constat | État |
|---|---|---|
| 🔴 Critique | Path traversal `/uploads/*` (`app/routes/uploads-files.ts` : `path.join` sans garde) | Toujours présent ; corrigé seulement dans `d4c82ae` (non mergé) |
| 🟠 Haute | Escalade de privilège via champ `role` Better Auth (pas de `input: false`) | Idem, corrigé dans `d4c82ae` non mergé |
| 🟠 Haute | Rate-limit contournable via `X-Forwarded-For` forgé | Présent |
| 🟠 Haute (nouveau) | `api.micro-predictions.ts`, intent `answer` : `deadlineSeconds` jamais vérifié côté serveur, réponse non validée contre `options`, aucune vérification que le match est en cours → on peut répondre après le résultat connu | Présent |
| 🟡 Moyenne | `create` sans validation Zod (`pointsValue`, `deadlineSeconds` non bornés, `type` libre) ; `trustedOrigins` vide sans `APP_URL` ; pas de headers de sécurité HTTP ; conteneur root | Partiellement corrigé dans `d4c82ae` |
| 🔵 Basse | Pas de rate-limit sur micro-pronos ; `JSON.parse` sans try/catch ; boucle N+1 à la clôture ; chaîne corrompue (`ferm��`) dans le message d'erreur | Présent |

## Action recommandée
1. Relire et merger `claude/security-review-rYo86` dans `main` (corrige les points critique/hauts hors micro-pronos).
2. Ajouter la vérification de deadline (`created_at + deadlineSeconds`), la validation Zod et la validation de l'option dans `api.micro-predictions.ts`.
