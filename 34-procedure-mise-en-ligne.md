# 34 — Procédure de mise en ligne (S5-22)

> **But** : passer du téléporteur à **https://senlis-participatif.fr**, chez un hébergeur français (Clever Cloud), avec des secrets neufs et une branche `main` protégée.
>
> **Durée** : une demi-journée de manipulations, plus jusqu'à 24 h d'attente pour la propagation des DNS.
>
> **Ce document remplace** `guide-clever-cloud.docx` (août 2026). Les écrans de Clever Cloud, d'OVH et de GitHub évoluent : si un libellé diffère un peu, cherchez le mot-clé indiqué en **gras**.

---

## 0. Vue d'ensemble

```mermaid
flowchart LR
    V["Visiteur"] -->|https| DNS["OVH — zone DNS<br/>senlis-participatif.fr"]
    DNS --> S["Clever Cloud — application Static (Caddy)<br/>senlis-participatif.fr<br/>client/dist + client/Caddyfile"]
    DNS --> A["Clever Cloud — application Node.js<br/>api.senlis-participatif.fr<br/>npm run start --workspace api"]
    A --> PG[("PostgreSQL managé<br/>plan DEV : aucune copie Clever Cloud")]
    A --> FS[("FS Bucket<br/>api/uploads (images)")]
    A -. "2 h 47 UTC" .-> K["cron : sauvegarde chiffrée"]
    K --> CE[("Cellar (S3)<br/>senlis-sauvegardes<br/>30 jours")]
    A -. "3 h 17 UTC" .-> C["cron : purge RGPD"]
    A --> B["Brevo (emails)"]
    A --> Z["Azure Speech (voix)"]
    G["GitHub — branche main"] -->|push = déploiement| S & A
```

| Élément | Où | Rôle |
|---|---|---|
| Nom de domaine | OVH (déjà acheté) | `senlis-participatif.fr` ; la zone DNS pointe vers Clever Cloud |
| Site | Clever Cloud, application **Static** | Construit `client/` avec Vite, le sert avec **Caddy** (`client/Caddyfile` : retour vers `index.html`, cache, `www` → sans `www`) |
| API | Clever Cloud, application **Node.js** | Express + Prisma, depuis la **racine** du dépôt (fichier verrou unique) |
| Base de données | Clever Cloud, extension **PostgreSQL** | Données. Plan **DEV** (gratuit) : **aucune** copie de Clever Cloud (sur un plan dédié : une par jour, 7 jours) |
| Sauvegardes | Clever Cloud, extension **Cellar** (stockage S3) | Chaque nuit, base + images **chiffrées**, gardées **30 jours** (S5-23, § 6 bis) |
| Images | Clever Cloud, extension **FS Bucket** | Le disque d'une application est **effacé à chaque déploiement** : les images des propositions doivent vivre ailleurs |
| Purge RGPD | `clevercloud/cron.json` | Chaque nuit, sur l'API seulement, 30 minutes **après** la sauvegarde |

**Le circuit des modifications** : on travaille sur `dev` (branche par défaut) → Pull Request `dev` → `main` → CI verte → fusion → **Clever Cloud déploie `main` tout seul**.

🎓 **Analogie** : `dev`, c'est l'atelier ; `main`, la vitrine. On ne pose rien en vitrine sans être passé par le contrôle qualité (la CI), et la vitrine se met à jour toute seule dès qu'on y pose quelque chose.

---

## 1. GitHub — branche par défaut et protection de `main`

### 1.1 `dev` comme branche par défaut

**Settings** → **General** → **Default branch** → icône ⇄ → choisir `dev` → **Update**.

*Effet* : les nouvelles Pull Requests visent `dev` par défaut ; plus de PR envoyée sur `main` par erreur.

### 1.2 Règles de protection de `main`

**Settings** → **Rules** → **Rulesets** → **New ruleset** → **New branch ruleset** :

