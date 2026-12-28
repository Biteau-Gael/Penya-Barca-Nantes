# Revue de code & sécurité — 2026-12-28

Périmètre : `main` (HEAD `003faca`, 2026-04-13). **Aucun nouveau commit** depuis la revue du 2026-12-27 ; le détail des commits et des remarques est dans `2026-12-27-revue-code-securite.md` (non répété ici).

## Points revérifiés aujourd'hui (toujours ouverts)

### CRITIQUE
1. `d4c82ae` (correctifs de sécurité, branche `claude/security-review-rYo86`) **toujours non fusionné** dans `main`.
   - `auth.server.ts:25` : champ `role` sans `input: false` → auto-attribution du rôle admin à l'inscription.
   - `uploads-files.ts:5` : `path.join` sans garde de chemin → path traversal.
2. Dépendances vulnérables (cf. revue du 27/12 : `npm audit`).

### ÉLEVÉ
3. Micro-pronostics (`api.micro-predictions.ts`) : pas de contrôle de délai, de validité des réponses ni d'unicité ; clôture rejouable.

### MOYEN
4. Mots de passe par défaut `changeme` dans `docker-compose.prod.yml` (Postgres, Redis).
5. Timeouts manquants sur les appels API Football ; en-tête `nosniff` absent sur les uploads.

### Conforme
- Aucun `.env` suivi par git (seul `.env.example`).

## Action recommandée
Relire et fusionner `d4c82ae` dans `main` en priorité, puis `npm audit fix`.
