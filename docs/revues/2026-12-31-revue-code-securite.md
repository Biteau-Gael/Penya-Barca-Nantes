# Revue de code & sécurité — 2026-12-31

Périmètre : `main` (HEAD `003faca`, 2026-04-13). **Aucun nouveau commit** depuis la revue du 2026-12-30 (résumé des commits : voir `2026-12-27-revue-code-securite.md`). Points revérifiés dans le code ce jour.

## CRITIQUE
1. Correctifs `d4c82ae` (branche `claude/security-review-rYo86`) toujours non fusionnés dans `main` :
   - `role` sans `input: false` dans `auth.server.ts` (auto-attribution du rôle admin à l'inscription) ;
   - `uploads-files.ts:5` : `path.join` sans garde (path traversal / lecture de fichiers arbitraires).
2. Dépendances vulnérables (`npm audit`, cf. 27/12).

## ÉLEVÉ
3. Micro-pronostics (`api.micro-predictions.ts`) : pas de contrôle de délai / validité / unicité.

## MOYEN
4. Mots de passe `changeme` par défaut dans `docker-compose.prod.yml` (Postgres, Redis).
5. Pas de timeout sur les appels API Football ; pas de `nosniff` sur les uploads.

## Conforme
- Aucun `.env` suivi par git (hors `.env.example`).

## Action recommandée
Fusionner `d4c82ae` dans `main`, puis `npm audit fix`. Les vulnérabilités critiques restent ouvertes depuis plus de 8 mois.