| Réglage | Valeur |
|---|---|
| Ruleset name | `Protection de main` |
| Enforcement status | **Active** |
| Target branches | **Add target** → **Include by pattern** → `main` |
| Restrict deletions | ✅ |
| Block force pushes | ✅ |
| Require a pull request before merging | ✅ (Required approvals : **0** — vous travaillez seule ; GitHub interdit d'approuver sa propre PR) |
| Require status checks to pass | ✅ → **Add checks** → `api`, `client`, `audit` (les trois tâches de la CI) |

**Create**.

*Effet* : plus aucun `git push` direct sur `main` ; une PR ne peut être fusionnée que si les trois contrôles de la CI sont verts.

> 💡 Les contrôles n'apparaissent dans la liste qu'après avoir tourné au moins une fois : si `api`, `client` ou `audit` manquent, ouvrez d'abord une PR vers `dev`, puis revenez.

---

## 2. Secrets neufs

Les secrets de développement ont circulé (fichiers `.env`, captures, conversations) : on les considère comme **grillés**.

```bash
cd /var/www/html/Senlis-Participatif
npm run secrets --prefix api
```

Le script affiche un `JWT_SECRET` (64 caractères) et un `ADMIN_PASSWORD` (24 caractères, vérifié par la politique de mots de passe du site). **Rien n'est écrit sur le disque.** Recopiez-les dans un gestionnaire de mots de passe, puis fermez le terminal.

À régénérer **dans leur propre console** :

| Secret | Où | Comment |
|---|---|---|
| `SMTP_PASS` | Brevo → **SMTP & API** → **Clés SMTP** | **Générer une nouvelle clé**, puis supprimer l'ancienne |
| `AZURE_SPEECH_KEY` | Portail Azure → ressource Speech → **Clés et point de terminaison** | **Régénérer la clé 1** (document 33) |

---

## 2 bis. Brevo et adresse de contact

> Recette du 25/11 : la clé SMTP et le domaine avaient été créés dans un **autre compte Brevo** que celui consulté. Vérifiez d'abord que l'identifiant SMTP affiché par Brevo (**SMTP & API** → **SMTP**, ligne **Connexion**) est bien celui de votre `.env`.

### Domaine authentifié

Brevo → **Expéditeurs, domaine, IP** → **Domaines** → `senlis-participatif.fr` doit être **authentifié** (DKIM et DMARC en vert). Sinon : **Ajouter un domaine** → `senlis-participatif.fr`, **sans sous-domaine** (le site n'envoie que des emails de compte, il n'y a pas de réputation à isoler) → méthode **Automatique**. Brevo se connecte à OVH, qui affiche les entrées à ajouter : acceptez si ce ne sont que des **ajouts** (`brevo-code`, `_domainkey`, `_dmarc`).

- **Refusez l'offre « Réclamez votre domaine d'envoi gratuit »** (`senlis-participatif.com`, `.online`…) : une adresse d'envoi différente de celle du site ressemble à de l'hameçonnage.
- **Ne bloquez pas les clés SMTP par adresse IP** : l'API n'a pas d'adresse IP de sortie fixe chez Clever Cloud, et les emails cesseraient de partir.

### Expéditeur

**Expéditeurs** → **Ajouter un expéditeur** : **From Name** = `Senlis Participatif`, **From Email** = `no-reply@senlis-participatif.fr`. Supprimez les expéditeurs d'une autre adresse (`@free.fr`…) : Gmail, Yahoo et Microsoft exigent un expéditeur authentifié par son propre domaine (DKIM, DMARC).

### Deux clés SMTP, une par environnement

**SMTP & API** → **Clés SMTP** → générer `senlis-dev` (votre `api/.env`) et `senlis-prod-clever-cloud` (étape 3.3). Si une clé fuit, on la supprime sans couper l'autre environnement.

### `contact@senlis-participatif.fr` reçoit bien

Cette adresse est affichée sur les pages Mentions légales, Confidentialité (droits RGPD) et Accessibilité. Brevo ne fait qu'**envoyer** : la réception passe par OVH.

```bash
dig MX senlis-participatif.fr +short   # doit afficher les serveurs mx…mail.ovh.net
```

OVH → **Web Cloud** → **E-mails** → `senlis-participatif.fr` : une **redirection** `contact@` → votre adresse habituelle (ou une boîte). Testez en écrivant à `contact@` depuis une autre adresse.

---

## 3. Clever Cloud — créer les quatre briques

Console : https://console.clever-cloud.com. Région : **Paris (par)** partout.

### 3.1 Base PostgreSQL

**Create** → **an add-on** → **PostgreSQL** → plus petit plan (DEV, gratuit — voir l'encadré) → version **16** (celle du développement) → région **Paris** → nom `senlis-pg`.

> ⚠️ **Plan DEV** (celui de la production au 01/12/2026) : gratuit, mais « pour tester » selon Clever Cloud — **pas de sauvegarde de leur côté**, **5 connexions simultanées au plus** (d'où `DATABASE_POOL_MAX="2"`, § 3.3), pas d'engagement de service, et certaines tables système sont interdites (la sauvegarde S5-23 en tient compte). La sauvegarde du § 6 bis est donc la **seule** copie de la base. Avant d'annoncer le site au public (S5-25), passer à un **plan dédié** (le plus petit suffit) : extension `senlis-pg` → **Migration / Upgrade** → choisir le plan. C'est une décision de coût, à prendre avec la mairie.

### 3.2 FS Bucket (images)

**Create** → **an add-on** → **FS Bucket** → nom `senlis-images`. Dans son onglet **Information**, notez l'**hôte** : il commence par `bucket-` et finit par `fsbucket.services.clever-cloud.com`.

### 3.3 Application de l'API (Node.js)

**Create** → **an application** → **GitHub** → dépôt `Senlis-Participatif` → type **Node.js** → plus petite instance → nom `senlis-api`.

- **Information** → **Deployment branch** : `main`.
- **Service dependencies** (ou **Add-ons**) : relier `senlis-pg` **et** `senlis-images`.
- **Environment variables** → **Expert mode**, coller puis compléter :

```ini
NODE_ENV="production"
CC_NODE_BUILD_TOOL="npm-ci"
CC_RUN_COMMAND="npm run start --workspace api"
CC_PRE_RUN_HOOK="npm run migrate:deploy --workspace api"
CC_FS_BUCKET="/api/uploads:<hôte du FS Bucket noté en 3.2>"
SENLIS_PURGE_CRON="true"
DATABASE_POOL_MAX="2"
DATABASE_SSL="require"
PORT="8080"
TRUST_PROXY="1"
CLIENT_URL="https://senlis-participatif.fr"
JWT_SECRET="<généré à l'étape 2>"
JWT_EXPIRES_IN="7h"
SMTP_HOST="smtp-relay.brevo.com"
SMTP_PORT="587"
SMTP_USER="<identifiant SMTP Brevo>"
SMTP_PASS="<nouvelle clé SMTP Brevo>"
EMAIL_FROM="Senlis Participatif <no-reply@senlis-participatif.fr>"
TOKEN_TTL_MINUTES="60"
AZURE_SPEECH_KEY="<nouvelle clé 1>"
AZURE_SPEECH_REGION="francecentral"
ADMIN_EMAIL="<adresse du compte administrateur>"
ADMIN_PASSWORD="<généré à l'étape 2 — à SUPPRIMER après l'étape 5>"
```

| Variable | Pourquoi |
|---|---|
| `CC_NODE_BUILD_TOOL=npm-ci` | Installe **exactement** le `package-lock.json`, `overrides` compris (correctif de `effect`, document 31 § 3) |
| `CC_RUN_COMMAND` | Le dépôt est un monorepo : on démarre l'espace de travail `api` |
| `CC_PRE_RUN_HOOK` | Applique les migrations **avant** chaque démarrage. S'il échoue, le déploiement échoue et l'ancienne version reste en ligne |
| `CC_FS_BUCKET` | Monte le FS Bucket sur `api/uploads`, là où l'API range les images |
| `SENLIS_PURGE_CRON` | Seule l'API lance la purge nocturne (`clevercloud/purge.sh`) |
| `DATABASE_SSL` | Chiffre la liaison entre l'API et la base (TLS). `require` : chiffré, sans vérifier le certificat — celui de Clever Cloud n'est pas signé par une autorité publique (diagnostic du § 6 ter.3) |
| `DATABASE_POOL_MAX` | Connexions simultanées de l'API à la base. Le plan **DEV** n'en autorise que **5 au total** : 2 pour l'API laissent de la place à un déploiement (ancienne et nouvelle instance quelques secondes ensemble), à la sauvegarde et à `psql`. Les requêtes en trop attendent leur tour (quelques millisecondes). À retirer avec un plan dédié (75 connexions) |
| `DATABASE_URL` | **À ne pas saisir** : la base reliée fournit `POSTGRESQL_ADDON_URI`, lue à défaut (`api/src/lib/databaseUrl.js`) |

> ⚠️ Au démarrage, l'API **refuse de se lancer** si un réglage de production manque ou est dangereux (`JWT_SECRET` de moins de 32 caractères, SMTP de Mailtrap, `CLIENT_URL` en `localhost`…) : le message apparaît dans les **Logs**.

- **Domain names** → **Add a domain** : `api.senlis-participatif.fr`.

### 3.4 Application du site (Static)

**Create** → **an application** → **GitHub** → même dépôt → type **Static** → plus petite instance → nom `senlis-site`.

- **Information** → **Deployment branch** : `main`.
- Aucune extension à relier.
- **Environment variables** → **Expert mode** :

```ini
CC_BUILD_COMMAND="npm ci --workspace client --include-workspace-root=false && npm run build --workspace client"
CC_STATIC_CADDYFILE="./client/Caddyfile"
VITE_API_URL="https://api.senlis-participatif.fr/api/v1"
```

| Variable | Pourquoi |
|---|---|
| `CC_BUILD_COMMAND` | N'installe que les dépendances du client (ni Prisma, ni Argon2), puis construit avec Vite |
| `CC_STATIC_CADDYFILE` | Caddy sert `client/dist` : retour vers `index.html` pour React Router, `/assets/` gardés un an, `www` redirigé |
| `VITE_API_URL` | Inscrite **dans le code** au moment du build : le site sait où joindre l'API |

- **Domain names** : `senlis-participatif.fr` **et** `www.senlis-participatif.fr`.

---

## 4. OVH — zone DNS

> ⚠️ **Ordre important** (recette du 27/11) : modifiez la zone DNS chez OVH **avant** d'ajouter les domaines dans Clever Cloud (§ 3.3 et § 3.4), ou supprimez puis rajoutez les domaines **après** la propagation. Clever Cloud demande le certificat HTTPS au moment de l'ajout : si le domaine pointe encore vers OVH, la demande échoue et n'est pas relancée.

Dans Clever Cloud, chaque application affiche, dans **Noms de domaine** (tout en bas de la page, sous « Sécurisez votre application »), les enregistrements DNS à créer : une cible **CNAME** et une liste d'adresses **A**. Recopiez **exactement** ces valeurs.

OVH : **Web Cloud** → **Noms de domaine** → `senlis-participatif.fr` → **Zone DNS** → **Ajouter une entrée** :

| Sous-domaine | Type | Cible | Pour |
|---|---|---|---|
| `@` | **A** | **une entrée par adresse IP de la liste de la console**, ni plus ni moins | le site |
| `www` | **CNAME** | la cible indiquée par Clever Cloud (finit par `clever-cloud.com.`) | le site |
| `api` | **CNAME** | la même cible | l'API |

- **Ne complétez pas** la liste des adresses A : si la console affiche `.214` à `.218` puis `.220`, l'adresse `.219` **n'existe pas** chez Clever Cloud. Recette du 27/11 : une seule adresse en trop a bloqué le certificat du domaine nu pendant des heures, car Let's Encrypt tombait au hasard sur elle.
- `@` désigne la racine du domaine chez OVH. Le **point final** n'appartient qu'aux **cibles** de CNAME (`domain.par.clever-cloud.com.`), jamais aux noms saisis dans Clever Cloud ni aux sous-domaines.
- **Supprimez** les entrées laissées par OVH : `A 213.186.33.5` sur `@` et `www` (page « en construction »), les **TXT** `"3|welcome"` et `"1|www…"`, les **AAAA** éventuelles, le CNAME `ftp` ; et une éventuelle redirection dans l'onglet **Redirection**. Sans cela, OVH refuse le CNAME `www` (« CNAME and other data »).
- **Ne touchez pas** aux entrées de Brevo (`brevo-code`, `_domainkey`, `_dmarc`) ni aux entrées **MX** de la messagerie OVH : sans elles, les emails tombent en indésirables ou `contact@` ne reçoit plus rien. Brevo n'a pas besoin d'entrée SPF sur une IP mutualisée.

Propagation : de quelques minutes à 24 h. Clever Cloud crée ensuite seul les certificats HTTPS (Let's Encrypt).

---

## 5. Premier déploiement et compte administrateur

1. Fusionnez une PR `dev` → `main`, ou cliquez **Restart** sur chaque application. Suivez l'onglet **Logs** : installation, `prisma generate`, migrations (`CC_PRE_RUN_HOOK`), puis `🦌 Senlis Participatif API` et `Environnement : production`.
2. Créez le compte administrateur **une seule fois**. La console web n'a pas de terminal : on se connecte en **SSH depuis son ordinateur**.
   - Profil Clever Cloud → **Clés SSH** → **Add a new key** : collez la clé **publique** de la machine (`cat ~/.ssh/id_ed25519.pub`, toute la ligne). Les clés sont liées au **compte**, pas à une application. Vérification : `ssh-keygen -lf ~/.ssh/id_ed25519.pub` doit donner l'empreinte affichée par Clever Cloud.
   - Connexion (l'identifiant `app_…` est en haut de la console de `senlis-api`) :

     ```bash
     ssh -t ssh@sshgateway-clevercloud-customers.services.clever-cloud.com app_<identifiant de senlis-api>
     ```

     À la première connexion, SSH affiche l'empreinte de la passerelle : elle doit être `SHA256:lys1oC3plDGyAsWD7Yd5fJVKQUV/Pbn/M5KI5GyAj5s` (publiée par Clever Cloud) → `yes`. **Ne redirigez pas** la commande (`| tail`…) : le terminal distant deviendrait invisible.
   - Sur le serveur (l'invite devient `bas@…`) :

     ```bash
     echo $ADMIN_EMAIL        # l'adresse de l'administrateur
     cd $APP_HOME/api
     npm run seed:prod        # « .env not found » est normal en production
     exit
     ```

     Le script lit `ADMIN_EMAIL` et `ADMIN_PASSWORD` dans les variables de l'application. Il crée (ou met à jour) le compte administrateur, ainsi que les parkings, la proposition « piétonnisation » et l'enquête « stationnement » s'ils manquent. Il peut être relancé sans risque : ce qui existe déjà est ignoré.
   - **Sans SSH** (plan B) : `CC_PRE_RUN_HOOK` = `npm run migrate:deploy --workspace api && npm run seed:prod --workspace api` → **Restart** → lire les logs → **remettre aussitôt** `npm run migrate:deploy --workspace api`, **avant** l'étape 3 (sinon, sans `ADMIN_PASSWORD`, chaque démarrage échouerait).
3. **Supprimez `ADMIN_PASSWORD`** : le compte existe, le mot de passe n'est plus utile au serveur. Un secret inutile ne doit pas traîner (il reste dans votre gestionnaire de mots de passe).
   1. Console → colonne de gauche, **APPS & ADD-ONS** → **`senlis-api`** → onglet **Variables d'environnement**.
   2. Ligne **`ADMIN_PASSWORD`** : icône **corbeille** en mode simple, ou effacer **toute la ligne** `ADMIN_PASSWORD="…"` en mode expert, sans toucher aux autres.
   3. **Mettre à jour les modifications** (sans ce clic, rien n'est enregistré), puis accepter le **redémarrage** proposé. Dans **Bûches**, `🦌 Senlis Participatif API` doit réapparaître en une à deux minutes.
   4. **Gardez `ADMIN_EMAIL`** (ce n'est pas un secret). Vérifiez au passage que **`CC_PRE_RUN_HOOK`** vaut exactement `npm run migrate:deploy --workspace api`, sans `seed:prod`.

   L'ordre compte : on ne supprime `ADMIN_PASSWORD` **qu'après** la création du compte (étape 2). Avant, le script s'arrêterait sur « Configuration invalide ».
4. **Connectez-vous** sur https://senlis-participatif.fr avec `ADMIN_EMAIL` et le mot de passe de votre gestionnaire : le code de double authentification arrive par email, de la part de « Senlis Participatif » (Brevo). Vérifiez qu'il n'est pas dans les indésirables.

---

## 6. Vérifications

| # | Test | Résultat attendu |
|---|---|---|
| 1 | https://api.senlis-participatif.fr/api/v1/health | `{"status":"ok"}` |
| 2 | https://senlis-participatif.fr | L'accueil, cadenas HTTPS. Diagnostic : `echo \| openssl s_client -connect senlis-participatif.fr:443 -servername senlis-participatif.fr 2>/dev/null \| openssl x509 -noout -subject -issuer` doit afficher le nom du domaine et **Let's Encrypt** (même test pour `www.` et `api.`) |
| 3 | Ouvrir une proposition, puis **F5** | La page se recharge (pas de 404) |
| 4 | http://www.senlis-participatif.fr/carte | Redirigé vers https://senlis-participatif.fr/carte |
| 5 | Inscription d'un compte de test, avec une adresse **Gmail** | Email de vérification reçu de « Senlis Participatif », dans la **boîte de réception** (pas les indésirables) |
| 5 bis | Écrire à `contact@senlis-participatif.fr` | Message reçu sur votre adresse habituelle |
| 6 | Admin : image sur une proposition, puis **Restart** de l'API | L'image est toujours là (FS Bucket) |
| 7 | Lecture au survol, voix « Denise » | Voix naturelle (Azure) |
| 8 | Le lendemain : **Logs** de l'API vers 3 h 17 UTC | Le bilan de la purge (`Comptes inactifs supprimés : …`) |
| 9 | PR de test vers `main` avec la CI rouge | Bouton **Merge** bloqué |
| 10 | Lighthouse sur https://senlis-participatif.fr | Scores au moins égaux à ceux du document 31 § 5.3 |

---

## 6 bis. Sauvegardes (S5-23)

🎓 **Analogie** : sur un plan dédié, Clever Cloud photocopie la base chaque jour et range les copies **dans le même bâtiment** pendant 7 jours ; sur le plan **DEV**, il n'y a **aucune** photocopie. On fait donc nous-mêmes une copie **sous scellés dans un autre coffre**, gardée un mois : si le bâtiment brûle (base effacée par erreur et remarquée trop tard, compte supprimé, extension détruite), le coffre est toujours là. Les scellés, c'est le chiffrement : même si quelqu'un ouvrait le coffre, il ne lirait rien sans la phrase secrète.

| Ce qui est sauvegardé | Quand | Où | Combien de temps |
|---|---|---|---|
| La base (`pg_dump`, SQL compressé `.sql.gz`) et les images (`api/uploads`) | Chaque nuit à **2 h 47 UTC** (3 h 47 l'hiver à Senlis), **avant** la purge | Bucket **privé** d'un **Cellar** (stockage S3 de Clever Cloud, à part de la base) | **30 jours**, et jamais moins des **7 dernières** copies |

Les fichiers sont **chiffrés avant de partir** (AES-256-GCM) : le stockage ne voit jamais de données lisibles.

### 6 bis.1 Créer le Cellar et le bucket

1. **Create** → **an add-on** → **Cellar S3 storage** → région **Paris** → nom `senlis-sauvegardes-s3` → **relier à `senlis-api` seulement** (pas au site Static).
   *Effet de la liaison* : l'API reçoit `CELLAR_ADDON_HOST`, `CELLAR_ADDON_KEY_ID` et `CELLAR_ADDON_KEY_SECRET`. Rien à recopier.
2. Ouvrez l'extension → **Add-on dashboard** → nom du bucket `senlis-sauvegardes` → **Create bucket**.
   - Les noms de bucket sont **partagés entre tous les clients** de Cellar : s'il est pris, choisissez `senlis-participatif-sauvegardes` (et reportez-le en 6 bis.2).
   - Ne le rendez **jamais public**. Par défaut, il ne l'est pas.

### 6 bis.2 La phrase secrète et les variables

1. Dans votre terminal : `npm run secrets --prefix api`. Recopiez **`BACKUP_PASSPHRASE`** dans votre **gestionnaire de mots de passe**, **avant** toute autre chose.

   > ⚠️ **Sans cette phrase, aucune sauvegarde n'est lisible**, pas même par Clever Cloud ni par le support. Ne la changez pas à la légère : les copies déjà faites restent chiffrées avec l'ancienne.
   > Les autres valeurs affichées (`JWT_SECRET`, `ADMIN_PASSWORD`) sont **à ignorer** ici : ne les changez pas.

2. **`senlis-api`** → **Environment variables** → ajoutez :

```ini
SENLIS_BACKUP_CRON="true"
BACKUP_S3_BUCKET="senlis-sauvegardes"
BACKUP_PASSPHRASE="<la phrase secrète>"
```

3. **Update changes**, puis **Restart**. Au démarrage, l'API vérifie cette configuration : s'il manque quelque chose, elle **refuse de démarrer** et l'écrit dans les **Logs** (« Sauvegarde : … manquant »), au lieu d'échouer en silence à 2 h 47.

### 6 bis.3 Première sauvegarde, à la main

Connectez-vous en SSH comme au § 5 (`ssh -t ssh@sshgateway-clevercloud-customers.services.clever-cloud.com <app_id de senlis-api>`), puis :

```bash
pg_dump --version                # doit afficher 16 ou plus (la version de la base)
cd $APP_HOME/api
npm run backup
npm run backup -- --list
exit
```

Résultat attendu :

```
💾 Sauvegarde — 2026-12-02T10:15:03.000Z
   Base : postgres/senlis-2026-12-02T10-15-03Z.sql.gz.enc (85,3 ko)
   Images : uploads/senlis-2026-12-02T10-15-03Z.tar.gz.enc (1,2 Mo)
   Anciennes sauvegardes effacées : 0
✅ Terminée en 4,1 s (0 ancienne(s) effacée(s))
```

- `pg_dump --version` affiche **19.0** sur les machines de Clever Cloud (01/12/2026) : très bien, il doit seulement être **au moins aussi récent** que la base.
- Si « permission denied for table pg_database » : la version de l'API est antérieure au correctif du 01/12 (format SQL) — déployez `main` à jour.
- Si `pg_dump --version` affiche **moins de 16** : cherchez une version plus récente avec `ls /usr/lib/postgresql/*/bin/pg_dump`, puis ajoutez `BACKUP_PG_DUMP="/usr/lib/postgresql/<version>/bin/pg_dump"` aux variables de l'API.
- Les deux fichiers apparaissent aussi dans la console : extension Cellar → **Cellar Explorer**.

**Le lendemain** : **Logs** de `senlis-api` vers **2 h 47 UTC** → les mêmes lignes « 💾 Sauvegarde … ✅ Terminée ». Puis, 30 minutes plus tard, la purge.

### 6 bis.4 Essai de restauration (maintenant, puis tous les 3 mois)

Une sauvegarde qu'on n'a jamais relue n'est pas une sauvegarde. L'essai se fait **sur votre ordinateur**, dans une base **jetable**, jamais sur la production.

1. Ajoutez **temporairement** à `api/.env`. L'hôte et les clés se trouvent dans le tableau de bord de l'extension Cellar ; la phrase secrète, dans votre gestionnaire :

```ini
BACKUP_S3_ENDPOINT="https://cellar-c2.services.clever-cloud.com"
BACKUP_S3_ACCESS_KEY_ID="<Key ID du Cellar>"
BACKUP_S3_SECRET_ACCESS_KEY="<Key secret du Cellar>"
BACKUP_S3_BUCKET="senlis-sauvegardes"
BACKUP_PASSPHRASE="<la phrase secrète>"
```

2. Dans le terminal :

```bash
cd /var/www/html/Senlis-Participatif/api
npm run backup -- --list
npm run backup -- --download postgres/senlis-<date>.sql.gz.enc
npm run backup -- --download uploads/senlis-<date>.tar.gz.enc
```

   Les fichiers déchiffrés arrivent dans `api/` : `senlis-<date>.sql.gz` et `senlis-<date>.tar.gz`. Le `.gitignore` de l'API les écarte : ils ne peuvent pas être commités par erreur.

3. Restaurez dans une base jetable et comptez :

```bash
createdb -h localhost -U senlis senlis_restauration
gunzip -c senlis-<date>.sql.gz | psql -v ON_ERROR_STOP=1 -h localhost -U senlis -d senlis_restauration
psql -h localhost -U senlis -d senlis_restauration -c 'SELECT count(*) AS comptes FROM "User";' -c 'SELECT count(*) AS propositions FROM "Proposal";'
tar -tzf senlis-<date>.tar.gz | head
```

   Les nombres doivent correspondre à ceux de l'administration du site.

   > 💡 Une restauration interrompue par une erreur laisse la base **à moitié vidée**. Avant de recommencer : `dropdb -h localhost -U senlis senlis_restauration && createdb -h localhost -U senlis senlis_restauration`.
   > 💡 Le fichier est du SQL lisible : `gunzip -c senlis-<date>.sql.gz | less` montre son contenu. Il commence par **effacer** les tables avant de les recréer : ne le lancez jamais sur une base que vous voulez garder.
   > Si `psql` répond « invalid command \restrict » : votre `psql` est trop ancien pour ce fichier (produit par `pg_dump` 19). Mettez PostgreSQL à jour sur l'ordinateur (16.10 au moins), ou faites l'essai par SSH sur une base de test.

4. **Ménage (données personnelles !)** :

```bash
dropdb -h localhost -U senlis senlis_restauration
rm senlis-*.sql.gz senlis-*.tar.gz
```

   Retirez aussi les cinq lignes `BACKUP_*` de `api/.env`.

5. Notez la date de l'essai et son résultat dans le document 31 (§ points à surveiller).

### 6 bis.5 Restaurer la production (incident)

Sur un **plan dédié** seulement, et si l'incident a moins de 7 jours, la copie de **Clever Cloud** est plus simple : extension `senlis-pg` → **Backups** → choisir la date → **Restore**. Sur le plan **DEV**, ou au-delà de 7 jours :

1. **Arrêtez** `senlis-api` (**Stop**), pour que personne n'écrive pendant la restauration.
2. Sur votre ordinateur : étapes 1 et 2 du § 6 bis.4 (`--download` de la date voulue).
3. Adresse de la base : extension `senlis-pg` → **Information** → `POSTGRESQL_ADDON_URI`. Puis :

```bash
gunzip -c senlis-<date>.sql.gz | psql -v ON_ERROR_STOP=1 "<POSTGRESQL_ADDON_URI>"
```

4. Les images : SSH sur `senlis-api` (§ 5), puis `cd $APP_HOME/api && npm run backup -- --download uploads/senlis-<date>.tar.gz.enc && tar -xzf senlis-<date>.tar.gz && rm senlis-<date>.tar.gz`. Le dossier `uploads/` est celui du FS Bucket.
5. **Start** `senlis-api`, puis dans le même terminal SSH : `npm run purge` (les comptes devenus trop anciens depuis la copie sont traités).
6. **RGPD** : un compte supprimé **à la demande de son titulaire** entre la date de la copie et la restauration **réapparaît**, car l'API n'en garde volontairement aucune trace. Prévenez la personne si vous la reconnaissez, et notez l'incident (registre 22, et notification à la CNIL sous 72 h si des données ont été perdues ou exposées).
7. Ménage sur votre ordinateur comme au § 6 bis.4, étape 4.

---

## 6 ter. Sécurité des échanges (S5-24)

🎓 **Analogie** : le HTTPS est l'enveloppe fermée ; **HSTS** dit au navigateur « n'accepte plus jamais d'enveloppe ouverte de ma part » ; la **CSP** est la liste des seuls fournisseurs autorisés à livrer quelque chose dans la page.

Les en-têtes sont posés **par le code** : `client/Caddyfile` pour le site, Helmet pour l'API. Il reste une case à cocher par application.

### 6 ter.1 « Force HTTPS »

Pour **`senlis-site`** puis pour **`senlis-api`** : **Information** → cocher **Force HTTPS** → **Save**. Toute visite en `http://` est alors renvoyée vers `https://` (301). Le `Caddyfile` fait la même chose pour le site, en doublon volontaire.

### 6 ter.2 Vérifier

Après le déploiement de `main` (S5-24), dans le terminal :

```bash
curl -sI http://senlis-participatif.fr | grep -iE "^HTTP|^location"
curl -sI https://senlis-participatif.fr | grep -iE "strict-transport|content-security|x-frame|referrer"
curl -sI https://api.senlis-participatif.fr/api/v1/health | grep -iE "strict-transport|x-powered"
```

Attendu :
- la première commande : `301` puis `location: https://senlis-participatif.fr/` ;
- la deuxième : les quatre en-têtes ;
- la troisième : `strict-transport-security: max-age=31536000; includeSubDomains`, et **aucun** `x-powered-by`.

Puis, dans le navigateur : ouvrir le site, **F12** → onglet **Console**, et parcourir les pages (connectée en administratrice : propositions, enquêtes, statistiques, parkings, quartiers). **Aucune ligne rouge « Content Security Policy »** ne doit apparaître. Pour une note globale : [developer.mozilla.org/observatory](https://developer.mozilla.org/en-US/observatory) avec `senlis-participatif.fr`.

> ⚠️ **HSTS est une promesse d'un an** : un navigateur venu une fois refusera le site en HTTP pendant un an. Sans conséquence ici (tout est en HTTPS), mais à savoir : impossible de « revenir » au HTTP. Le préchargement HSTS dans les navigateurs (`preload`) n'est **pas** activé : c'est quasi irréversible, à décider plus tard.

### 6 ter.3 Diagnostic : la liaison API ↔ base est-elle chiffrée ?

Par défaut, la bibliothèque `pg` de l'API **ne chiffre pas** sa connexion à PostgreSQL si l'adresse ne le demande pas. Par SSH sur `senlis-api` (§ 5) :

```bash
psql "$POSTGRESQL_ADDON_URI" -c "SELECT a.pid, s.ssl, s.version FROM pg_stat_ssl s JOIN pg_stat_activity a USING (pid) WHERE a.usename = current_user;"
psql "$POSTGRESQL_ADDON_URI?sslmode=verify-full&sslrootcert=system" -c "SELECT 'certificat reconnu' AS verification;"
```

- La première liste les connexions ouvertes : celles de l'API **et** celle de `psql`. La colonne `ssl` dit si chacune est chiffrée (`t` = oui, `f` = non).
- La seconde vérifie que le certificat du serveur est reconnu (comme celui d'un site web). Une erreur `certificate verify failed` signifie qu'il ne l'est pas.

**Résultat du 02/12/2026** : la base accepte **TLS 1.3** ; le certificat n'est **pas reconnu** (`certificate verify failed`). D'où le réglage de la partie 2 :

1. `senlis-api` → **Variables d'environnement** → `DATABASE_SSL` = `require` → **Update changes** (avant la fusion dans `main` du code S5-24 partie 2).
2. Après le déploiement, par SSH, juste après avoir ouvert une page du site (les connexions de l'API restent ouvertes 10 s) :

```bash
psql "$POSTGRESQL_ADDON_URI" -c "SELECT a.pid, s.ssl, s.version, a.application_name FROM pg_stat_ssl s JOIN pg_stat_activity a USING (pid) WHERE a.usename = current_user;"
```

   Toutes les lignes doivent afficher `t` et `TLSv1.3`, celles de l'API comprises (en plus de celle de `psql`). Une ligne `f` : `DATABASE_SSL` absente ou mal orthographiée (l'API l'écrit aussi au démarrage : « Liaison avec la base NON chiffrée »).

> 💡 **Plus tard, vérifier aussi le certificat** : si Clever Cloud fournit le certificat de son autorité interne (à demander au support), le mettre dans `DATABASE_SSL_CA` (format PEM) et passer `DATABASE_SSL` à `verify`. La liaison sera alors protégée contre un faux serveur, et plus seulement contre l'écoute.

### 6 ter.4 Données « au repos »

Inventaire et protections : document 21 § 7 ter. À retenir pour la console : le **chiffrement du disque** de la base n'existe que sur un **plan dédié** (LUKS, AES-XTS), à demander lors du passage du plan DEV au plan dédié (§ 3.1).

---

## 7. En cas de problème

| Symptôme | Cause probable | Que faire |
|---|---|---|
| Déploiement de l'API en échec, `Configuration invalide` dans les logs | Variable manquante ou dangereuse | Lire la liste affichée, corriger dans **Environment variables**, **Restart** |
| Échec pendant `migrate:deploy` | Base non reliée, ou migration en erreur | Vérifier la liaison `senlis-pg` ; l'ancienne version reste en ligne en attendant |
| Site en ligne, mais « Erreur réseau » partout | `VITE_API_URL` absente au moment du build, ou `CLIENT_URL` différente de l'adresse du site (CORS) | Corriger, puis **Rebuild and restart** du site |
| 404 en rafraîchissant une page | `CC_STATIC_CADDYFILE` absent : Caddy n'est pas utilisé | Ajouter la variable, **Rebuild and restart** |
| Aucune sauvegarde la nuit (rien de daté vers 2 h 47 dans `--list`), alors que `npm run backup` à la main fonctionne | `SENLIS_BACKUP_CRON` absente ou **mal orthographiée** (vécu le 02/12 : `SENLIS_BACKUP_CRO`) : `backup.sh` s'arrête alors **sans rien dire**, c'est le garde-fou du site Static | SSH : `echo "[$SENLIS_BACKUP_CRON]"` doit afficher `[true]` ; `crontab -l` doit lister `backup.sh` ; `bash -l $APP_HOME/clevercloud/backup.sh` doit afficher « 💾 Sauvegarde … ✅ » |
| L'API refuse de démarrer : « Sauvegarde : … manquant » | `SENLIS_BACKUP_CRON=true` sans la configuration complète | § 6 bis.2 : `BACKUP_S3_BUCKET`, `BACKUP_PASSPHRASE` (32 caractères au moins), Cellar **relié** à l'API |
| Sauvegarde : « permission denied for table pg_database » | Plan **DEV** : table système interdite ; ancienne version de la sauvegarde (format « custom ») | Déployer `main` à jour (format SQL, correctif du 01/12) |
| L'API ne démarre plus après avoir ajouté `DATABASE_SSL` ; journaux : « The server does not support SSL connections » ou « self-signed certificate » | `require` mal écrit, ou `verify` sans le bon certificat | `DATABASE_SSL="require"` ; `verify` seulement avec le certificat d'autorité dans `DATABASE_SSL_CA` |
| Des erreurs 500 « au hasard » (parkings absents de la carte, total des participants…) ; journaux : « too many connections » ou « remaining connection slots are reserved » | Plan **DEV** : 5 connexions au total, dépassées (vécu le 02/12) | `DATABASE_POOL_MAX="2"` sur l'API (§ 3.3), **Restart** ; fermer les sessions `psql` inutiles |
| Une page du site s'affiche mal ou un bouton ne fait rien ; la console (F12) montre « Refused to … because it violates the following Content Security Policy directive » | Le site utilise une source absente de la CSP (nouveau site tiers, balise style en ligne…) | Ajouter la source à la bonne directive de `client/Caddyfile` (ou déplacer le style dans `client/src/styles/`) ; `client/src/csp.test.js` doit rester vert |
| Démarrage de l'API : « ⚠️ Variable inconnue « … » : faute de frappe ? » | Une variable `SENLIS_…` ou `BACKUP_…` mal orthographiée | La renommer comme indiqué dans le message, **Restart** |
| Plus aucun email ne part en production après S5-24 ; journaux : « … STARTTLS … » ou « requireTLS » | Le serveur SMTP ne propose pas le chiffrement (mauvais hôte ou port) | `SMTP_HOST=smtp-relay.brevo.com`, `SMTP_PORT=587` |
| Restauration : « droit refusé pour créer l'extension « autoinc » » | Sauvegarde faite **avant** le correctif du 01/12 au soir : elle contient les extensions préinstallées par Clever Cloud, que seul un super-utilisateur peut recréer | Pour cette copie-là : restaurer en super-utilisateur (`gunzip -c … \| sudo -u postgres psql -v ON_ERROR_STOP=1 -d senlis_restauration`). Les sauvegardes suivantes ne contiennent que le schéma `public` |
| Restauration : « la relation « public.spatial_ref_sys » n'existe pas » | Sauvegarde faite **avant** le second correctif du 01/12 : elle contient les données de la table de **PostGIS** (extension installée par Clever Cloud), pas l'extension | Pour cette copie-là : restaurer sans arrêt sur erreur (`gunzip -c … \| psql -h localhost -U senlis -d senlis_restauration`, **sans** `-v ON_ERROR_STOP=1`) — seule cette ligne échoue. Les sauvegardes suivantes excluent automatiquement les tables des extensions |
| Sauvegarde : « pg_dump a échoué … server version mismatch » | `pg_dump` de la machine plus ancien que la base | § 6 bis.3 : `BACKUP_PG_DUMP` vers une version ≥ 16 |
| Sauvegarde : `NoSuchBucket` / `AccessDenied` | Nom du bucket différent, ou Cellar relié à une autre application | Comparer `BACKUP_S3_BUCKET` au nom affiché dans le tableau de bord Cellar ; vérifier la liaison |
| « Déchiffrement impossible : phrase secrète incorrecte ou fichier abîmé » | Mauvaise phrase (ou espace en trop), ou fichier incomplet | Recopier la phrase depuis le gestionnaire ; retélécharger le fichier |
| Images disparues après un déploiement | FS Bucket non monté | Vérifier `CC_FS_BUCKET` (chemin `/api/uploads`, hôte exact) et la liaison |
| Emails en indésirables | Domaine non authentifié dans Brevo, ou expéditeur d'un autre domaine (`@free.fr`) | § 2 bis : domaine authentifié, expéditeur `no-reply@senlis-participatif.fr` |
| Clé SMTP introuvable dans Brevo | Créée dans un autre compte Brevo | Comparer l'identifiant SMTP de Brevo et `SMTP_USER` (§ 2 bis) |
| Navigateur : `ERR_CERT_AUTHORITY_INVALID` / `SELF_SIGNED_CERT` ; `openssl` montre `CN = lolcatho.st` | **Pas de certificat** pour ce nom : c'est le certificat de secours de Clever Cloud | Comparer les entrées **A** d'OVH à la liste de la console (aucune en trop) ; puis supprimer et rajouter le domaine dans Clever Cloud ; en dernier recours, le support |
| Certificat HTTPS absent après 24 h | DNS encore vers l'ancienne cible | Vérifier la zone OVH (§ 4), puis supprimer et rajouter le domaine dans Clever Cloud |

---

## 8. Ce qui vient ensuite

- ~~**S5-24, partie 2**~~ : liaison API ↔ base chiffrée (`DATABASE_SSL`, § 6 ter.3).
- ~~**S5-23**~~ : sauvegarde quotidienne chiffrée de la base et des images vers Cellar, 30 jours → **§ 6 bis**.
- **S5-24** : en-têtes de sécurité du site (CSP, HSTS) dans `client/Caddyfile`, alertes d'exploitation.
- **S5-26 / S5-27** : référencement (`robots.txt`, `sitemap.xml`, Search Console avec validation DNS chez OVH).
