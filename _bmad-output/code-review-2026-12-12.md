# Code Review — Penya Barca Nantes
**Date :** 2026-12-12  
**Analysé par :** Revue quotidienne automatisée  
**Commits couverts :** `68e22d2` → `003faca` (Phase 2 + fix badges)

---

## Résumé des derniers commits

| Hash | Date | Auteur | Message |
|------|------|--------|---------|
| `003faca` | 2026-04-13 | Biteau Gaël | fix: évaluer les badges immédiatement après chaque action |
| `b1c88f6` | 2026-04-13 | Biteau Gaël | feat: Phase 2 — soirée match live, micro-pronos, badges, séries, saisons |
| `d461ee5` | 2026-04-12 | Claude | Merge branch 'claude/deploy-synology-nas-cLkOL' |
| `554b873` | 2026-04-12 | Claude | Add deployment guide for Synology NAS updates |
| `68e22d2` | 2026-04-13 | Biteau Gaël | feat: menu burger mobile pour la navigation |

### Périmètre de la Phase 2 (b1c88f6 + 003faca)
29 fichiers modifiés — +3 056 lignes, −47 lignes.

**Nouveaux modules :**
- `app/routes/soiree.server.ts` / `soiree.tsx` — Page soirée match en direct avec score live (polling API 60 s), fil d'événements, pronos communauté révélés au coup d'envoi
- `app/routes/api.micro-predictions.ts` — API CRUD des micro-pronostics (admin + joueur)
- `app/lib/server/badges.server.ts` — Système de 10 badges avec évaluation automatique
- `app/lib/server/streaks.server.ts` — Séries de scores exacts, paliers 3/5/10, posts auto
- `app/lib/server/seasons.server.ts` — Gestion des saisons et backfill des matchs
- `app/db/schema/` — 5 nouveaux schémas (badges, userBadges, micro-predictions, rewards, seasons)
- Migration `0007_slimy_maria_hill.sql`

---

## Analyse de sécurité — Findings par ordre de criticité

---

### 🔴 CRITIQUE — Path Traversal (LFI) dans le serveur de fichiers

**Fichier :** `app/routes/uploads-files.ts:5`  
**Commit d'introduction :** Antérieur à la Phase 2 (hérité)

**Problème :**
```ts
const filePath = path.join(process.cwd(), "uploads", params["*"]);
```
`params["*"]` est contrôlé par l'utilisateur via l'URL (`/uploads/<anything>`). `path.join` résout les séquences `..` mais ne valide pas que le chemin final reste dans le répertoire `uploads/`. Une requête encodée comme `/uploads/%2e%2e%2f%2e%2e%2fapp%2fconfig%2fenv.server.ts` peut traverser l'arborescence et lire des fichiers arbitraires (code source, configuration, etc.).

**Validation du vecteur :**
```js
// Test réalisé :
path.join(base, '../etc/passwd')  // → escapes uploads/ ✓
```

**Impact :** Lecture de fichiers arbitraires sur le serveur — exposition possible de `DATABASE_URL`, `AUTH_SECRET`, `API_FOOTBALL_KEY`, du code source, et des migrations DB.

**Correction recommandée :**
```ts
import path from "node:path";
import { readFile } from "node:fs/promises";

export async function loader({ params }: { params: { "*": string } }) {
  const UPLOAD_DIR = path.resolve(process.cwd(), "uploads");
  const filePath = path.resolve(UPLOAD_DIR, params["*"]);

  // Vérification anti-traversal
  if (!filePath.startsWith(UPLOAD_DIR + path.sep)) {
    return new Response("Forbidden", { status: 403 });
  }
  // ... reste du code
}
```

---

### 🟠 HAUTE — Absence de validation des entrées dans l'API micro-pronos

**Fichier :** `app/routes/api.micro-predictions.ts:18–44`  
**Commit :** `b1c88f6`

