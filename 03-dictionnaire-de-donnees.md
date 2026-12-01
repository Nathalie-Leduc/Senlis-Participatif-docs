# Dictionnaire de données — Senlis Participatif

> Dérivé de `schema.prisma` v1.4 — état au 27/09/2026 (12 entités, 12 énumérations). Convention : tous les identifiants sont des UUID **générés par Prisma côté application** (`@default(uuid())`) et stockés en `TEXT` ; toutes les dates sont des `DateTime` UTC (`TIMESTAMP(3)` en base).

## USER — compte citoyen ou administratrice

| Attribut | Type | Contraintes | Description |
|---|---|---|---|
| id | UUID | PK | Identifiant unique |
| email | String | UNIQUE, NOT NULL | Adresse de connexion — jamais affichée publiquement |
| passwordHash | String | NOT NULL | Empreinte Argon2 du mot de passe (jamais le mot de passe en clair) |
| pseudo | String | UNIQUE, NOT NULL | Identité publique (votes, commentaires) — minimisation RGPD |
| role | Role | défaut `CITIZEN` | Niveau de droits (changé par un admin depuis « Comptes » : S5-19, S5R2-11) |
| situation | Situation | NULL | Résidence déclarée (auto-déclaratif, sans justificatif). Nullable pour les comptes antérieurs au champ ; **exigée par Zod** à toute nouvelle inscription |
| quartier | Quartier | NULL | Quartier IRIS de résidence — renseigné **uniquement** si `situation = AUTRE_QUARTIER`, remis à `NULL` sinon |
| travailleQuartier | Quartier | NULL | Quartier où la personne travaille (axe indépendant de la résidence). `NULL` = « ne travaille pas à Senlis » **ou** « jamais demandé » — ambiguïté assumée |
| travailType | TravailType | NULL | `COMMERCANT` (dirige/gère) ou `SALARIE` — significatif seulement si `travailleQuartier` est renseigné |
| emailVerified | Boolean | défaut `false` | Email confirmé par jeton — condition pour voter et répondre |
| notifyNewProposal | Boolean | défaut `true` | Préférence : être notifié des nouvelles propositions (Lot 2) |
| lastLoginAt | DateTime | NULL | Dernière connexion réussie (après le code 2FA pour un admin). NULL pour les comptes antérieurs au champ → l'inactivité se compte depuis `createdAt` (S5A-05) |
| inactivityWarnedAt | DateTime | NULL | Date de l'email d'avertissement avant suppression pour inactivité ; remis à NULL à la connexion suivante (S5A-05) |
| travailleASenlis | Boolean | NULL | « Travaille à Senlis » dit explicitement : oui / non / NULL = jamais demandé (S5R-05). Un quartier de travail renseigné implique « oui » ; « non » efface quartier et rôle de travail |
| tokenVersion | Int | défaut 0 | Numéro de « serrure » recopié dans chaque JWT (`tv`) ; incrémenté à chaque changement ou réinitialisation du mot de passe → toutes les sessions antérieures sont révoquées (S5A-06) |
| notifySurveyClosed | Boolean | défaut `true` | Préférence : être notifié des clôtures d'enquête (Lot 2) |
| createdAt / updatedAt | DateTime | auto | Traçabilité |

## AUTH_TOKEN — jeton email à usage unique

