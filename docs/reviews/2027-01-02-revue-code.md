# Revue de code quotidienne — 2027-01-02

## 1. Résumé des commits
Aucun nouveau commit depuis le 2026-04-13 (HEAD `003faca`). Derniers changements :
- `003faca` fix : évaluation immédiate des badges après chaque action
- `b1c88f6` feat Phase 2 : soirée match live, micro-pronostics, badges, séries, saisons (28 fichiers, +2971 lignes)
- `68e22d2` menu burger mobile ; `554b873`/`8d6e5e9`/`9823bc5` déploiement NAS Synology (compose prod, migrate, backup) ; `6aebaf7` trusted origins Better Auth
- `aed5841` security : suppression des credentials du repo, .gitignore renforcé

## 2. Analyse sécurité (par criticité)

### 🔴 Élevée
1. **Autorisation manquante sur `api.micro-predictions.ts`** — `requireAuth` lève une `Response` 401 non interceptée (pas de try/catch, contrairement à `api.sync-matches.ts`). Surtout, les intents admin (`create`, `close`, `delete`) sont bien filtrés par rôle, mais `close`/`delete` n'ont aucune vérification que le micro-pronostic appartient à un match existant ; acceptable. **Point majeur : l'échéance (`deadlineSeconds`) n'est jamais contrôlée à la réponse (`answer`)** — un membre peut répondre après le délai, voire connaître le résultat (triche sur les points).
2. **Secrets par défaut en prod** : `docker-compose.prod.yml` utilise `${POSTGRES_PASSWORD:-changeme}` et `${REDIS_PASSWORD:-changeme}`. Un oubli de variable démarre la prod avec un mot de passe trivial. Utiliser `${VAR:?}` pour forcer l'échec.

### 🟠 Moyenne
3. **Aucune validation de type/longueur sur les entrées** de `api.micro-predictions.ts` (pas de Zod, alors que le projet en utilise dans `lib/validation`) : `type`, `question`, `answer`, `pointsValue` (négatif/énorme possible), `matchId` inexistant.
4. **Pas de rate limiting** détecté (login, inscription, réponses) ; Better Auth propose un rate limiter à activer.
5. **`uploads-files.ts`** : `path.join(cwd,"uploads",params["*"])` sans normalisation/contrôle du préfixe → risque de path traversal (mitigé par `readFile` + type MIME, mais à verrouiller : vérifier que le chemin résolu commence par le dossier uploads). Cache `immutable` 1 an sur `{userId}.webp` : un avatar mis à jour reste en cache (fonctionnel, pas sécurité).
6. **Port 3000 publié directement** dans le compose prod : s'assurer qu'un reverse proxy TLS (Synology) est seul exposé ; vérifier cookies `Secure` en prod.

### 🟡 Faible
7. **Caractères corrompus** dans `api.micro-predictions.ts` (« ferm�� ») : message d'erreur illisible.
8. **Suppression en cascade manuelle** sans transaction (`delete`, `close` : boucle d'UPDATE N+1 non transactionnelle) → état incohérent possible en cas d'échec.
9. **`api.health.ts`** journalise à chaque appel (bruit de logs) et expose l'état des services publiquement (faible).
10. `.gitignore` ignore `*.png` globalement (peut masquer des assets légitimes dans `public/`).

### ✅ Conforme
- Aucun secret en clair versionné ; `.env` ignoré, `.env.example` avec placeholders.
- Routes admin (`admin.*`, `api.sync-matches`) protégées par `requireAuth(["admin"])`.
- Upload avatar : type MIME et taille (2 Mo) contrôlés, ré-encodage sharp en WebP, nom de fichier basé sur l'id utilisateur.
- Requêtes via Drizzle (paramétrées), pas de `dangerouslySetInnerHTML`.
- Redis protégé par mot de passe ; `trustedOrigins` restreint à `APP_URL`.

## 3. Actions recommandées (ordre)
1. Contrôler l'échéance + la clôture côté serveur pour `answer` ; valider avec Zod.
2. Rendre `POSTGRES_PASSWORD`/`REDIS_PASSWORD` obligatoires.
3. Sécuriser le chemin dans `uploads-files.ts`.
4. Activer le rate limiting Better Auth.
5. Envelopper close/delete dans des transactions.