**Problème :**
Les champs `question`, `answer`, `type`, `options` sont insérés en base **sans schéma de validation Zod** :
```ts
const question = formData.get("question") as string;
const type = (formData.get("type") as string) || "qcm";
// ... directement insérés dans db.insert(microPredictions)
```
De plus, `pointsValue` et `deadlineSeconds` sont lus via `parseInt` sans bornes :
```ts
const pointsValue = parseInt(formData.get("pointsValue") as string) || 1;
const deadlineSeconds = parseInt(formData.get("deadlineSeconds") as string) || 120;
```
Un admin malveillant ou une session compromise pourrait insérer `pointsValue: -1000` (rétrograde les points des joueurs lors de la clôture), `deadlineSeconds: 999999`, ou une `question` de taille arbitraire saturant la DB.

**Impact :** Données malformées en base, manipulation des points, déni de service partiel sur la DB.

**Correction recommandée :**
```ts
import { z } from "zod";

const createMicroSchema = z.object({
  matchId: z.string().cuid2(),
  question: z.string().min(1).max(200),
  type: z.enum(["qcm", "open"]),
  options: z.string().optional(),
  pointsValue: z.coerce.number().int().min(1).max(10),
  deadlineSeconds: z.coerce.number().int().min(30).max(600),
});
```

---

### 🟠 HAUTE — Contournement du rate-limiting par X-Forwarded-For forgé

**Fichier :** `app/routes/api.auth.$.ts:7`  
**Commit :** Antérieur à la Phase 2 (hérité)

**Problème :**
```ts
const ip = request.headers.get("x-forwarded-for")?.split(",")[0]?.trim()
  || request.headers.get("x-real-ip")
  || "unknown";
```
N'importe quel client peut envoyer `X-Forwarded-For: 1.2.3.4` et changer son IP à chaque requête, contournant le rate-limit sur `/sign-in` et `/sign-up`.

**Impact :** Attaque par force brute sur les mots de passe, création de comptes en masse. Rendu critique sur une application fermée à un club.