| Attribut | Type | Contraintes | Description |
|---|---|---|---|
| id | UUID | PK | Identifiant unique |
| tokenHash | String | UNIQUE, NOT NULL | Empreinte du jeton (le jeton en clair n'est jamais stocké) |
| type | TokenType | NOT NULL | `VERIFY_EMAIL`, `RESET_PASSWORD` ou `TWO_FACTOR_LOGIN` |
| expiresAt | DateTime | NOT NULL | Péremption : 60 min pour les liens email (`TOKEN_TTL_MINUTES`), 10 min pour le code 2FA (`TWO_FACTOR_TTL_MINUTES`) |
| usedAt | DateTime | NULL | Renseigné à la consommation → jeton à usage unique |
| attempts | Int | défaut 0 | Essais ratés sur un code 2FA : au 5e, le code est invalidé (S5A-06) |
| userId | UUID | FK → USER, CASCADE | Propriétaire du jeton |
| createdAt | DateTime | auto | Traçabilité |

## PROPOSAL — proposition d'aménagement

| Attribut | Type | Contraintes | Description |
|---|---|---|---|
| id | UUID | PK | Identifiant unique |
| slug | String | UNIQUE, NOT NULL | Identifiant d'URL lisible (`pietonnisation-centre-historique`) |
| title | String | NOT NULL | Titre |
| summary | String | NOT NULL | Accroche (~200 caractères) pour les cartes de liste |
| content | Text | NOT NULL | Argumentaire complet en Markdown (chiffres, sources) |
| status | ProposalStatus | défaut `DRAFT` | Cycle de vie (cf. diagramme d'activité) |
| lat / lng | Float | NULL | Point d'ancrage du marqueur sur la carte |
| geoJson | Json | NULL | Réglage avancé : tracé libre (GeoJSON, format natif Leaflet) — effaçable (`null`) depuis S5R-10 |
| zoneWholeCity | Boolean | défaut false | Zone concernée : toute la ville (S5R-10) |
| zoneQuartiers | Quartier[] | défaut `[]` | Zone concernée : quartiers (Centre historique et Saint-Vincent compris), contours affichés depuis `iris-senlis.geojson` (propriété `quartier` de chaque contour, S5R2-06) ; exclusif avec `zoneWholeCity` (S5R-10) |
| imagePath | String | NULL | Chemin **relatif** de l'image (`/uploads/proposals/<uuid>.webp`), jamais l'URL complète — recompressée en WebP 1200 px par Sharp (métadonnées EXIF/GPS supprimées au passage) |
| authorId | UUID | FK → USER, NULL, SET NULL | Auteur — anonymisé si le compte est supprimé |
| moderationNote | String | NULL | Motif communiqué à l'auteur en cas de rejet (Lot 2) |
| createdAt | DateTime | auto | Création |
| publishedAt | DateTime | NULL | Date de publication |
| closesAt | DateTime | NULL | Clôture programmée des votes |

## VOTE — expression d'un citoyen sur une proposition

| Attribut | Type | Contraintes | Description |
|---|---|---|---|
| id | UUID | PK | Identifiant unique |
| value | VoteValue | NOT NULL | `POUR`, `CONTRE` ou `NEUTRE` |
| userId | UUID | FK → USER, CASCADE | Votant |
| proposalId | UUID | FK → PROPOSAL, CASCADE | Proposition visée |
| createdAt / updatedAt | DateTime | auto | Un changement d'avis met à jour, ne duplique pas |
| — | — | **UNIQUE(userId, proposalId)** | Un citoyen = un vote par proposition (garanti par PostgreSQL) |

## COMMENT — argument structuré sous une proposition (Lot 2)

| Attribut | Type | Contraintes | Description |
|---|---|---|---|
| id | UUID | PK | Identifiant unique |
| content | Text | NOT NULL | Texte de l'argument |
| stance | Stance | NOT NULL | Position défendue : `POUR` / `CONTRE` / `NEUTRE` (affichage en colonnes) |
| status | CommentStatus | défaut `PENDING` | Modération a priori : visible seulement si `APPROVED` |
| authorId | UUID | FK → USER, NULL, SET NULL | Auteur — anonymisé si compte supprimé |
| proposalId | UUID | FK → PROPOSAL, CASCADE | Proposition commentée |
| createdAt | DateTime | auto | Traçabilité |

## SURVEY — enquête citoyenne

| Attribut | Type | Contraintes | Description |
|---|---|---|---|
| id | UUID | PK | Identifiant unique |
| slug | String | UNIQUE, NOT NULL | Identifiant d'URL |
| title | String | NOT NULL | Titre (« Stationnement et déplacements dans le centre historique ») |
| description | Text | NOT NULL | Contexte affiché en tête du questionnaire |
| audienceSituations | Situation[] | défaut `[]` | Public visé, famille RÉSIDENCE : situations visées (S5R-07) |
| audienceQuartiers | Quartier[] | défaut `[]` | Pour « autre quartier » : lesquels (vide = tous les autres quartiers) |
| audienceWorkQuartiers | Quartier[] | défaut `[]` | Public visé, famille TRAVAIL : quartiers de travail (vide = n'importe où) |
| audienceWorkTypes | TravailType[] | défaut `[]` | Rôles visés : dirigeant·e, salarié·e (vide = tous). Toutes les listes vides = tout le monde ; les deux familles se combinent par un OU (voir `lib/audience.js`) |
| status | SurveyStatus | défaut `DRAFT` | `DRAFT` → `OPEN` → `CLOSED` |
| resultsPublished | Boolean | défaut `false` | Distinct du statut : l'admin décide quand les résultats deviennent publics (avant : visibles par l'admin seul) |
| opensAt / closesAt | DateTime | NULL | Fenêtre de collecte |
| createdAt | DateTime | auto | Traçabilité |

## QUESTION — question d'une enquête

| Attribut | Type | Contraintes | Description |
|---|---|---|---|
| id | UUID | PK | Identifiant unique |
| label | String | NOT NULL | Intitulé (« Combien de voitures compte votre foyer ? ») |
| helpText | String | NULL | Précision affichée sous la question |
| type | QuestionType | NOT NULL | Type de saisie (cf. énumérations) |
| required | Boolean | défaut `true` | Réponse obligatoire ou non |
| order | Int | NOT NULL | Position dans le questionnaire |
| uiHint | String | NULL | Indicateur de rendu, seulement pour `TEXTE_LIBRE` — ex. `VILLE_FR` : suggestions de communes via l'API officielle `geo.api.gouv.fr` (stockage et agrégation inchangés) |
| syncsToProfile | String | NULL | `situation` \| `quartier` \| `travailleQuartier` \| `travailType` \| `travailleASenlis` (Oui/Non, S5R-05) — la réponse met aussi à jour ce champ du profil (après le COMMIT, jamais à sa place). Réservé à `CHOIX_UNIQUE` (Zod) ; `OUI_NON` sert au seul préremplissage |
| minValue / maxValue | Float | NULL | NOMBRE uniquement : bornes de la réponse (ex. au moins 1 véhicule professionnel) — vérifiées par l'API et le navigateur (S5R-05) ; **entières** (validateur, recette du 24/11) |
| maxChoicesFromId | UUID | FK → QUESTION, NULL, SET NULL | CHOIX_MULTIPLE uniquement : pas plus de cases que la réponse à cette question « Nombre » précédente (S5R-05) |
| surveyId | UUID | FK → SURVEY, CASCADE | Enquête parente |
| — | — | **UNIQUE(surveyId, order)** | Pas deux questions au même rang |

## QUESTION_OPTION — option de réponse d'une question fermée

| Attribut | Type | Contraintes | Description |
|---|---|---|---|
| id | UUID | PK | Identifiant unique |
| label | String | NOT NULL | Libellé (« Box ou garage privé », « Voirie payante »…) |
| order | Int | NOT NULL | Position d'affichage |
| syncValue | String | NULL | Valeur d'enum exacte écrite dans le profil quand cette option est choisie (ex. `CENTRE_RESIDENT`) — pont explicite entre un libellé français et une valeur technique ; `'true'` / `'false'` pour « travaille à Senlis » |
| endsSurvey | Boolean | défaut false | Choisir cette option termine l'enquête : plus aucune question n'est posée après (CHOIX_UNIQUE, OUI_NON — S5R-05) |
| questionId | UUID | FK → QUESTION, CASCADE | Question parente |
| — | — | **UNIQUE(questionId, order)** | Pas deux options au même rang |

## SURVEY_RESPONSE — « bulletin » d'un citoyen pour une enquête

| Attribut | Type | Contraintes | Description |
|---|---|---|---|
| id | UUID | PK | Identifiant unique |
| submittedAt | DateTime | auto | Horodatage de soumission |
| surveyId | UUID | FK → SURVEY, CASCADE | Enquête concernée |
| userId | UUID | FK → USER, NULL, SET NULL | Répondant — **pseudonymisation** : le lien sert uniquement à empêcher la double réponse ; il est rompu (NULL) si le compte est supprimé, les statistiques survivent |
| — | — | **UNIQUE(userId, surveyId)** | Un citoyen = une réponse par enquête |

## ANSWER — réponse à une question donnée

| Attribut | Type | Contraintes | Description |
|---|---|---|---|
| id | UUID | PK | Identifiant unique |
| responseId | UUID | FK → SURVEY_RESPONSE, CASCADE | Bulletin parent |
| questionId | UUID | FK → QUESTION, CASCADE | Question visée |
| optionId | UUID | FK → QUESTION_OPTION, NULL, CASCADE | Option choisie (questions fermées) — N lignes pour un choix multiple |
| valueText | String | NULL | Réponse libre (type `TEXTE_LIBRE`) |
| valueNumber | Float | NULL | Réponse numérique (type `NOMBRE`) — **nombre entier** imposé par l'API (validateur et moteur d'enquête, recette du 24/11 : une question « Nombre » compte des véhicules, des personnes…) ; colonne gardée en `Float` pour ne pas exiger de migration |
| — | — | **UNIQUE(responseId, questionId, optionId)** | Pas de double coche |

> Règle d'intégrité applicative (validée par Zod, en complément des contraintes SQL) : **une seule** des trois valeurs (`optionId`, `valueText`, `valueNumber`) est renseignée, en cohérence avec le `type` de la question.

## QUESTION_CONDITION — condition d'affichage d'une question (S5R-05)

| Attribut | Type | Contraintes | Description |
|---|---|---|---|
| questionId | UUID | PK (composée), FK → QUESTION, CASCADE | La question conditionnée |
| optionId | UUID | PK (composée), FK → QUESTION_OPTION, CASCADE | L'option (d'une question **antérieure**) qui la fait apparaître |

