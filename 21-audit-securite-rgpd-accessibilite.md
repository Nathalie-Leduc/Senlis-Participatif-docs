# Audit sécurité, RGPD et accessibilité — Senlis Participatif

> Audit du **23/09/2026**, réalisé sur la branche `dev` du dépôt de code (dernier commit du 23/09, 09h55), **avant la mise en ligne réelle** (Sprint 5ter).
> Référentiels : **OWASP Top 10 (2021)**, puis **OWASP Top 10:2025** (grille complète au document 31 § 5.2, 24/11/2026) et ASVS 4.0 · **ANSSI** (recommandations pour la sécurisation des sites web, guide d'hygiène) · **CNIL** (RGPD, délibération 2020-091 sur les traceurs, 2022-100 sur les mots de passe, recommandation du 14/04/2026 sur les pixels de suivi) · **RGAA 4.1** (WCAG 2.1 AA).
> Chaque constat renvoie à une issue du kanban (`16-kanban-issues-complet.md`, v1.10).
> **Complété le 21/10/2026 (S5R-13)** : section 8, référentiels du **NIST** — SP 800-63B-4 (authentification, version finale du 31/07/2025) et Cybersecurity Framework 2.0.

**Gravité** : 🔴 bloquant avant mise en ligne · 🟠 important · 🟡 amélioration · ✅ conforme

> 🎓 **Analogie de lecture** : un audit, c'est la visite du contrôleur technique. Il ne dit pas « la voiture est mauvaise » ; il liste ce qui empêche de passer (🔴), ce qu'il faudra réparer vite (🟠) et les conseils (🟡). Ici, la carrosserie et le moteur sont sains ; ce sont surtout des freins et des feux à régler.

---

## 1. Synthèse

| Domaine | Verdict | Points 🔴 | Issues |
|---|---|:--:|---|
| Sécurité applicative (OWASP / ANSSI) | Socle solide — faille de contrôle d'accès corrigée (S5A-01) | 0 | S5A-01, S5A-02, S5A-06, S5A-08 |
| Données personnelles (RGPD / CNIL) | Bonne conception (pseudonymisation), Google Fonts retiré, information des personnes exacte | 0 | S5A-03, S5A-04, S5A-05, S5-21 |
| Cookies et consentement | ✅ Aucun bandeau nécessaire (Google Fonts retiré par S5A-03) | 0 | S5A-03 ✅ |
| Accessibilité (RGAA) | Bonne base + critères de structure corrigés ; déclaration publiée (« non conforme » faute d'audit complet) | 0 | S5A-07 ✅ |
| Mise en production | Corrigé (S5A-08) ; CSP/HSTS du site statique en S5-24 | 0 | S5A-08 ✅, S5-22, S5-24 |
| Référentiels NIST (S5R-13, 21/10) | Stockage, sessions, saisie : conformes ; **4 écarts** sur les mots de passe des citoyens (longueur 15, règles de composition, liste de blocage, limite par compte) — **corrigés par S5R-13b le 05/11** (politique combinée CNIL + NIST) ; 2FA par email non reconnu par le NIST | 0 | S5R-13 ✅, S5R-13b ✅ (politique combinée CNIL + NIST, § 8.5) |

---

## 2. Ce qui est déjà conforme ✅

- **Mots de passe** : Argon2id (paramètres par défaut de `argon2` : 64 Mio, 3 itérations — au-dessus du minimum OWASP), 12 caractères et 4 familles (CNIL 2022-100), refus d'un nouveau mot de passe identique.
- **Jetons email** : 32 octets aléatoires, seule l'empreinte SHA-256 est stockée, usage unique, expiration 60 min ; code 2FA tiré par `crypto.randomInt`, 10 min.
- **Anti-énumération** au login et au « mot de passe oublié » (même réponse que le compte existe ou non).
- **Validation Zod** systématique, corps JSON limité à 10 ko, requêtes Prisma paramétrées (pas d'injection SQL).
- **Helmet, CORS restreint, rate limiting** global (100/min) et auth (10/15 min).
- **Erreurs** : pas de stack trace renvoyée en production.
- **2FA par email** pour les admins, appareil de confiance limité à 1 h.
- **RGPD by design** : pseudo public / email privé, votes supprimés et réponses anonymisées (`SET NULL`) à la suppression du compte, emails vérifiés, aucun pixel de suivi.
- **Images** : ré-encodage Sharp en WebP → les métadonnées EXIF (dont la position GPS de la photo) sont supprimées.
- **Configuration** : `validateEnv.js` refuse de démarrer en production avec un secret d'exemple ou Mailtrap.
- **Accessibilité** : `lang="fr"`, skip link, widget d'accessibilité, `prefers-reduced-motion` respecté, boutons de vote ≥ 48 px avec `aria-pressed`, `alt` sur les images, contrastes ≥ 4,5:1 pour les couples texte/fond de la palette relevés dans le code (vérification outillée page par page à refaire avec axe DevTools lors de S5A-07).

---

## 3. Sécurité applicative (OWASP / ANSSI)

### ✅ 3.1 Rôle administrateur lu dans le JWT — S5A-01 (OWASP A01 Contrôle d'accès) — *corrigé le 24/09/2026*

**Constat** : `middlewares/auth.js > isAdmin` vérifie `req.user.role`, qui vient du JWT signé à la connexion et valable **7 h**. Depuis S5-19 (rétrograder un admin), un admin rétrogradé garde tous ses droits jusqu'à l'expiration de son jeton. De même, un compte supprimé garde un jeton valide.

**Analogie** : retirer le badge de quelqu'un dans le registre sans désactiver la puce du badge — les portes s'ouvrent encore.

**Correctif appliqué** : `auth` et `optionalAuth` relisent le compte en base (une lecture par clé primaire, qui remplace celle que faisait déjà `requireVerifiedEmail` — même nombre de requêtes qu'avant sur les routes de participation) ; le rôle et `emailVerified` viennent de la base, jamais du jeton ; un compte supprimé → 401 (ou visiteur anonyme sur une route publique) ; signature et vérification épinglées en HS256. **Tests** (`api/tests/access-control.test.js`, 11 tests) : 7 d'entre eux échouent sur l'ancien code — la faille est démontrée, puis corrigée.

### ✅ 3.2 Erreurs de base de données renvoyées en 500 — S5A-02 — *corrigé le 25/09/2026*

- Pseudo déjà pris à l'inscription ou dans « Mon compte » → violation d'unicité Prisma `P2002` non traduite → **500** au lieu de 409.
- Image > 5 Mo ou mauvais format → erreur Multer sans `status` → **500** au lieu de 400/413.

**Correctif appliqué** : traduction centralisée dans `errorHandler.js` (`P2002` → 409 `EMAIL_TAKEN` / `PSEUDO_TAKEN` / `CONFLICT`, `P2025` → 404, `MulterError` → 400/413, JSON mal formé → 400, trop gros → 413) ; une 500 ne renvoie plus de code interne Prisma. Même issue : le profil travail est désormais enregistré à l'inscription, et `users.tests.js` (jamais exécuté) est renommé, avec un test garde-fou sur le nommage.

### ✅ 3.3 Durcissement de l'authentification — S5A-06 (OWASP A07, ASVS V2/V3, ANSSI) — *corrigé le 27/09/2026*

> **Correctif appliqué** : toutes les lignes du tableau ci-dessous sont traitées, y compris le hash factice au login (temps de réponse égalisé). En plus : empreinte du code 2FA liée au compte (évite une collision sur la colonne UNIQUE), consommation conditionnelle du code (une rafale simultanée ne contourne pas la limite), adresses email masquées dans les logs, rate limit sur `verify-email` et `reset-password`. Seule l'énumération à l'**inscription** (409 `EMAIL_TAKEN`) reste assumée pour l'ergonomie. Tests : `auth-hardening.test.js` (13), `audit-log.test.js` (7).

| Constat | Risque | Correctif proposé |
|---|---|---|
| Code 2FA sans compteur d'essais par code (seul le rate limit IP protège) | Force brute distribuée sur 10⁶ codes | Invalider le code après 5 essais ratés |
| Changement d'email sans ressaisie du mot de passe | Session volée → prise de contrôle du compte (le lien de reset part à la nouvelle adresse) | `currentPassword` exigé |
| Suppression de compte sans ressaisie du mot de passe | Session volée → effacement | `currentPassword` exigé |
| Aucune révocation des sessions après reset/changement de mot de passe | Un JWT volé reste valide 7 h | Champ `tokenVersion` sur `User`, inclus dans le JWT et comparé par `auth` (migration Prisma) |
| Aucune trace des actions admin (changement de rôle, suppression, publication) | Pas d'imputabilité (ANSSI, CNIL 2021-122 sur la journalisation) | Journal applicatif structuré, sans donnée superflue, conservé 6 mois |
| Inscription : « email déjà utilisé » (409) et login plus rapide pour un email inconnu | Énumération des comptes | Accepté pour l'UX à l'inscription (documenté) ; hash factice au login pour égaliser les temps |

### 🟡 3.4 Divers *(rate limit et logs masqués : faits en S5A-06)*

- `verify-email` et `reset-password` sans rate limit dédié (jetons de 256 bits : risque faible) → ajouter `authLimiter` (S5A-06).
- ~~`nodemailer` présent dans les dépendances **du client**~~ → retiré en S5A-03.
- ~~Pas d'`npm audit` ni de Dependabot en CI (OWASP A06 Composants vulnérables)~~ → fait en S5A-08.
- JWT en `localStorage` : exposé en cas de XSS. Compromis acceptable pour une API consommable par mobile, **à condition** d'avoir une CSP stricte sur le site statique (S5-24).
- Logs `📧 Email envoyé à <adresse>` : donnée personnelle dans les journaux → masquer (`n***@domaine.fr`) (S5A-06).

---

## 4. Données personnelles (RGPD / CNIL)

### ✅ 4.1 Google Fonts chargé depuis les serveurs de Google — S5A-03 — *corrigé le 25/09/2026*

**Constat** : `client/index.html` charge Fraunces et Public Sans depuis `fonts.googleapis.com`. Chaque visiteur transmet son **adresse IP à Google (États-Unis)** sans base légale ni information — pratique sanctionnée en Europe (tribunal de Munich, 2022) et régulièrement épinglée par les autorités de protection des données.

**Correctif appliqué** : polices auto-hébergées via `@fontsource-variable/fraunces` et `@fontsource-variable/public-sans` (licence OFL), déclarées dans `client/src/styles/_fonts.scss` sous leurs noms historiques (aucune des 64 références existantes à modifier). Polices variables (un fichier pour toutes les graisses), sous-ensembles latin + latin-ext. Un test (`src/styles/fonts.test.js`) échoue si un serveur de polices tiers réapparaît dans `index.html` ou `src/`. Pour S5-24 : la future CSP pourra se limiter à `font-src 'self'`.

### ✅ 4.2 Politique de confidentialité inexacte et incomplète — S5A-04 (RGPD art. 12-14) — *corrigé le 25/09/2026*

> **Correctif appliqué** : toutes les informations légales sont centralisées dans `client/src/constants/legal.js` et lues par les deux pages. Chacune des lignes du tableau ci-dessous est corrigée ; un test (`LegalPages.test.jsx`) vérifie l'absence de placeholder, la présence des mentions obligatoires, et surtout la **concordance avec le code** (toute clé `localStorage`/`sessionStorage` écrite par l'application doit être déclarée, et aucun cookie posé). Registre des traitements : document `22-registre-des-traitements.md`. Mentions légales : mode « éditeur non professionnel » de la LCEN par défaut (identité communiquée à l'hébergeur).

| Constat | Correction |
|---|---|
| « Intérêt légitime de la collectivité (art. 6.1.e) » : 6.1.e = **mission d'intérêt public**, réservé à une autorité publique ; l'intérêt légitime est le 6.1.f | Base : exécution du service demandé (6.1.b) pour le compte et la participation ; 6.1.e seulement si la mairie devient responsable de traitement (Lot 3) |
| Profil déclaré (résidence, quartier, lieu et type de travail) **non mentionné** | L'ajouter, avec sa finalité (segmenter les résultats) |
| « Horodatage de votre dernière connexion » : **n'existe pas** dans le schéma | Retirer (on ne décrit que ce qu'on fait) |
| Parle de « cookies » : l'application n'en pose aucun, elle utilise `localStorage` | Décrire les 3 clés (`token`, `trustedDeviceToken`, préférences d'accessibilité) et `sessionStorage` (vote en attente) |
| Destinataires absents | Hébergeur (Clever Cloud, France), Brevo (emails, France), OpenStreetMap (tuiles, IP transmise — Royaume-Uni, décision d'adéquation), `geo.api.gouv.fr` (DINUM) |
| Droits incomplets | Ajouter opposition, limitation, portabilité, **réclamation auprès de la CNIL** (mention obligatoire art. 13.2.d) |
| Durées en placeholder | Compte : jusqu'à suppression ou 3 ans d'inactivité ; jetons : purgés à expiration ; journaux : 6 mois |
| Mentions légales en placeholders (LCEN art. 6-III) | Éditeur, directrice de publication, hébergeur. Un éditeur **non professionnel** peut ne publier que les coordonnées de l'hébergeur, à condition d'avoir communiqué son identité à celui-ci |
| Pas de registre des traitements (art. 30) | Un registre simple (1 fiche : « participation citoyenne ») — document à ajouter au dépôt docs |
| Case « consentement » à l'inscription | La reformuler en « J'ai lu la politique de confidentialité » : la base légale est le contrat, pas le consentement (sinon le retrait du consentement devrait supprimer le compte) |

### ✅ 4.3 Droits d'accès, de portabilité, et durées de conservation — S5A-05 — *corrigé le 26/09/2026*

> **Correctif appliqué** : bouton « Télécharger mes données » dans Mon compte (`GET /auth/me/export`, JSON complet avec libellés lisibles, sans secret) ; `npm run purge` (service `retention.js`) — jetons effacés 24 h après expiration, comptes citoyens inactifs 3 ans supprimés 30 jours après un avertissement effectivement envoyé, jamais un admin ; migration `add_inactivity_tracking`. Tâche planifiée quotidienne à brancher en S5-22 (Clever Cloud).

- Aucun export des données (art. 15 et 20) → `GET /auth/me/export` (JSON : profil, votes, réponses) + bouton dans « Mon compte ».
- Durée de conservation annoncée mais **aucune purge** → script `npm run purge` (comptes inactifs depuis 3 ans après un email d'avertissement, `AuthToken` expirés depuis > 24 h), lancé par un cron Clever Cloud.

### 🟠 4.4 Ré-identification par les résultats segmentés — S5-21 (volet restant)

Segmenter par profil (ex. « salarié·e·s de la Zone industrielle ») peut produire un segment d'**une seule personne** : ses réponses deviennent nominatives de fait. **Correctif** : masquer tout segment de moins de 5 répondants à l'écran et dans l'export (principe du secret statistique de l'INSEE). Les réponses `TEXTE_LIBRE` ne doivent pas figurer telles quelles dans un document remis à la mairie.

### 🟡 4.5 Points à trancher avant le Lot 3

- Votes et arguments sur des projets municipaux : opinions sur la vie locale, pas nécessairement des « opinions politiques » au sens de l'art. 9 — à faire valider par le DPO de la mairie si elle devient responsable de traitement (une AIPD pourra être demandée).
- Préférences de notification à `true` par défaut → passer à `false` (art. 25, protection des données par défaut) : noté dans S7-04.

---

## 5. Cookies et consentement ✅

| Stockage | Contenu | Exempté de consentement ? |
|---|---|---|
| `localStorage.token` | Session (JWT) | ✅ Authentification (CNIL 2020-091, art. 82 LIL) |
| `localStorage.trustedDeviceToken` | Appareil de confiance 2FA (1 h) | ✅ Sécurité de l'authentification |
| `localStorage` préférences d'accessibilité | Réglages choisis par l'utilisateur | ✅ Personnalisation de l'interface demandée par l'utilisateur |
| `sessionStorage` vote en attente | Vote rejoué après connexion | ✅ Service expressément demandé |
| ~~Google Fonts~~ | ~~IP transmise à un tiers~~ | ✅ supprimé (S5A-03) |
| Tuiles OSM | IP transmise, pas de cookie | Pas un traceur ; à mentionner dans la politique |

**Conclusion** : aucun bandeau de consentement n'est nécessaire. Ne **pas** en ajouter un « par précaution » : un bandeau inutile habitue les gens à cliquer sans lire.

---

## 6. Accessibilité (RGAA 4.1) — S5A-07 ✅ *corrigé le 28/09/2026*

> **Correctif appliqué** : toutes les lignes ci-dessous sont traitées. Titres via `usePageTitle` (un test échoue si une page l'oublie) ; annonce + focus au changement de page (`utils/routeAnnouncer.js`, zone `aria-live`) ; `FormError` + `errorProps` pour relier chaque erreur à son champ, focus sur le champ fautif ; champs d'enquête étiquetés ; pages `/accessibilite` et `/plan-du-site`, liens en pied de page. **État déclaré : « non conforme »** — c'est la mention que le RGAA impose tant qu'aucun audit complet (106 critères sur un échantillon) n'a été mené, même si l'essentiel est respecté ; passer à « partiellement » ou « totalement conforme » après un audit (constante `ACCESSIBILITY` dans `constants/legal.js`). Reste signalé dans la déclaration : carte Leaflet (alternative textuelle existante) et formulaires d'administration (erreur globale non reliée au champ).

| Critère | Constat | Correctif |
|---|---|---|
| 8.6 Titre de page pertinent | Toutes les pages s'appellent « Senlis Participatif » | `<title>` par page (React 19 le gère nativement dans les composants) : « Propositions — Senlis Participatif » |
| 11.10 / 11.11 Contrôle de saisie | Aucun `aria-invalid` ni `aria-describedby` : les erreurs ne sont pas reliées aux champs | Lier chaque message d'erreur à son champ, focus sur le premier champ en erreur |
| 7.5 / 12.x Messages de statut, navigation SPA | Changer de page n'est pas annoncé aux lecteurs d'écran | Déplacer le focus sur le `<h1>` (ou une région `aria-live`) à chaque changement de route |
| 12.1 Deux systèmes de navigation | Menu seul | Page « Plan du site » liée en pied de page |
| Obligation de déclaration (loi 2005-102, art. 47) | Aucune déclaration ni mention en pied de page | Page « Accessibilité : partiellement conforme » + lien en pied de page — obligatoire dès que la mairie devient éditrice |
| 3.2 Contrastes | Code conforme ; **la charte** annonçait Doré + texte blanc à 3,1:1 (réel : 2,2:1) | Charte corrigée (document 09) |
| 1.x Carte Leaflet | Alternative textuelle existante (liste des propositions) | ✅ |

---

## 7. Mise en production — S5A-08 ✅ *corrigé le 28/09/2026* (restent S5-22, S5-24)

> **Correctif appliqué** : les six premières lignes du tableau sont traitées (`trust proxy` configurable par `TRUST_PROXY`, `assetUrl` côté client, CORP `same-site`, tuiles `tile.openstreetmap.org`, docker-compose sur `127.0.0.1` avec le `.env` de l'API, Dockerfile réparé et non-root avec healthcheck). En plus : `prisma` et `dotenv` passés en dépendances de production (sinon `postinstall` et `migrate deploy` échouent chez l'hébergeur), `npm audit` en CI (bloquant sur « critique ») et Dependabot, ESLint client étendu aux `.jsx`, redirection après connexion blindée contre `//autre-site`. **Reste en S5-24** : en-têtes de sécurité (CSP, HSTS) du site statique, à régler avec l'hébergeur — la CSP pourra se limiter à `font-src 'self'` grâce à S5A-03.
>
> ⚠️ **Dépendances vulnérables connues au 28/09/2026** : 4 failles « élevées » et 3 « modérées », toutes dans l'outillage de la CLI Prisma 7.8 (`@prisma/dev`, `mysql2`, `deepmerge-ts`, `valibot`, `@hono/node-server`), jamais exécuté par l'API en fonctionnement. Seule correction proposée par npm : redescendre en Prisma 6 (rupture). Suivi : Dependabot + audit informatif en CI.
>
> ✅ **Mise à jour du 28/10/2026** : Prisma **7.10.1** corrige toute la chaîne de l'outillage ci-dessus sans changement de version majeure ; corrigés aussi `body-parser` 2.4.0, `multer` 2.5.0, `nodemailer` 10.2.1, `qs`, `fast-uri` (branche `chore/deps-security`). ~~**Reste** : `zod` 3 (consommation mémoire sur des listes géantes, GHSA-mrhx-c7xc-m3w5), corrigé seulement en Zod 4 — risque contenu par les limites de taille des requêtes (10 ko, 100 ko pour les enquêtes) ; migration avec S5R2-08.~~
>
> ✅ **Mise à jour du 23/11/2026 (S5R2-08 partie 2)** : **`npm audit` à 0.** Zod **4.6.7** (messages de validation gardés en français, voir document 31 § 3) ; `effect` 3.22.5 (ReDoS GHSA-7589-6fvf-x4pw dans la CLI Prisma, corrigé par `overrides` en attendant que Prisma suive) ; express-rate-limit 8 (IPv6 regroupées par sous-réseau).
>
> ℹ️ **PHP2Shell** (CVE-2026-109618 et CVE-2026-109619, failles critiques du cœur de PHP corrigées le 21/10/2026) : **projet non concerné** — aucune ligne de PHP, images Docker `node:22-alpine` et `postgres:16-alpine` sans PHP, hébergement Node.js. À vérifier en revanche sur tout autre site en PHP (WordPress, etc.) : PHP 8.2.35, 8.3.36, 8.4.27 ou 8.5.12 au minimum.

| Constat | Effet en ligne | Correctif |
|---|---|---|
| Pas de `app.set('trust proxy', 1)` | Derrière le proxy Clever Cloud, **tous les visiteurs partagent la même IP** : 100 requêtes/min pour tout le site, puis 429 général | `trust proxy` en production |
| Images en `src="/uploads/…"` relatif | Sur `senlis-participatif.fr` (site statique), l'image est cherchée au mauvais endroit → 404 (ça ne marche en dev que grâce au proxy Vite) | Préfixer par l'origine de l'API (variable `VITE_API_ORIGIN`) |
| Helmet : `Cross-Origin-Resource-Policy: same-origin` | Même avec la bonne URL, le navigateur bloque une image venant de `api.senlis-participatif.fr` | `crossOriginResourcePolicy: { policy: 'same-site' }` |
| Tuiles `{s}.tile.openstreetmap.org` | Sous-domaines dépréciés par OSM | `https://tile.openstreetmap.org/{z}/{x}/{y}.png` |
| `docker-compose.yml` : API sans `JWT_SECRET` ; PostgreSQL exposé sur toutes les interfaces | L'API plante au démarrage (`validateEnv`) ; base joignable depuis le réseau local | Ajouter les variables ; `127.0.0.1:5432:5432` |
| `Dockerfile` : `npm ci --omit=dev` alors que `postinstall` appelle `prisma` (devDependency) ; conteneur en root | Build cassé ; principe du moindre privilège non respecté (ANSSI) | Build multi-étapes + `USER node` (Docker = dev uniquement, Clever Cloud déploie sans Docker) |
| Pas d'en-têtes de sécurité sur le site statique (CSP, HSTS…) | Helmet ne protège que l'API | ✅ **S5-24** : `client/Caddyfile` (HSTS, CSP, `nosniff`, `Referrer-Policy`, `Permissions-Policy`, `X-Frame-Options`, COOP), § 7 ter |

---

## 7 bis. OWASP Top 10:2025 — revue du 24/11/2026 (S5R2-08 partie 3) ✅

> L'édition 2025 remplace celle de 2021 (nouveautés : **A03** chaîne d'approvisionnement logicielle, **A10** conditions exceptionnelles ; SSRF fusionnée dans A01). Les dix risques ont été revus un par un dans le code : grille détaillée au **document 31, § 5.2**.

Corrigé lors de cette revue : fiche du compte envoyée au navigateur par **liste blanche** unique (A01) ; **404 en JSON** pour une adresse d'API inconnue (A02) ; audit de la CI **bloquant dès « élevé »** (A03) ; **`JWT_SECRET` d'au moins 32 caractères** exigé en production (A04) ; CI en **moindre privilège** (A08) ; perte de connexion à la base **journalisée** (A09) ; faux fichier image → **400** au lieu de 500, et **arrêt propre** du serveur (A10).

~~Restent : CSP, HSTS (S5-24) ; secrets provisoires (S5-22)~~ → faits (S5-22 le 30/11, S5-24 le 02/12 : § 7 ter). Risque accepté inchangé : énumération des comptes à l'inscription (§ 3.3).

---

## 7 ter. Chiffrement des flux et des données au repos — S5-24 *(02/12/2026)*

### Les flux

| Liaison | Protection | État |
|---|---|---|
| Navigateur → site | HTTPS (Let's Encrypt), **HSTS** un an + sous-domaines, redirection HTTP → HTTPS (Caddy + « Force HTTPS ») | ✅ |
| Navigateur → API | HTTPS, HSTS (Helmet), « Force HTTPS » | ✅ |
| Contenu de la page | **CSP** : scripts et styles du site seulement, appels vers l'API et `geo.api.gouv.fr`, images de l'API et d'OpenStreetMap, aucun cadre ni objet ; vérifiée sur 25 pages avec Chrome (0 violation) et par `client/src/csp.test.js` | ✅ |
| API → Brevo (emails) | STARTTLS **obligatoire** en production (`requireTLS`) : sans chiffrement, rien ne part | ✅ |
| API → Azure (voix), API → Cellar (sauvegardes), sauvegarde → `pg_dump` | HTTPS / TLS | ✅ |
| API → PostgreSQL (et sauvegarde → PostgreSQL) | **TLS 1.3** imposé (`DATABASE_SSL=require`). Certificat non vérifié : celui de Clever Cloud n'est pas public — protège contre l'écoute, pas contre un faux serveur. Mode `verify` prêt (`DATABASE_SSL_CA`) | ✅ S5-24 partie 2 (02/12) |

### Les données au repos

Le site applique d'abord la **minimisation** : ni nom, ni adresse, ni téléphone ne sont demandés.

| Donnée | Protection | Commentaire |
|---|---|---|
| Mots de passe | Haché **Argon2id** (64 Mio, 3 passes) | Irréversible : même la base volée ne les révèle pas |
| Jetons (vérification d'email, mot de passe oublié…) | Seule leur empreinte **SHA-256** est stockée | Un jeton lu dans la base ne sert à rien |
| Compteurs anti-force brute | Clé = **HMAC** de l'email | L'email n'y apparaît pas |
| Sauvegardes | **AES-256-GCM** avant de quitter la base (S5-23) | La phrase secrète n'est jamais dans le stockage |
| Email, pseudo, situation, réponses aux enquêtes | En clair dans la base | Nécessaires au service (envoi d'emails, unicité, statistiques). Chiffrer l'email champ par champ imposerait une empreinte supplémentaire pour la recherche et une gestion de clé, pour un gain faible tant que l'accès à la base est réservé à l'API |
| Disque de la base | **Non chiffré sur le plan DEV** | Le chiffrement du disque (LUKS, AES-XTS) n'existe que sur les plans **dédiés** de Clever Cloud : à demander avec le passage au plan dédié, avant S5-25 |
| Images des propositions (FS Bucket) | Non chiffrées | Publiques par nature |

---

## 8. Référentiels NIST — S5R-13 *(ajouté le 21/10/2026)*

> **Pourquoi le NIST, en plus de la CNIL ?** Le NIST est l'organisme de normalisation américain. Ses guides ne s'imposent pas à une commune française — c'est la **CNIL** qui contrôlerait la mairie, et le projet suit sa délibération 2022-100. Mais ils font référence dans le monde entier, et une mairie, son prestataire ou un auditeur peuvent les citer. Les deux convergent sur l'essentiel (mots de passe longs, stockage robuste, limitation des essais) et divergent sur un point : **les règles de composition** (« une majuscule, un chiffre… »), que le NIST interdit désormais.
>
> 🎓 **Analogie** : deux codes de la route, français et américain. On roule en France, donc on suit le code français ; mais quand le code américain est plus exigeant sur un point utile (les ceintures à l'arrière, par exemple), rien n'empêche de s'y aligner.

### 8.1 SP 800-63B-4 — mots de passe et authentification

Source : *Digital Identity Guidelines: Authentication and Authenticator Management*, NIST SP 800-63B-4, **version finale du 31 juillet 2025**, § 3.1.1.2 (vérification des mots de passe) et § 3.2.2 (limitation des essais). Les comptes citoyens n'ont **que** le mot de passe (un seul facteur) ; les comptes de l'équipe ont en plus un code par email (§ 8.2).

| Exigence NIST (force) | Senlis Participatif | Verdict |
|---|---|:--:|
| 15 caractères minimum pour un mot de passe seul (**SHALL**) ; 8 s'il fait partie d'une double authentification | 12 caractères (CNIL 2022-100) → **15 caractères** (S5R-13b) | ✅ corrigé |
| Aucune règle de composition (**SHALL NOT**) | 4 familles imposées (majuscule, minuscule, chiffre, caractère spécial) → **aucune règle** (S5R-13b) | ✅ corrigé |
| Comparaison à une **liste de blocage** (mots de passe courants, attendus ou déjà divulgués), refus motivé (**SHALL**) | Absente → **liste locale** de 5 521 mots de passe, mots prévisibles et personnels, refus motivé (S5R-13b) | ✅ corrigé |
| Limiter les échecs consécutifs **par compte** à 100 au plus (**SHALL**) | Limite **par adresse IP** (10 échecs / 15 min en production) ; aucune limite par compte : un attaquant qui change d'adresse n'est pas freiné → **10 échecs par heure et par compte** en plus (S5R-13b) | ✅ corrigé |
| Longueur maximale d'au moins 64 caractères (SHOULD) | 128 | ✅ |
| Tous les caractères imprimables, l'espace et l'Unicode acceptés (SHOULD) | Oui (aucun caractère refusé) | ✅ |
| Longueur comptée en caractères Unicode, normalisation NFC avant hachage (SHALL / SHOULD) | Longueur comptée en unités UTF-16 (un émoji compte 2) ; pas de normalisation NFC | 🟡 |
| Mot de passe vérifié en entier, sans troncature (**SHALL**) | Oui (Argon2 hache le mot de passe complet) | ✅ |
| Aucun indice, aucune question secrète (**SHALL NOT**) | Aucun | ✅ |
| Aucun changement périodique imposé (**SHALL NOT**) ; changement forcé si compromission (**SHALL**) | Aucun changement périodique ; pas d'outil pour forcer un changement (faisable à la main : `tokenVersion` + lien de réinitialisation) | ✅ / 🟡 |
| Gestionnaires de mots de passe et remplissage automatique permis (**SHALL**) ; coller permis, affichage possible (SHOULD) | `autocomplete="new-password"` / `current-password`, coller non bloqué, bouton « afficher » (`PasswordInput`) | ✅ |
| Aide au choix d'un mot de passe solide (**SHALL**) | Jauge `PasswordStrengthMeter` — mais elle pousse vers les règles de composition | ✅ / 🟡 |
| Canal chiffré et authentifié (**SHALL**) | HTTPS en production (HSTS du site statique : S5-24) | ✅ |
| Stockage résistant aux attaques hors ligne, sel ≥ 32 bits, coût élevé (**SHALL** / SHOULD) | Argon2id, 64 Mio, 3 itérations, sel de 128 bits | ✅ |
| Hachage supplémentaire avec une clé secrète stockée à part, le « poivre » (SHOULD) | Absent | 🟡 |
| Jetons envoyés par email (lien de vérification, réinitialisation) | 256 bits aléatoires, empreinte SHA-256 seule en base, usage unique, 60 min | ✅ |

### 8.2 Double authentification de l'équipe

Le code à 6 chiffres envoyé **par email** aux comptes admin et Admin-test est une vraie barrière en plus du mot de passe. Mais pour le NIST, un email ne prouve pas la possession d'un appareil précis : il **exclut l'email** des canaux de double authentification (« *methods that do not prove possession of a specific device, such as VoIP or email, SHALL NOT be used for out-of-band authentication* »). 🟡

- **Ce qui est déjà bien** : code tiré par `crypto.randomInt`, empreinte seule en base, 10 min, 5 essais, appareil de confiance limité à 1 h.
- **Alignement possible (offre à la mairie, document 30)** : une application d'authentification (codes TOTP, type « Google Authenticator ») ou, mieux, les **clés d'accès** (passkeys, WebAuthn), résistantes à l'hameçonnage — recommandées pour les comptes d'administration.

### 8.3 Cybersecurity Framework 2.0 — vue d'ensemble

Le CSF 2.0 (février 2024) range la sécurité en six fonctions. Il ne fixe pas de règle chiffrée : il sert à vérifier qu'aucune famille de mesures n'est oubliée.

| Fonction | En place | À prévoir |
|---|---|---|
| **Gouverner** | Registre des traitements (doc 22), cet audit, rôles et droits (ADMIN, Admin-test), conventions de travail | Désigner, avec la mairie, qui décide en cas d'incident |
| **Identifier** | Inventaire des données personnelles, dépendances suivies (`npm audit` en CI, Dependabot) | Revue annuelle des dépendances et des accès |
| **Protéger** | Authentification (§ 8.1), 2FA de l'équipe, Helmet, CORS, limitation des requêtes, validation Zod, moindre privilège | Écarts du § 8.1 ; CSP / HSTS du site (S5-24) |
| **Détecter** | Journal d'administration (6 mois), journaux serveur sans donnée sensible | Alerte sur des échecs de connexion en série (avec la limite par compte) |
| **Répondre** | — | **Procédure de violation de données** : qui prévient, notification CNIL sous 72 h (RGPD art. 33), information des personnes |
| **Récupérer** | Migrations versionnées, seed de production ; **sauvegardes chiffrées quotidiennes** hors de la base, 30 jours (S5-23, document 34 § 6 bis) | **Essai de restauration** tous les 3 mois (document 34 § 6 bis.4) |

### 8.4 Mots de passe divulgués — évaluation

Le NIST demande de refuser les mots de passe « courants, attendus ou déjà divulgués ». Deux façons de faire :

| | Liste locale (recommandée) | Service *Pwned Passwords* (Have I Been Pwned) |
|---|---|---|
| Principe | Un fichier des ~100 000 mots de passe les plus courants (listes publiques sous licence libre), plus quelques mots attendus ici (`senlis`, `participatif`, `cathedrale`…), embarqué dans l'API | L'API envoie les 5 premiers caractères de l'empreinte SHA-1 du mot de passe ; le service renvoie les empreintes qui commencent pareil (« k-anonymat ») |
| Couverture | Les mots de passe les plus probables | Des centaines de millions de mots de passe réellement divulgués |
| Dépendance | Aucune : rien ne sort du serveur | Service tiers aux États-Unis (Cloudflare) ; s'il ne répond pas, il faut laisser passer le mot de passe |
| Cohérence avec le projet | Même logique que les polices auto-hébergées (S5A-03) et les données figées de la carte | Un transfert hors UE à mentionner dans la politique de confidentialité, même si 5 caractères d'empreinte ne sont pas une donnée personnelle |
| Effort | ~0,5 j | ~0,5 j |

**Recommandation** : la liste locale, testée sur le mot de passe **en entier** (pas des morceaux), à l'inscription, à la réinitialisation et au changement de mot de passe, avec un refus motivé (« ce mot de passe fait partie des plus utilisés, choisissez-en un autre »).

### 8.5 Politique combinée CNIL + NIST — S5R-13b *(mise à jour le 28/10/2026 — ✅ livrée le 05/11/2026)*

**Qui fait foi ?** Pour un site destiné à une mairie française, la **CNIL** : c'est elle qui contrôle (avec l'ANSSI pour les bonnes pratiques). Le NIST sert de référence de qualité. Bonne nouvelle : relue de près, la recommandation CNIL 2022-100 permet de satisfaire **les deux à la fois**.

La CNIL fixe un niveau de solidité selon le cas :

| Cas CNIL | Solidité exigée | Exemples donnés par la CNIL |
|---|---|---|
| n° 1 — mot de passe **seul** (§ 41) | 80 bits | 12 caractères avec les 4 familles ; 14 caractères (majuscules, minuscules, chiffres) ; phrase de passe d'au moins 7 mots |
| n° 2 — mot de passe **+ restriction d'accès au compte** (§ 42-43) | 50 bits | 8 caractères et 3 familles sur 4 ; phrase de passe d'au moins 5 mots ; 16 chiffres |

La restriction d'accès du cas n° 2 doit compter au moins un de ces mécanismes (§ 43) : délai croissant après les échecs, **nombre maximal d'essais dans un délai donné** (exemple CNIL : 10 essais par heure), captcha, ou blocage après 10 échecs au plus avec un moyen de déblocage. La CNIL demande aussi de **privilégier la longueur plutôt que la complexité** (§ 21), de **refuser les mots de passe couramment utilisés** en le disant à l'utilisateur (§ 37), et de ne plus imposer de changement périodique à tous les utilisateurs (§ 54).

**Politique retenue pour les comptes citoyens** :

| Mesure | CNIL | NIST | Effort |
|---|---|---|---|
| **15 caractères minimum, aucune règle de composition** ; aide « une phrase de passe, par exemple 4 ou 5 mots au hasard » ; jauge fondée sur la longueur | ✅ cas n° 2 : même en minuscules seules, 15 caractères ≈ 70 bits (≥ 50) ; longueur privilégiée (§ 21) | ✅ | 0,25 j |
| **Liste de blocage locale** (§ 8.4), refus motivé | ✅ § 37 | ✅ | 0,5 j |
| **Limite par compte** : 10 essais par heure et par compte, puis attente ; email d'alerte au titulaire ; la limite par adresse IP actuelle est conservée | ✅ § 43 (c'est elle qui fait passer en cas n° 2) | ✅ (≤ 100 échecs) | 0,25 j |
| Longueur maximale 128 | ✅ (≥ 50, § 31) | ✅ (≥ 64) | — |
| Pas de changement périodique | ✅ § 54 | ✅ | — |
| Longueur comptée en caractères Unicode, normalisation NFC | — | ✅ | inclus |

**Comptes de l'équipe** (admin, Admin-test) : les mêmes règles, plus la double authentification déjà en place. Seul point où les deux référentiels divergent vraiment : la recommandation de la CNIL maintient un **renouvellement périodique pour les comptes d'administration**, que le NIST déconseille. Pour deux ou trois comptes, on suit la CNIL (rappel annuel de changer le mot de passe) — le régulateur français prime.

Les comptes existants **ne sont pas touchés** : les nouvelles règles s'appliquent au prochain choix de mot de passe. Le poivre et la 2FA par application ou clé d'accès vont dans l'offre à la mairie (document 30).

**Mise en œuvre (05/11/2026)** — ce qui a été livré, et les choix faits en route :

| Mesure | Où | Précisions |
|---|---|---|
| Longueur 15 à 128, sans composition | `api/src/lib/passwordPolicy.js`, `client/src/utils/formValidation.js` | Comptée en caractères Unicode (un emoji = 1) après normalisation **NFC** ; c'est la forme normalisée qui est hachée ; à la connexion, la forme brute est aussi essayée, pour les comptes créés avant |
| Liste de blocage | `api/src/lib/data/mots-de-passe-courants.txt` | **5 521 mots de passe** : ceux de 15 caractères et plus des listes publiques *100k-most-used-passwords-NCSC* et *Pwdb top 1 000 000* (projet SecLists, licence MIT). Inutile d'embarquer les plus courts, déjà refusés par la longueur. À régénérer **une fois par an** : `cd api && node scripts/build-password-blocklist.mjs`, puis commit |
| Mots prévisibles | même fichier | Suites de touches (azerty, qwerty, alphabet, chiffres), répétitions (« abcabcabc… »), mots du site (« Senlis2026!!!!!! »), phrase d'exemple affichée sous le champ, et l'**adresse email ou le pseudo** de la personne (« Prenom-Nom-2026 ») ; une vraie phrase qui contient son prénom reste permise |
| Refus motivé | inscription, changement, réinitialisation | Message sous le champ (« fait partie des plus utilisés », « trop prévisible », « reprend votre adresse… ») ; une réinitialisation refusée **ne consomme pas** le lien reçu par email |
| 10 essais / heure / compte | `api/src/services/loginThrottle.js`, table `LoginThrottle` | Au 10e mot de passe faux : connexion suspendue jusqu'à la fin de l'heure, **même avec le bon mot de passe** (429 `ACCOUNT_THROTTLED`) ; email d'alerte au titulaire, **sans lien** (anti-hameçonnage) ; déblocage par « Mot de passe oublié » (CNIL § 43 : moyen de déblocage) ; adresses inconnues comptées pareil (sinon le blocage révélerait les comptes) ; la table ne contient que l'empreinte HMAC de l'adresse ; compteurs effacés par la purge de nuit |
| Rappel annuel (équipe) | `User.passwordChangedAt`, bandeau `PasswordRenewalBanner` | Comptes ADMIN et EDITOR dont le mot de passe a plus d'un an : bandeau dans les pages de gestion, lien vers « Mon compte » ; un rappel, jamais un blocage ; jamais pour les citoyens |
| Mot de passe de l'admin de production | `api/prisma/seed-prod.js` | `ADMIN_PASSWORD` soumis à la même règle |

Bilan des 4 écarts NIST du § 8.1 : **tous corrigés**. Restent hors périmètre, comme prévu : le poivre et la 2FA par application ou clé d'accès (offre à la mairie, document 30).

---

## 9. Documentation

- ✅ Swagger annoncé mais non implémenté : cahier des charges v1.4 et READMEs corrigés (« prévu »).
- ✅ README racine : `dev`, Clever Cloud, démarrage rapide réaligné sur les npm workspaces (S5A-08).