**Correction recommandée :** N'accepter `X-Forwarded-For` que si la requête provient d'un proxy de confiance connu (l'adresse IP du reverse proxy Synology NAS). Ou utiliser un header imposé par le reverse proxy (`CF-Connecting-IP` si Cloudflare, ou configurer Nginx pour écraser ce header).

---

### 🟡 MOYENNE — `trustedOrigins` vide si `APP_URL` non défini

**Fichier :** `app/lib/server/auth.server.ts:12`  
**Commit :** `6aebaf7`

**Problème :**
```ts
trustedOrigins: env.APP_URL ? [env.APP_URL] : [],
```
Si la variable `APP_URL` n'est pas définie (elle est `optional()` dans le schéma), Better Auth reçoit `trustedOrigins: []`. Selon la version de Better Auth, un tableau vide signifie "aucune origine de confiance" (ce qui peut bloquer les mutations) **ou** "toutes les origines acceptées" (risque CSRF). Ce comportement est ambigu et non documenté dans le code.

**Impact :** En développement sans `APP_URL`, ambiguïté sur la protection CSRF. En production si `APP_URL` est oublié, possible surface CSRF.

**Correction recommandée :** Rendre `APP_URL` **obligatoire** en production :
```ts
APP_URL: z.string().url().optional(), // avec un fallback explicite
trustedOrigins: [env.APP_URL ?? `http://localhost:${env.PORT}`],
```

---

### 🟡 MOYENNE — Raw SQL pour la requête `bestStreak` dans les badges

**Fichier :** `app/lib/server/badges.server.ts:140–143`  
**Commit :** `b1c88f6`

**Problème :**
```ts
const [userRow] = await db.select({ bestStreak: sql<number>`coalesce(best_streak, 0)::int` })
  .from(sql`"user"`)
  .where(sql`id = ${userId}`);
```
Mélange de SQL brut et d'ORM Drizzle alors que les colonnes sont définies dans le schéma (`app/db/schema/users.ts`). `userId` vient de la session (trusted), donc pas d'injection directe — mais le pattern `from(sql\`"user"\`)` bypasse la sécurité de typage de Drizzle et restera fragile lors d'éventuelles migrations de schéma.

**Correction recommandée :**
```ts
import { user } from "~/db/schema";
// ...
const [userRow] = await db
  .select({ bestStreak: user.bestStreak })
  .from(user)
  .where(eq(user.id, userId));
```

---

### 🟡 MOYENNE — Absence de headers de sécurité HTTP

**Fichier :** Aucun middleware global dans le projet  
**Commit :** Antérieur à la Phase 2 (hérité)

**Problème :**
L'application ne définit aucun des headers de sécurité standards :
- `Content-Security-Policy` (protection XSS)
- `X-Frame-Options: DENY` (clickjacking)
- `X-Content-Type-Options: nosniff` (MIME sniffing)
- `Referrer-Policy`
- `Permissions-Policy`

**Impact :** Surface d'attaque XSS et clickjacking non réduite. Exigence minimale OWASP A05.

**Correction recommandée :** Ajouter un middleware dans `app/entry.server.tsx` ou via un hook React Router pour injecter ces headers sur toutes les réponses, ou configurer le reverse proxy Nginx sur le NAS.

---

### 🔵 BASSE — Pas de rate-limiting sur l'API micro-pronostics

**Fichier :** `app/routes/api.micro-predictions.ts`  
**Commit :** `b1c88f6`

**Problème :**
L'endpoint `/api/micro-predictions` n'a pas de rate-limiting. Un utilisateur authentifié peut envoyer un flood de requêtes `answer` ou `close`. La protection "déjà répondu" bloque les doublons mais pas le flood vers d'autres micro-pronos.

**Impact :** Faible (application interne), mais pourrait générer de la charge inutile en soirée match.

**Correction recommandée :** Réutiliser `checkRateLimit` existant avec `key: \`micro:${session.user.id}\`` et fenêtre courte (ex. 10 req/60 s).

---

### 🔵 BASSE — `JSON.parse(badge.condition)` sans try/catch

**Fichier :** `app/lib/server/badges.server.ts:172`  
**Commit :** `b1c88f6`

**Problème :**
```ts
const condition = JSON.parse(badge.condition) as { type: string; threshold: number };
```
La condition est initialisée via `BASE_BADGES` (source fiable) donc le risque est quasi nul. Mais si la DB était corrompue ou un badge créé manuellement, ce `JSON.parse` sans try/catch ferait crasher `evaluateBadges` pour **tous** les badges de **tous** les utilisateurs.

**Correction recommandée :** Envelopper dans un try/catch ou valider avec Zod, et `continue` en cas d'erreur.

---

## Synthèse

| Criticité | Nb | Statut |
|-----------|-----|--------|
| 🔴 Critique | 1 | À corriger avant la prochaine mise en production |
| 🟠 Haute | 2 | À planifier en sprint immédiat |
| 🟡 Moyenne | 3 | À planifier dans le sprint courant |
| 🔵 Basse | 2 | Backlog technique |

**Points positifs notables :**
- Authentification correctement centralisée via `requireAuth` sur toutes les routes sensibles
- Vérification du rôle admin côté serveur sur toutes les mutations admin
- Rate-limiting sur login/register via Redis (architecture correcte)
- Validation Zod sur les routes existantes (login, register, admin matches, profil)
- Pas de secrets hardcodés dans le code source (commit `aed5841` a nettoyé le repo)
- Upload d'avatars avec vérification MIME type + recompression Sharp (sécurité fichiers correcte)
- Protection doublon sur les votes micro-pronos

**Action prioritaire :** corriger la vulnérabilité Path Traversal (`uploads-files.ts`) — c'est la seule faille exploitable sans authentification.
