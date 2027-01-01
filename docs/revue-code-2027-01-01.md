# Revue de code quotidienne — 2027-01-01

## 1. Résumé des commits récents
Aucun nouveau commit depuis le 2026-04-13. Derniers travaux analysés :

| Commit | Date | Contenu |
|---|---|---|
| 003faca | 2026-04-13 | Évaluation immédiate des badges après chaque action (feed, match-detail) |
| b1c88f6 | 2026-04-13 | Phase 2 : soirée match live, micro-pronos, badges, séries, saisons (26 fichiers, +2965 lignes, migration 0007) |
| 68e22d2 | 2026-04-13 | Menu burger mobile |
| 6aebaf7 / 9823bc5 / 8d6e5e9 | 2026-04-12 | Déploiement NAS Synology (compose prod, migrate, backup, trusted origins) |
| aed5841 | 2026-04-12 | Sécurité : retrait des credentials du repo, .gitignore renforcé |

## 2. Remarques de sécurité (par criticité)

### 🔴 Élevée
1. **Path traversal potentiel — `app/routes/uploads-files.ts`** : `path.join(cwd, "uploads", params["*"])` sans normalisation ni vérification que le chemin reste dans `uploads/`. Risque de lecture de fichiers arbitraires (`.env`, etc.) via `..` encodé. *Correctif* : `path.resolve` puis vérifier le préfixe `uploads/`, whitelist d'extensions avant lecture, rejet des `..`.

### 🟠 Moyenne
2. **Micro-pronos (`api.micro-predictions.ts`) — règles métier non imposées côté serveur** :
   - `answer` : la deadline (`deadlineSeconds`) n'est jamais vérifiée → réponses tardives acceptées (triche en soirée live) ;
   - la réponse n'est pas validée contre `options` (QCM) ;
   - `close` peut être rejoué (re-calcul des points) sans contrôle `closedAt` ;
   - aucune limite de longueur sur `question`/`answer`, ni validation Zod (alors que `app/lib/validation` existe), `type` et `pointsValue` (négatifs possibles) non bornés ;
   - vérif « déjà répondu » non atomique (race) → ajouter une contrainte unique (microPredictionId, userId).
3. **`requireAuth` jette une `Response`** non interceptée dans `api.micro-predictions.ts` : le `if (!session?.user)` est du code mort (comportement correct via l'exception, mais incohérent avec les autres routes).
4. **Secrets par défaut en prod** : `docker-compose.prod.yml` utilise `changeme` si `POSTGRES_PASSWORD`/`REDIS_PASSWORD` sont absents. *Correctif* : `${VAR:?requis}`.

### 🟡 Faible
5. Uploads servis sans authentification, `Cache-Control: public immutable` 1 an (acceptable pour avatars, à confirmer).
6. `trustedOrigins` vide si `APP_URL` absent : vérifier que la variable est obligatoire en prod.
7. Pas de rate limiting visible sur `/api/auth` et les endpoints d'action.
8. Pas d'audit des dépendances (`npm audit`) ni d'utilisateur non-root dans le `Dockerfile` (à vérifier).
9. Un caractère corrompu dans un message d'erreur (« ferm�� ») dans `api.micro-predictions.ts`.

### ✅ Conforme
- Aucun secret versionné (`.env` ignoré, `.env.example` avec placeholders).
- Requêtes SQL via Drizzle paramétré (les `sql\`\`` relevés interpolent des valeurs paramétrées).
- Contrôle de rôle admin sur sync-matches et actions admin des micro-pronos ; clé API-Football lue via `getEnv()` côté serveur uniquement.
