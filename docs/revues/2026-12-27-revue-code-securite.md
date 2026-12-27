# Revue de code & sécurité — 2026-12-27

Périmètre : branche `main` (HEAD `003faca`, 2026-04-13). Aucun nouveau commit depuis le 13/04/2026 ; état inchangé depuis la revue du 25/12 (points 1 à 10 revérifiés : `uploads-files.ts` sans garde de chemin, mots de passe `changeme` par défaut dans les compose, `d4c82ae` toujours non fusionné).

## 1. Résumé des derniers commits

| Commit | Date | Contenu |
|---|---|---|
| `003faca` | 04-13 | Évalue les badges immédiatement après chaque action (feed, match-detail) |
| `b1c88f6` | 04-13 | Phase 2 : soirée match live, micro-pronostics, badges, séries, saisons (+ migration 0007) |
| `d461ee5` / `554b873` | 04-12 | Merge + guide de déploiement Synology NAS |
| `68e22d2` | 04-13 | Menu burger mobile |
| `6aebaf7`, `9823bc5`, `8d6e5e9` | 04-12 | Docker Compose prod, service migrate, backup, trusted origins Better Auth |
| `aed5841` | 04-12 | Sécurité : retrait des credentials du dépôt, `.gitignore` renforcé |

## 2. Remarques, par ordre de criticité

### CRITIQUE
1. **Correctifs de sécurité non fusionnés dans `main`.** Le commit `d4c82ae` (branche `claude/security-review-rYo86`, 04-16) n'est pas dans `main`. Il corrige notamment :
   - élévation de privilèges : le champ `role` de Better Auth n'a pas `input: false` (`app/lib/server/auth.server.ts:25`). **Un utilisateur peut s'inscrire en `admin`.**
   - path traversal sur `/uploads/*` (`app/routes/uploads-files.ts:5`, `path.join` sans garde `startsWith`) : lecture de fichiers arbitraires.
   - conteneur exécuté en root, `trustedOrigins` vide si `APP_URL` absent, ports PostgreSQL/Redis exposés, mots de passe par défaut `changeme`, rate limiter non atomique, headers Nginx manquants.
   → Action : relire et fusionner `d4c82ae` en priorité.
2. **Dépendances vulnérables** (`npm audit --omit=dev` : 4 critiques, 20 hautes), dont `better-auth` (auth), `vite`, `react-router`, `@react-router/node`/`serve`, `sharp`, `zod`. → `npm audit fix`, puis mises à jour majeures testées.

### ÉLEVÉ
3. **Micro-pronostics (`app/routes/api.micro-predictions.ts`)**, nouveau code de la Phase 2 :
   - `answer` ne contrôle ni le délai (`deadlineSeconds` jamais appliqué côté serveur) ni la validité de la réponse par rapport aux `options` : on peut répondre après coup, ou avec une valeur arbitraire.
   - Le « déjà répondu » est un SELECT puis INSERT, sans contrainte d'unicité confirmée (microPredictionId, userId) : course possible.
   - Aucun contrôle de longueur/format sur `question`, `options`, `answer`.
   - `pointsValue`/`deadlineSeconds` non bornés (valeurs négatives possibles).
   - La clôture peut être rejouée (écrase `correctAnswer`/points sans vérifier `closedAt`).
   - Les gardes admin reposent sur `session.user.role`, d'où le point 1.

### MOYEN
4. `api.micro-predictions.ts` : `requireAuth` lève une `Response` ; le test `!session?.user` est du code mort. Pas de protection CSRF explicite au-delà de `trustedOrigins`.
5. `uploads-files.ts` : `Content-Type` `application/octet-stream` par défaut et cache `immutable` d'un an ; ajouter `X-Content-Type-Options: nosniff`.
6. Appels API Football (`soiree.server.ts`) sans timeout (`fetch` sans `AbortSignal`) : risque de blocage des loaders.
7. Corruption d'encodage dans un message d'erreur (`"ferm��"`, `api.micro-predictions.ts`) : corriger en « fermé ».

### FAIBLE / BONNES PRATIQUES
8. `.gitignore` ignore `.claude/` alors que `.claude/skills` est suivi dans git : incohérent.
9. Aucun fichier `.env` ni secret suivi (vérifié via `git ls-files`) : conforme.
10. Le log applicatif (`logger`) n'inclut pas de secrets dans les nouveaux commits : conforme.

## 3. Conventions de sécurité — état

| Convention | État |
|---|---|
| Pas de secrets dans le dépôt | OK |
| Contrôle d'accès par rôle | Insuffisant (point 1) |
| Validation des entrées serveur | Partielle (point 3) |
| Durcissement conteneur / Nginx | En attente de fusion (point 1) |
| Dépendances à jour | Non conforme (point 2) |
