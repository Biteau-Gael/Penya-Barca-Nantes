# Revue quotidienne — 2026-12-20

## Commits
Aucun nouveau commit sur `main` depuis le 2026-04-13 (HEAD `003faca`, fix badges Phase 2). Le résumé des commits Phase 2 existe déjà (`code-review-2026-12-12.md`, branche `claude/sharp-fermi-0f585j`) : pas de nouvelle synthèse nécessaire.

## État de sécurité de `main` (par criticité)
| Criticité | Constat | État sur main |
|---|---|---|
| 🔴 Critique | Path traversal `/uploads/*` (`uploads-files.ts`, `path.join` sans garde) | **Toujours présent** (vérifié) |
| 🟠 Haute | Escalade de privilège possible via champ `role` Better Auth (sans `input: false`) | Corrigé uniquement dans la branche non mergée |
| 🟠 Haute | Rate-limit contournable via `X-Forwarded-For` forgé (`api.auth.$.ts`) | **Toujours présent** |
| 🟠 Haute | `api.micro-predictions.ts` sans validation Zod (bornes de points/durée) | **Toujours présent** |
| 🟡 Moyenne | `trustedOrigins` vide si `APP_URL` absent ; pas de headers de sécurité HTTP ; SQL brut dans `badges.server.ts` | Les deux premiers corrigés dans la branche non mergée |
| 🔵 Basse | Pas de rate-limit sur micro-pronos ; `JSON.parse` sans try/catch (badges) | Présents |

## Action recommandée
La branche `claude/security-review-rYo86` (commit `d4c82ae`, 2026-04-16) corrige la majorité des points critiques/hauts (path traversal, rôle, headers Nginx, user non-root, rate-limit atomique, secrets par défaut) mais **n'a jamais été mergée dans `main`**. La relire et la merger est l'action prioritaire. Restent à traiter après merge : fiabilité de l'IP client (proxy de confiance), validation Zod des micro-pronos.

Détail des findings : `code-review-2026-12-12.md` et `SECURITY-REVIEW.md` (branche `claude/sharp-fermi-f0d2xi`).