> Plusieurs lignes pour une même question = « OU » : elle s'affiche si l'une des options a été choisie. Aucune ligne = question toujours affichée. Remplace l'ancien champ `QUESTION.showIfOptionId` (une seule condition possible).

## OPTION_CONDITION — condition d'une option (S5R2-02)

| Attribut | Type | Contraintes | Description |
|---|---|---|---|
| optionId | UUID | PK (composée), FK → QUESTION_OPTION, CASCADE | L'option conditionnelle (ex. « Bus régional ») |
| triggerOptionId | UUID | PK (composée), FK → QUESTION_OPTION, CASCADE | L'option qui la fait proposer, choisie à une question **antérieure** (ex. « Une autre ville ») |

> Même principe que QUESTION_CONDITION, une option plus bas : plusieurs lignes = « OU ». Aucune ligne = option toujours proposée. Une question dont aucune option n'est proposée est sautée. Une option non proposée est refusée à l'envoi (400) ; dans les résultats, `offeredTo` indique à combien de personnes elle a été proposée.

## ADMIN_AUDIT_LOG — Journal des actions d'administration (S5A-06)

| Attribut | Type | Contraintes | Description |
|---|---|---|---|
| id | UUID | PK | Identifiant |
| action | String | NOT NULL | Code de l'action : `ADMIN_LOGIN`, `USER_ROLE_CHANGED`, `PROPOSAL_CREATED/UPDATED/IMAGE_UPLOADED/IMAGE_REMOVED/DELETED`, `SURVEY_CREATED/UPDATED/DELETED`, `PARKING_CREATED/UPDATED/DELETED` |
| actorId | UUID | FK → USER, NULL, SET NULL | L'admin qui a agi ; NULL si son compte a été supprimé depuis |
| actorPseudo | String | NOT NULL | Pseudo recopié au moment de l'action (reste lisible après suppression du compte) |
| targetType / targetId | String | NULL | Objet visé (ex. `Proposal` + son id) |
| details | Json | NULL | Quelques informations utiles (titre, champs modifiés, rôle avant/après) — jamais de secret ni de contenu citoyen |
| createdAt | DateTime | défaut now(), INDEX | Date de l'action ; purge après 6 mois |

