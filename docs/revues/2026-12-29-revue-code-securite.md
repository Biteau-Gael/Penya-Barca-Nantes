# Revue de code & sécurité — 2026-12-29

Périmètre : `main` (HEAD `003faca`, 2026-04-13). **Aucun nouveau commit** depuis la revue du 2026-12-27 (détail des commits et remarques dans `2026-12-27-revue-code-securite.md`).

## Points toujours ouverts (revérifiés)

### CRITIQUE
1. Correctifs `d4c82ae` (branche `claude/security-review-rYo86`) non fusionnés dans `main` :
   - `auth.server.ts` : champ `role` sans `input: false` → auto-attribution du rôle admin à l'inscription.
   - `uploads-files.ts` : `path.join` sans garde de chemin → path traversal.
2. Dépendances vulnérables (`npm audit`, cf. 27/12).

### ÉLEVÉ
3. Micro-pronostics (`api.micro-predictions.ts`) : pas de contrôle de délai / validité / unicité ; clôture rejouable.

### MOYEN
4. Mots de passe `changeme` par défaut dans `docker-compose.prod.yml`.
5. Pas de timeout sur les appels API Football ; pas de `nosniff` sur les uploads.

### Conforme
- Aucun `.env` suivi par git (hors `.env.example`).

## Action recommandée
Fusionner `d4c82ae` dans `main` en priorité, puis `npm audit fix`.