## PARKING — parking de la carte, tenu par l'administration (S5R2-05)

| Attribut | Type | Contraintes | Description |
|---|---|---|---|
| id | UUID | PK | Identifiant |
| name | String | NOT NULL, UNIQUE | Nom (ex. « Parking Saint-Rieul ») — unique : pas de doublon |
| places | Int | NULL, ≥ 0 | Nombre de places (plan 2023) |
| regime | ParkingRegime | NULL | Régime (guide 2025) ; NULL = « à préciser » |
| charging | ParkingCharging | NOT NULL, défaut AUCUNE | Recharge électrique : aucune, installée, en projet |
| chargingPoints | Int | NULL | Nombre de points de recharge, si connu (effacé si AUCUNE) |
| pmrPlaces | Int | NULL | Places réservées aux personnes à mobilité réduite |
| note | String | NULL, ≤ 300 | Remarque (ex. règles du disque, tarif propre) |
| geometry | Json (GeoJSON) | NULL | Emplacements (recette du 20/10) : `GeometryCollection` de `Point` (une aire) et de `LineString` (places le long d'une rue, 2 à 200 points), coordonnées `[longitude, latitude]` dans Senlis, 50 au plus ; NULL = pas encore placé (absent de la carte publique). Remplace `lat` / `lng` (migration `parking_locations`) |
| createdAt / updatedAt | DateTime | | Dates de création et de modification |

> Aucune donnée personnelle. Données initiales : `api/prisma/data/parkings-initiaux.js` (19 parkings, plan 2023 + guide 2025), insérées par le seed si la table est vide.

## Énumérations

| Énumération | Valeurs | Usage |
|---|---|---|
| Role | CITIZEN, EDITOR, ADMIN | Droits du compte — EDITOR = « Admin-test » (S5R2-11) : prépare et teste des brouillons, ne publie jamais, ne voit pas les réponses |
| ProposalStatus | DRAFT, PENDING_REVIEW, PUBLISHED, REJECTED, CLOSED, ARCHIVED | Cycle de vie d'une proposition |
| VoteValue | POUR, CONTRE, NEUTRE | Sens du vote |
| Stance | POUR, CONTRE, NEUTRE | Position d'un argument (Lot 2) |
| CommentStatus | PENDING, APPROVED, REJECTED | Modération a priori (Lot 2) |
| SurveyStatus | DRAFT, OPEN, CLOSED | Cycle de vie d'une enquête |
| QuestionType | CHOIX_UNIQUE, CHOIX_MULTIPLE, NOMBRE, OUI_NON, TEXTE_LIBRE | Type de saisie d'une question |
| TokenType | VERIFY_EMAIL, RESET_PASSWORD, TWO_FACTOR_LOGIN | Nature d'un jeton email (lien ou code 2FA admin) |
| Situation | CENTRE_RESIDENT, AUTRE_QUARTIER, HORS_SENLIS | Résidence déclarée (`CENTRE_COMMERCANT` retiré le 22/09/2026 : redondant avec l'axe travail) |
| Quartier | CENTRE_HISTORIQUE, SAINT_VINCENT, BRICHEBAY, BON_SECOURS, VAL_AUNETTE_GATELIERE, ZONE_INDUSTRIELLE, VILLEVERT, JARDINIERS | 8 quartiers : les 7 IRIS INSEE, le « Centre Ville » coupé en deux d'après le plan municipal de 2018 (S5R2-06) — `CENTRE_HISTORIQUE` = le seul Centre historique (ex-« Centre-Sud »), `SAINT_VINCENT` = Quartier Saint-Vincent (ex-« Centre-Est – Saint-Vincent »), un « autre quartier » pour la résidence. `CENTRE_HISTORIQUE` n'est pas un quartier de résidence (couvert par `Situation.CENTRE_RESIDENT`). Liste commune : `api/src/lib/quartiers.js` |
| TravailType | COMMERCANT, SALARIE | Rôle dans l'activité exercée à Senlis |
| ParkingRegime | GRATUIT, ZONE_ROUGE, ZONE_VERTE, GARE, DUREE_LIMITEE, PARC_PAYANT | Régime d'un parking (S5R2-05) — `PARC_PAYANT` : tarif propre (ex. Brunehaut, ÉcoQuartier) |
| ParkingCharging | AUCUNE, EXISTANTE, EN_PROJET | Bornes de recharge d'un parking (S5R2-05) |

## Données personnelles — classement RGPD (rappel)

| Donnée | Catégorie | Visibilité publique | Commentaire |
|---|---|---|---|
| email | Identifiant direct | Jamais | Sert à la connexion et aux emails transactionnels |
| pseudo | Identifiant indirect | Oui | Choisi librement — conseiller de ne pas utiliser son nom réel |
| situation / quartier / travailleQuartier / travailType | Profil déclaratif | Jamais individuellement | Utilisés seulement en agrégat (segmentation) — attention aux petits effectifs (voir audit 21) |
| votes | Opinion sur un projet local | Jamais individuellement | Seuls les totaux sont publiés |
| réponses d'enquête | Données déclaratives | Jamais individuellement | Pseudonymisées ; les `TEXTE_LIBRE` peuvent contenir des données identifiantes |
| passwordHash, tokenHash | Secrets | Jamais | Empreintes (Argon2id / SHA-256), jamais le secret en clair |
