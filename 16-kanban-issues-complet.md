# Backlog complet — jusqu'à la mise en ligne du Lot 1 (23 semaines)

> Rythme : **5 jours / semaine**, 112 jours jusqu'à la mise en ligne. Chaque issue = une carte du kanban GitHub Projects, un *milestone* = un sprint. Les jours (J1 → J110) sont indicatifs : ils supposent des journées pleines — si tu développes à mi-temps, double le calendrier, pas le contenu.
>
> **Mise à jour v1.1** : +6 issues `joy:palier-*` (mascotte, animations, sections colorées) intégrées aux sprints existants sans modifier le calendrier — les issues design sont courtes (0,5 à 1,5 j) et se glissent dans les marges de chaque sprint.
>
> **Mise à jour v1.2** : Sprint 5 renforcé sur trois points qui n'étaient pas prévus au départ — sécurité (mot de passe CNIL + 2FA email admin) et accessibilité (widget complet plutôt qu'un simple audit). +5 jours au calendrier total (65 → 70 j), répercutés sur les sprints 6 et 7.
>
> **Mise à jour v1.3** : la conclusion du Sprint 5 ("Lot 1 en ligne") passait sous silence tout ce qu'une VRAIE mise en ligne demande au-delà du code — nom de domaine, hébergement, sauvegardes, chiffrement, communication de lancement. +4 issues (S5-11 à S5-14), +4 jours au calendrier total (70 → 74 j), répercutés sur les sprints 6 et 7.
>
> **Mise à jour v1.4** : revue du cahier des charges avant déploiement — le moteur d'enquêtes (Sprint 4) ne répondait pas complètement au premier cas d'usage (enquête stationnement ciblée résidents/commerçants du centre) : rien ne vérifiait la situation géographique des répondants, les résultats étaient toujours publics, aucune vue admin détaillée, aucun moyen de scinder une enquête par public. Nouveau sous-groupe **Sprint 5bis** (6 issues, S5-15 à S5-20). +7 jours au calendrier total (74 → 81 j), répercutés sur les sprints 6 et 7. Réordonné ensuite : Sprint 5bis (revue enquêtes) passe avant Sprint 5ter (mise en ligne réelle, ex-S5-11 à S5-14) — corriger le fond avant de déployer et communiquer.
>
> **Mise à jour v1.5** : les citoyens d'"un autre quartier de Senlis" n'avaient aucun moyen de préciser lequel — risque de sentiment d'exclusion, et aucune donnée exploitable pour cibler de futures enquêtes/propositions par quartier. +1 issue (S5-13, menu en cascade vers les 6 quartiers IRIS INSEE hors centre historique — Brichebay, Bon Secours, Val d'Aunette-Gâtelière, Zone Industrielle, Villevert, Jardiniers). +1 jour au calendrier total (81 → 82 j), répercuté sur la suite du Sprint 5bis, le Sprint 5ter, et les sprints 6 et 7.
>
> **Mise à jour v1.6** : l'enquête stationnement (S5-17) a été affinée avec la mairie sur le fond — distinguer 4 profils (habitant, patron/gérant, salarié, visiteur occasionnel), les véhicules professionnels séparément des personnels, les difficultés de stationnement rencontrées, les freins d'accès sans voiture pour les non-résidents du centre. Une vraie limite du moteur assumée au passage : pas de détail "par véhicule" (plusieurs voitures = choix multiple des emplacements utilisés, sans répartition fine), et la sélection de ville reste en texte libre plutôt qu'un vrai annuaire INSEE avec autocomplétion (fonctionnalité à part entière, pas encore chiffrée). Au passage : le compteur "participants" de l'accueil affichait un 0 fixe, remplacé par un vrai chiffre (citoyens ayant voté ou répondu à une enquête), et ajout du lien "Voir les enquêtes". +1 jour au calendrier total (82 → 83 j), répercuté sur le Sprint 5ter et les sprints 6 et 7.
>
> **Mise à jour v1.7** : +1 issue (S5-18, champ ville avec suggestions via l'API officielle geo.api.gouv.fr — DINUM, gratuite et sans clé — plutôt qu'un vrai nouveau type de question : un simple indicateur sur une question TEXTE_LIBRE existante). +2 jours au calendrier total (83 → 85 j), répercutés sur le Sprint 5ter et les sprints 6 et 7.
>
> **Mise à jour v1.8** : ajout du détail de stationnement PAR VÉHICULE au backlog non planifié (BACKLOG-01) — noté pour ne pas être oublié, mais volontairement sans jour ni estimation tant qu'une vraie conception n'a pas eu lieu. Aucun impact sur le calendrier des 85 jours.
>
> **Mise à jour v1.9** : +3 issues (S5-19 gestion simple des comptes — promouvoir/rétrograder un admin, sans la hiérarchie complète ; S5-20 mémoriser l'appareil de confiance 1h après un 2FA réussi ; S5-21 résultats segmentés par profil de répondant + export impression/PDF, propositions et enquêtes). +3 jours au calendrier total (85 → 88 j), répercutés sur le Sprint 5ter et les sprints 6 et 7. La hiérarchie complète des rôles (admin mairie, salariés, maisons de quartier, délégués + circuit de validation) est notée en backlog non planifié (BACKLOG-02) — un chantier plus vaste que tout le moteur de branchement réuni, à concevoir en détail avant de le chiffrer.
>
> **Mise à jour v1.10** (23/09/2026) : audit sécurité / RGPD / accessibilité avant la mise en ligne (voir `21-audit-securite-rgpd-accessibilite.md`). Nouveau bloc **Sprint 5 audit** (8 issues, S5A-01 à S5A-08), placé **après S5-21 et avant la mise en ligne réelle (Sprint 5ter)** : on ne met pas en ligne un site qui laisse ses droits d'admin à un compte rétrogradé ou qui envoie l'IP de ses visiteurs à Google. +7 jours de travail (88 → 96 j au calendrier, S5-21 et S5A se chevauchant d'un jour), répercutés sur les sprints 5ter, 6 et 7. Au passage : cases ✅ ajoutées aux sprints 0 à 4 (tous livrés, tag `v0.3.0` pour la carte), S5-16 coché (livré mais oublié), S5-21 complété le 24/09 (volet propositions + seuil de confidentialité de 5 personnes, ajouté à ses critères par l'audit), `develop` → `dev` dans les règles, calendrier semaines/jours réaligné. Pour le Lot 2 : les préférences de notification devront passer à `false` par défaut (RGPD art. 25, protection des données par défaut) — noté dans S7-04.
>
> **Ajout v1.10 (28/09/2026, pendant S5A-07)** : deux constats versés dans S5A-08 plutôt que corrigés au passage — (1) la config ESLint du client n'a pas de clé `files` : les fichiers `.jsx` sont ignorés (« File ignored because no matching configuration »), donc aucune page n'est réellement lintée ; l'activer demande `eslint-plugin-react` (sinon 137 faux « unused-vars » sur les composants utilisés en JSX) ; (2) `Connexion.jsx` accepte un `?redirect=` commençant par `//` (URL « protocole-relative ») — pas de fuite, `pushState` lève une erreur, mais à refuser explicitement.
>
> **Mise à jour v1.11** (30/09/2026) : **retours de recette** de Nath avant la mise en ligne (document `23-retours-recette-2026-09-30.md`). Nouveau bloc **Sprint 5 recette** (13 issues, S5R-01 → S5R-13, 14 jours) inséré entre le Sprint 5 audit (✅ terminé) et la mise en ligne réelle (Sprint 5ter), qui glisse de 14 jours ; Sprints 6 et 7 décalés d'autant (96 → 110 jours). Bug majeur diagnostiqué : la page de vérification d'email envoyait le jeton **deux fois** (StrictMode de React en développement) et affichait « jeton invalide » alors que l'adresse était bien vérifiée. Dix propositions d'évolution classées **Lot 3** (à présenter à la mairie), listées en fin de backlog.
>
> **Mise à jour v1.12** (02/10/2026) : ajout de **S5R-02b** (vérification DNS du domaine de l'email côté API), née d'une proposition de Nath après S5R-02 ; placée juste après S5R-03. +0,5 jour, arrondi à 1 jour de décalage pour la suite (5ter, 6 et 7 : +1 jour ; 111 jours au total).
>
> **Mise à jour v1.13** (08/10/2026) : **deuxième recette** (document `29-retours-recette-2026-10-08.md`). Nouveau bloc **Sprint 5 recette 2** (S5R2-01 → S5R2-10, 12,5 jours, S5R-13 reportée dedans) : mode test pour l'admin, options conditionnelles, enquête v3.1, Chart.js, parkings officiels du centre, quartiers du plan municipal, lecture au survol, audit complet et refactorisation (avec BACKLOG-03). Le **Sprint 5ter** gagne le référencement (S5-26, S5-27). Les **Sprints 6 et 7, les backlogs et le Lot 3** deviennent l'**offre d'évolutions à la mairie** (document `30`, chiffrée par thème) : le calendrier s'arrête désormais à la **mise en ligne, J110** (semaine 22).
>
> **Décisions du 09/10/2026** : options conditionnelles confirmées ; centre séparé en « Centre historique » et « Quartier Saint-Vincent » (couleurs inchangées) ; voix neuronales Azure (offre gratuite) ; parkings gérés par l'administration (plan 2023 + guide Indigo 2025) ; enquête v3.1 relue en entier — +3 jours. S5R2-09 et S5R2-10 validées ; ajout de **S5R2-11**, rôle « Admin-test » limité aux brouillons (+1,5 j, arrondi à 2) , et de **S5R2-12**, modèles en premier dans les formulaires d'enquête et de proposition (+1 j) : mise en ligne à **J110**.
>
> **S5R2-01 livrée** (09/10/2026) : `POST /surveys/:id/test` (validation partagée avec la vraie réponse via `evaluateSubmission`), bouton « 🧪 Tester l'enquête » pour l'admin à la place de « Répondre », bandeau « Mode test », pas de pré-remplissage depuis le profil de l'admin, récapitulatif du chemin et « Recommencer le test » ; une vraie réponse d'un admin est refusée (403 `ADMIN_CANNOT_RESPOND`).
>
> **S5R2-11 livrée** (09/10/2026) : rôle `EDITOR` (« Admin-test », migration `add_editor_role`) ; API — `isStaff` (listes et préparation) et `canEditDrafts` (l'élément visé est un brouillon et le reste : `status` ≠ DRAFT ou `resultsPublished` → 403 `DRAFTS_ONLY`), 2FA et journal comme un admin, résultats détaillés et comptes réservés à l'admin ; **l'équipe (admin compris) ne vote plus** (403 `STAFF_CANNOT_VOTE`), conformément au tableau § 8.4 ; client — menu de gestion sans « Comptes », bandeau « Mode Admin-test », boutons masqués hors brouillons, statut figé à « Brouillon », bouton « 🧪 Tester » dans la liste des enquêtes, page « Comptes » avec menu à trois rôles.
>
> **Précision du 09/10 (après S5R2-11)** : l'Admin-test peut **tester toutes les enquêtes**, ouvertes et clôturées comprises — le mode test n'enregistre rien (`canEditDrafts` retiré de `POST /surveys/:id/test`, bouton « 🧪 Tester » sur chaque ligne de la liste). Modifier, supprimer et publier restent réservés aux brouillons / à l'admin. Les propositions n'ont pas de mode test : l'Admin-test les consulte via « Voir » (votes désactivés). Branche `fix/editor-test-any-status`.
>
> **Mise à jour v1.14** (12/10/2026) : ajout de **S5R2-13**, sauvegarde automatique des saisies en cours (demande de Nath du 12/10 : « si l'admin sort de la création d'enquête en cours, tout est perdu » ; et les réponses déjà commencées par un citoyen), placée juste après S5R2-12 (mêmes formulaires) : +1 jour, les issues suivantes glissent d'un jour — **mise en ligne à J111**. **S5R2-12 livrée** : bloc « Partir d'un modèle » en tête des deux formulaires de création (composant commun `TemplatePicker`), cinq modèles de proposition (`constants/proposalTemplates.js`, argumentaire en quatre rubriques), confirmation avant d'écraser un texte saisi et avant d'enregistrer des passages [entre crochets].
>
> **S5R2-13 livrée** (12/10/2026) : `utils/draftStorage.js` (clé `senlis:draft:<compte>:<formulaire>`, 7 jours, effacement à la déconnexion) et hook `useFormDraft` (rien n'est enregistré tant que rien n'a été modifié ; chaque modification ensuite ; pause pendant la décision). Admin et Admin-test : écran « Une saisie non enregistrée a été retrouvée » — « Reprendre ma saisie » / « Repartir de zéro » — à la place du formulaire (enquête et proposition, création et modification ; l'image d'une proposition n'est pas gardée). Citoyen : reprise automatique à la question atteinte, réponses précédentes conservées (« ← Précédent »), message « Nous avons repris vos réponses du… » avec « Recommencer à zéro » ; réponses remises en place seulement si la question et l'option existent encore ; jamais en mode test. Politique de confidentialité (`constants/legal.js`, mise à jour du 12/10) et registre (fiche 3).
>
> **S5R2-02 livrée** (12/10/2026) : table `OptionCondition` (migration `option_conditions`) ; moteur `surveyPath` (questions affichées ET options proposées ; question sans option proposée sautée ; choix non proposé ignoré), copie navigateur vérifiée **identique** par un test ; option non proposée refusée à l'envoi et en mode test (400) ; résultats : `offeredTo` (« proposée à N personnes ») ; constructeur : « + Proposer seulement si… » sous chaque option (questions antérieures seulement), nettoyage et déplacements tenant compte des conditions d'options ; modèles d'enquête : `showIf` sur une option ; options nommées pour les lecteurs d'écran.
>
> **S5R2-06 livrée** (12/10/2026) : quartier `SAINT_VINCENT` (migration `saint_vincent`, liste commune `api/src/lib/quartiers.js`) accepté partout — profil, zone d'une proposition, public visé, synchronisation ; « un autre quartier de Senlis (dont Saint-Vincent) » ; profils existants inchangés. Les contours sont désormais repérés par **quartier** (`properties.quartier`, `quartierOfFeature`) et non plus par code IRIS (deux quartiers partagent celui du centre). Outil `/admin/quartiers` : plan municipal en surimpression (image locale, transparence, calage), tracé au clic ou au clavier, découpage exact avec `polygon-clipping` (Saint-Vincent = centre INSEE ∩ tracé, Centre historique = centre − tracé ; débordement ignoré et mesuré — précision du 12/10), téléchargement du nouveau `iris-senlis.geojson` à placer dans le dépôt. **Contours publiés le 13/10** : la limite entre les deux quartiers est la **rue de la République** (indication de Nath) — fichier `iris-senlis.geojson` calculé le long de la rue (précision de quelques mètres), sans tracé à la main ; l'outil reste disponible pour un recalage, ou pour les contours officiels du service SIG. Au passage : les boutons désactivés se voient enfin désactivés (tout le site).
>
> **S5R2-03 livrée** (13/10/2026) : enquête stationnement **v3.1** (même fichier `stationnement-v3.js`, même slug) — périmètre Centre historique, Saint-Vincent « autre quartier » (Q1, Q2, Q5), « Bus régional » proposé seulement aux résident·es d'une autre ville (option conditionnelle, Q9 et Q23), activités en 6 familles + « Autre » avec exemples en aide, « Laquelle ? » facultative, « voitures ou motos », invitation aux salarié·es déplacée sous « À ce titre… » ; `npm run seed:prod -- --remplacer` (refusé en production s'il existe une vraie réponse) ; document `25` mis à jour (tableau des 39 questions régénéré depuis le code).
>
> **Correctifs de recette du 13/10/2026** (hors numérotation, branches `fix/survey-form-save` puis `fix/admin-back-and-closing`) : enregistrer une grande enquête (limite JSON portée à 100 ko pour `/api/v1/surveys`, barre d'enregistrement collée en bas avec l'erreur à côté du bouton) ; lien « ← Retour » sur la page d'une proposition et d'une enquête (vers la liste d'où l'on vient — administration pour l'équipe, liste publique sinon ; « Comptes » n'a pas de page de détail) ; « Clôturer… » au choix **maintenant** (arrêt ou annulation) ou **à une date précise** (fin programmée, le soir du jour choisi à 23 h 59, puis passage automatique en « Clôturée ») ; « Rouvrir » efface une date de clôture passée ; suppression d'une enquête qui a des réponses : **en développement seulement**, pour un admin, après avoir tapé SUPPRIMER (`DELETE /surveys/:id?avecReponses=1`) — toujours refusée en production (on la clôture). Complément du 14/10 : rouvrir avec une date de clôture passée est refusé avec un message clair (400 `CLOSES_AT_PAST`, avertissement dans le formulaire), erreurs des actions affichées dans la ligne de l'enquête.
>
> **S5R2-04 livrée** (14/10/2026) : composant `ResultChart` (Chart.js 4 + `react-chartjs-2` 5) sur `/enquetes/:slug/resultats` et `/admin/enquetes/:id/stats` — barres horizontales par défaut ; « Secteurs » proposés seulement pour une réponse unique de 3 à 5 options sans option conditionnelle (avec part « Sans réponse ») : à 2 parts ou avec des choix multiples, un camembert se lit mal ou ment ; palette de 5 couleurs dérivée de la charte, vérifiée daltonisme ; tableau des nombres sous chaque graphique, canvas décrit (`role="img"`) ; Chart.js dans un fichier à part (~58 ko compressés), chargé seulement par les pages de résultats (test garde-fou) ; impression vérifiée (cerf et ♿ masqués).
>
> **Complément S5R2-04** (14/10/2026, recette) : « Secteurs » proposé sur TOUTES les questions à réponse unique (la limite de 3 à 5 options privait « Dans quel quartier ? » et la plupart des questions de l'enquête stationnement) ; 8 couleurs, ordre calculé pour chaque nombre de parts (voisines toujours distinctes, daltonismes compris) ; au-delà de 8 parts, regroupement « Autres réponses » ; message à la place d'un anneau vide.
>
> **S5R2-05 livrée** (14/10/2026) : table `Parking` (migration `managed_parkings`, régimes `GRATUIT`, `ZONE_ROUGE`, `ZONE_VERTE`, `GARE`, `DUREE_LIMITEE` et `PARC_PAYANT` — ajouté pour Brunehaut, tarif propre), API `/parkings` (lecture publique des parkings placés, liste complète pour l'équipe, écriture ADMIN, journal d'administration) ; écran `/admin/parkings` (liste, filtre « À placer », formulaire, **placement par clic sur la carte** ou saisie des coordonnées ; Admin-test en lecture seule) ; **19 parkings initiaux** lus sur les documents de la Ville (plan 2023 : noms, places ; guide 2025 : zones et bornes, qui l'emportent en cas d'écart — ex. square des États-Unis passé de zone rouge à zone verte), à placer sur la carte ; repères par régime (lettre + couleur, éclair pour la recharge), infobulles complètes, **légende et tarifs 2025** sous la carte (« tarifs indicatifs ») ; extraction OpenStreetMap retirée de `public/data` (script gardé) ; mentions légales mises à jour.
>
> **Complément S5R2-05** (20/10/2026, recette) : **plusieurs emplacements par parking** (le stade : plusieurs aires) et **des traits le long des rues** (places en voirie, zone rouge) — colonne `geometry` GeoJSON (points et traits), migration `parking_locations` qui reprend les points déjà placés ; outils « Ajouter des points » / « Tracer un trait » dans l'écran d'administration, traits de la couleur du régime sur la carte publique.
>
> **S5R-13 livrée** (21/10/2026) : audit complété (document `21`, § 8) avec le **NIST SP 800-63B-4** (version finale du 31/07/2025) — stockage, saisie, jetons conformes ; **4 écarts** sur les mots de passe des citoyens (15 caractères minimum, plus de règles de composition, liste de blocage, limite d'échecs par compte), le projet ayant suivi la CNIL ; la 2FA par email n'est pas reconnue par le NIST — et le **CSF 2.0** (six fonctions ; à prévoir : procédure de violation de données, essai de restauration) ; évaluation des mots de passe divulgués (liste locale recommandée plutôt que le service *Pwned Passwords*) ; **proposition S5R-13b** (1 j, à décider). Procédure de mise à jour (document `32`) et script `client/scripts/update-iris.mjs` : contours IGN rechargés, Saint-Vincent redécoupé automatiquement (`splitWithShape`), écarts de surface affichés.
>
> **Mise à jour v1.15** (05/11/2026) : ajout de **S5R-13b** (proposée par l'audit S5R-13, décidée par Nath le 05/11 : « maintenant, avant S5R2-07 »), 1 jour : les issues suivantes glissent d'un jour — **mise en ligne à J112**.
>
> **S5R-13b livrée** (05/11/2026) : `lib/passwordPolicy.js` — 15 à 128 caractères comptés en caractères Unicode après normalisation NFC, **aucune règle de composition** ; refus motivé des mots de passe courants (liste locale de 5 521 mots de passe de 15 caractères et plus, tirés de SecLists — licence MIT —, régénérée par `scripts/build-password-blocklist.mjs`), des suites de touches et répétitions, du nom du site et de la phrase d'exemple affichée, et de l'adresse email ou du pseudo ; inscription, changement et réinitialisation (un refus ne consomme plus le lien reçu) ; anciens comptes inchangés et toujours accessibles. **10 essais par heure et par compte** (`services/loginThrottle.js`, table `LoginThrottle`, migration `password_policy` : empreinte HMAC de l'adresse ; adresses inconnues comptées pareil) — 429 `ACCOUNT_THROTTLED`, email d'alerte sans lien, déblocage par « Mot de passe oublié », purge de nuit. **Rappel annuel** pour l'équipe (`passwordChangedAt`, `passwordRenewalDue`, bandeau `PasswordRenewalBanner`). Client : jauge fondée sur la longueur, astuce de la phrase de passe, attributs `pattern` retirés. Document 21 § 8.5, registre (fiche 1), politique de confidentialité.
>
> **S5R2-07 livrée** (18/11/2026) : relais `POST /api/v1/tts` (`services/azureSpeech.js` : clé côté serveur, SSML échappé, région France Central, cache mémoire, garde-fou mensuel de 450 000 caractères, texte jamais journalisé ; `GET /api/v1/tts` indique si les voix naturelles sont disponibles ; 40 lectures par minute et par IP ; 600 caractères au plus ; erreur attendue `503 TTS_UNAVAILABLE`). Client : `utils/hoverReading.js` ne lit que ce qui porte du texte (unités : liens, boutons, titres, cellules ; sinon texte propre, phrase entière ; texte alternatif des images), jamais un champ, `data-no-read`, `aria-hidden`, ni les pages de compte et d'administration ; `services/speechReader.js` : voix Azure (MP3) ou voix de l'appareil (les plus naturelles en premier), repli automatique avec message et pause d'Azure 5 minutes, réponse tardive ignorée ; module d'accessibilité : choix de la voix, vitesse (lente, normale, rapide, gardées dans `senlis:lecture`), **Pause / Reprendre / Arrêter** (« Arrêter » désactive la lecture au survol). Registre (fiche 5, sous-traitant Microsoft), politique de confidentialité, document 33 (procédure Azure). **À faire par Nath** : créer la ressource F0 et mettre la clé dans `api/.env` (document 33, § 2–3).
>
> **S5R2-09 livrée** (23/11/2026) : « dernier rappel » 7 jours avant la suppression d'un compte inactif (`sendFinalInactivityWarnings`, `User.inactivityFinalWarnedAt`, migration `inactivity_second_email`), en plus de l'avertissement à 30 jours ; suppression seulement après les deux emails effectivement envoyés et au moins 7 jours après le second ; connexion = les deux oubliés ; registre (fiche 1), politique de confidentialité, offre mairie (F3 ✅). Aussi le 20–23/11 : correctifs de recette de S5R2-07 (barre de lecture, pause qui tient sous Linux, rubrique « Répondre à la voix ») et option Mistral Voxtral proposée (cahier des charges § 3.2, document 30 C3b).
>
> **S5R2-10 livrée** (23/11/2026) : `pages/NotFound.jsx` — forêt de sapins en SVG (décorative), cerf **perplexe** (`Mascot mood="perplexe"`), bulle de la charte (« Oups, je me suis perdu dans la forêt… »), adresse demandée rappelée, panneau indicateur (accueil, propositions, enquêtes, carte), `robots: noindex` pendant l'affichage ; vérifiée sur ordinateur et téléphone. Reste du palier 3 (S7-05) : offre mairie, H1.
>
> **S5-24 — partie 1 livrée** (02/12/2026) : en-têtes de sécurité du site dans `client/Caddyfile` (**HSTS**, **CSP**, `nosniff`, `Referrer-Policy`, `Permissions-Policy`, `X-Frame-Options`, COOP), redirection HTTP → HTTPS ; vérifiés avec Caddy 2.10 et Chrome sans écran sur 25 pages → une **vraie violation** trouvée (balises style en ligne de trois pages d'administration, déplacées dans `_admin-pages.scss`) puis 0 ; garde-fou `csp.test.js`. Emails : STARTTLS obligatoire en production. Chargement anticipé (preconnect API ; le préchargement des polices, téléchargées deux fois par Firefox, a été retiré le même jour). Avertissements au démarrage (variable mal orthographiée, Cellar sans sauvegarde activée). Données au repos : inventaire (document 21 § 7 ter) ; disque chiffré seulement sur plan dédié. Branche `chore/encryption-transit-rest`. **Partie 2** (02/12, `chore/db-tls`) : diagnostic → la base accepte TLS 1.3, certificat non public → `DATABASE_SSL=require` (API et sauvegarde), mode `verify` prêt. Correctifs de recette le même jour : test de brouillon instable en CI (comparaison par contenu), erreurs 500 du plan DEV limité à 5 connexions (`DATABASE_POOL_MAX=2`), polices préchargées en double sous Firefox (préchargement retiré). Vérifications en ligne faites le 02/12 (en-têtes, liaison API ↔ base en TLS 1.3) : **✅ S5-24 terminée**.
>
> **S5-23 — code livré** (01/12/2026), **Cellar à créer dans la console** (document `34` § 6 bis). Chaque nuit à 2 h 47 UTC, **avant** la purge : `pg_dump` (format custom) + archive des images, **chiffrés** (AES-256-GCM, clé tirée de `BACKUP_PASSPHRASE` par scrypt), envoyés vers un **Cellar** (stockage S3 séparé de la base), **30 jours** mais jamais moins des 7 dernières copies, rien d'effacé si l'envoi du jour échoue. Configuration vérifiée au démarrage de l'API. Restauration outillée (`npm run backup -- --list / --download / --decrypt`) et décrite pas à pas, avec un **essai tous les 3 mois**. Testé de bout en bout avec le vrai `pg_dump`. Branche `chore/db-backups`. **Recette du 01/12** : première sauvegarde refusée (« permission denied for table pg_database ») — la production est sur le plan **DEV** de Clever Cloud, qui interdit cette table et ne fait **aucune** sauvegarde ; base copiée désormais en SQL compressé (`fix/backup-dev-plan`). Passage à un plan dédié à décider avant S5-25. **02/12** : tables de configuration des extensions exclues (PostGIS) ; **essai de restauration réussi** ; sauvegarde nocturne restée inactive une nuit (variable `SENLIS_BACKUP_CRO` mal orthographiée), corrigée — reste à constater la sauvegarde de la nuit du 02 au 03/12 pour passer S5-23 à ✅.
>
> **S5-22 — terminée** (en ligne le 30/11/2026 : https://senlis-participatif.fr, `www` et `api` en HTTPS, Lighthouse mobile 96 / ordinateur 99 ; journal de la purge nocturne à relire le 02/12). Code livré le 25/11/2026, consoles : document `34`. Déploiement Clever Cloud depuis la **racine** du monorepo (`CC_NODE_BUILD_TOOL=npm-ci` : fichier verrou et `overrides` respectés) ; migrations avant chaque démarrage (`CC_PRE_RUN_HOOK`, script `migrate:deploy`) ; site servi par **Caddy** (`client/Caddyfile` testé : retour vers `index.html`, `/assets/` gardés un an mais 404 réel si absent, erreurs jamais en cache, `www` → sans `www`, compression) ; images dans un **FS Bucket** (le disque d'une application est effacé à chaque déploiement) ; **purge RGPD nocturne** (`clevercloud/cron.json`, réservée à l'API) ; base lue en `DATABASE_URL` ou `POSTGRESQL_ADDON_URI` ; **Node 24** partout (`engines`, CI, Docker) ; générateur de secrets `npm run secrets`. Protection de `main` et `dev` par défaut : réglages GitHub décrits au document 34 § 1.
>
> **S5R2-08 livrée** (23–24/11/2026) — **partie 3** : code mort (`knip` : aucun fichier inutilisé, 2 fonctions mortes retirées) et doublons (`jscpd` : 0,79 %, fiche du compte unifiée en liste blanche `toPublicUser`) ; **revue OWASP Top 10:2025** des dix risques (404 JSON, audit CI bloquant dès « élevé », `JWT_SECRET` ≥ 32 caractères en production, CI en lecture seule, perte de connexion à la base journalisée, faux PNG → 400, arrêt propre) ; **Lighthouse** mobile : accueil 76 → 92 (carte chargée à l'approche), décalages de mise en page ramenés à 0 (Propositions, Carte), accessibilité 100 partout (ordre des titres) ; SEO 91 en attente du `robots.txt` (S5-26). **Parties 1 et 2** : **partie 1**, hook commun `useApiQuery` / `usePagedApiQuery` (14 pages et composants, BACKLOG-03), règle `react-hooks/set-state-in-effect` repassée en **erreur**, erreur de vote enfin affichée, tests de la page d'une proposition ; **partie 2**, dépendances à jour et **`npm audit` à 0** (Zod 4 avec messages en français — `api/src/lib/zod.js` —, `effect` corrigé par `overrides`, ESLint 10 sans `eslint-plugin-react`, express-rate-limit 8, Vitest 5 en `vmThreads` : tests du client ≈ 4 fois plus rapides) ; Node 24.15+ requis en développement (jsdom 31). **Correctifs de recette** du 23–24/11 : filtre des profils replié une fois appliqué, confirmation avant de changer un vote, réponses « Nombre » entières, profil rafraîchi après un questionnaire et réponse modifiée gardée au retour en arrière. Rapport complet : document `31`. Branches : `refactor/data-loading-hook`, `chore/deps-upgrade`, `fix/nombre-entier`, `refactor/audit-part3`.
>
> **Légende** : ✅ livré (mergé sur `dev`) · 🔶 partiellement livré · sans marque = à faire.
>
> **Gabarit d'issue** (à enregistrer comme template GitHub) : *Contexte* (lien cahier des charges) · *Critères d'acceptation* (cases à cocher) · *Definition of Done rappelée*.

---

## 🏗️ Sprint 0 — Fondations *(Semaine 1 · J1–J5)*

| ID | Issue | Labels | Branche | Estim. | Jours |
|---|---|---|---|:--:|:--:|
| S0-01 | `chore(repo): initialiser le monorepo (ESLint, Prettier, .env.example) + READMEs` ✅ | `lot:1` `type:infra` `zone:ci` | `chore/init-monorepo` | 1 j | J1 |
| S0-02 | `chore(infra): docker-compose (api + PostgreSQL)` ✅ | `lot:1` `type:infra` `zone:bdd` | `chore/docker-compose` | 0,5 j | J2 |
| S0-03 | `feat(api): schéma Prisma v1.1 + migration initiale + GET /api/v1/health` ✅ | `lot:1` `type:feature` `zone:api` `zone:bdd` | `feat/prisma-init-health` | 1 j | J2–J3 |
| S0-04 | `chore(ci): pipeline GitHub Actions (lint+tests) + déploiement Railway` ✅ *(CI livrée ; déploiement Railway abandonné → remplacé par Clever Cloud en S5-22)* | `lot:1` `type:infra` `zone:ci` `prio:haute` | `chore/ci-cd-railway` | 1 j | J3–J4 |
| S0-05 | `spike(client): prototype Leaflet — marqueur, polygone GeoJSON, couche IRIS` ✅ | `lot:1` `spike` `zone:client` `prio:haute` | `spike/leaflet-proto` | 1 j | J4 |
| **S0-06** | **`feat(client): joy layer — palette étendue, sections colorées, séparateurs ondulés, Mascot SVG statique`** ✅ | **`lot:1` `type:design` `zone:client` `joy:palier-1`** | **`feat/joy-layer-base`** | **0,5 j** | **J5** |

🎯 *Fin de sprint : une URL publique répond, la carte est dérisquée, le joy layer est posé.*

## 🔐 Sprint 1 — Auth & emails transactionnels *(Semaines 2–3 · J6–J15)*

| ID | Issue | Labels | Branche | Estim. | Jours |
|---|---|---|---|:--:|:--:|
| S1-01 | `feat(api): inscription — Zod + Argon2 + jeton VERIFY_EMAIL` ✅ | `lot:1` `type:feature` `zone:api` `prio:haute` | `feat/auth-register` | 1,5 j | J6–J7 |
| S1-02 | `feat(api): service email Nodemailer (Mailtrap) + gabarits HTML` ✅ | `lot:1` `type:feature` `zone:api` | `feat/email-service` | 1 j | J7–J8 |
| S1-03 | `feat(api): vérification d'email — jeton hashé, usage unique, expiration` ✅ | `lot:1` `type:feature` `zone:api` | `feat/auth-verify-email` | 1 j | J8–J9 |
| S1-04 | `feat(api): connexion JWT + middleware auth + rate limiting des routes auth` ✅ | `lot:1` `type:feature` `zone:api` `prio:haute` | `feat/auth-login-jwt` | 1,5 j | J9–J10 |
| S1-05 | `feat(api): mot de passe oublié / réinitialisation (jeton RESET_PASSWORD)` ✅ | `lot:1` `type:feature` `zone:api` | `feat/auth-reset-password` | 1 j | J11 |
| S1-06 | `feat(api): profil /auth/me — consultation, édition, changement de mot de passe` ✅ | `lot:1` `type:feature` `zone:api` | `feat/auth-me` | 1 j | J12 |
| S1-07 | `feat(client): pages auth (inscription, connexion, vérification, reset) + useAuth` ✅ | `lot:1` `type:feature` `zone:client` | `feat/client-auth-pages` | 2 j | J13–J14 |
| S1-08 | `test(api): parcours d'intégration register → verify → login → me` ✅ | `lot:1` `type:test` `zone:api` | `test/auth-flow` | 0,5 j | J15 |
| **S1-09** | **`feat(client): page Accueil hero joyeux — mascotte statique + bulles, stat pills, CTA doré, ton éditorial chaleureux`** ✅ | **`lot:1` `type:design` `zone:client` `joy:palier-1`** | **`feat/hero-joyeux`** | **0,5 j** | **J15** |

🎯 *Fin de sprint : on peut créer un compte vérifié et se connecter, les emails arrivent dans Mailtrap. L'accueil est joyeux.*

## 🗳️ Sprint 2 — Propositions & votes *(Semaines 4–5 · J16–J25)*

| ID | Issue | Labels | Branche | Estim. | Jours |
|---|---|---|---|:--:|:--:|
| S2-01 | `feat(api): CRUD propositions admin + middleware isAdmin + liste/détail publics` ✅ | `lot:1` `type:feature` `zone:api` | `feat/proposals-crud` | 2,5 j | J16–J18 |
| S2-02 | `feat(api): vote — upsert, retrait, agrégats par camp` ✅ | `lot:1` `type:feature` `zone:api` `prio:haute` | `feat/proposal-vote` | 1,5 j | J18–J19 |
| S2-03 | `feat(client): liste des propositions (filtres statut, tri par votes)` ✅ | `lot:1` `type:feature` `zone:client` | `feat/client-proposals-list` | 1,5 j | J20–J21 |
| S2-04 | `feat(client): page détail — jauge de vote + boutons accessibles (48px, aria-pressed)` ✅ | `lot:1` `type:feature` `zone:client` | `feat/client-proposal-detail` | 2 j | J21–J23 |
| S2-05 | `feat(client): admin propositions (formulaires de création/édition/statut)` ✅ | `lot:1` `type:feature` `zone:client` | `feat/client-admin-proposals` | 1,5 j | J23–J24 |
| S2-06 | `test(api): invariants du vote — unicité, changement d'avis, 401/403` ✅ | `lot:1` `type:test` `zone:api` | `test/votes` | 1 j | J25 |

🎯 *Fin de sprint : on publie une proposition et on vote dessus, de bout en bout.*

## 🗺️ Sprint 3 — La carte *(Semaine 6 · J26–J30)*

| ID | Issue | Labels | Branche | Estim. | Jours |
|---|---|---|---|:--:|:--:|
| S3-01 | `feat(client): composant MapView (react-leaflet, import dynamique lazy)` ✅ | `lot:1` `type:feature` `zone:client` | `feat/map-view` | 1 j | J26 |
| S3-02 | `feat(client): marqueurs + périmètres GeoJSON (accueil, détail proposition)` ✅ | `lot:1` `type:feature` `zone:client` | `feat/map-proposals` | 1 j | J27 |
| S3-03 | `feat(client): couche IRIS (GeoJSON statique) + parkings de report` ✅ | `lot:1` `type:feature` `zone:client` | `feat/map-iris` | 1 j | J28 |
| S3-04 | `feat(api+client): saisie géo côté admin (lat/lng + import GeoJSON)` ✅ | `lot:1` `type:feature` `zone:api` `zone:client` | `feat/admin-geo-input` | 1,5 j | J29–J30 |
| S3-05 | `perf(client): lazy loading images + audit du poids de la carte` ✅ | `lot:1` `type:infra` `zone:client` | `perf/lazy-eco` | 0,5 j | J30 |

🎯 *Fin de sprint : la proposition piétonnisation s'affiche avec son périmètre sur la carte de Senlis.*

## 📊 Sprint 4 — Moteur d'enquêtes *(Semaines 7–8 · J31–J40)*

| ID | Issue | Labels | Branche | Estim. | Jours |
|---|---|---|---|:--:|:--:|
| S4-01 | `feat(api): CRUD enquêtes + questions/options imbriquées` ✅ | `lot:1` `type:feature` `zone:api` | `feat/surveys-crud` | 2 j | J31–J32 |
| S4-02 | `feat(api): soumission de réponse — validation Zod par type + transaction + 409` ✅ | `lot:1` `type:feature` `zone:api` `prio:haute` | `feat/survey-response` | 2 j | J33–J34 |
| S4-03 | `feat(api): agrégats (groupBy Prisma) + endpoint résultats` ✅ | `lot:1` `type:feature` `zone:api` | `feat/survey-results` | 1 j | J35 |
| S4-04 | `feat(client): constructeur de questionnaire (admin)` ✅ | `lot:1` `type:feature` `zone:client` | `feat/client-survey-builder` | 2 j | J36–J37 |
| S4-05 | `feat(client): parcours répondant (1 question/écran, progression) + page résultats` ✅ | `lot:1` `type:feature` `zone:client` | `feat/client-survey-form` | 2 j | J38–J39 |
| S4-06 | `test(api): moteur d'enquête — transaction tout-ou-rien, double réponse, agrégats` ✅ | `lot:1` `type:test` `zone:api` `prio:haute` | `test/survey-engine` | 1 j | J40 |

🎯 *Fin de sprint : l'enquête stationnement est constructible, remplissable, et ses résultats s'agrègent.*

## 🚀 Sprint 5 — RGPD, sécurité, accessibilité *(Semaines 9–10 · J41–J50)*

| ID | Issue | Labels | Branche | Estim. | Jours |
|---|---|---|---|:--:|:--:|
| S5-01 | `feat(api+client): effacement RGPD (cascade/SetNull) + pages légales + consentement + mention pixels de suivi (CNIL)` ✅ | `lot:1` `type:feature` `zone:api` `zone:client` `prio:haute` | `feat/rgpd-deletion-legal` | 1 j | J41 |
| **S5-02** | **`feat(api+client): mot de passe renforcé CNIL (12 car. min, maj/min/chiffre/spécial) + jauge de robustesse + resaisie`** ✅ | **`lot:1` `type:feature` `zone:api` `zone:client` `prio:haute`** | **`feat/password-policy`** | **0,5 j** | **J41** |
| **S5-03** | **`feat(api+client): double authentification (2FA) par email pour les comptes admin`** ✅ | **`lot:1` `type:feature` `zone:api` `zone:client` `prio:haute`** | **`feat/admin-2fa-email`** | **1,5 j** | **J42–J43** |
| **S5-04** | **`feat(client): widget d'accessibilité complet (profils, réglage lecteur d'écran, navigation clavier, grille de souris, contrastes, monochrome)`** ✅ | **`lot:1` `type:feature` `zone:client` `prio:haute`** | **`feat/a11y-widget`** | **2,5 j** | **J43–J45** |
| S5-05 | `chore(client): audit accessibilité (axe DevTools, parcours clavier) + correctifs — widget inclus` ✅ | `lot:1` `type:infra` `zone:client` `prio:haute` | `chore/a11y-audit` | 0,5 j | J46 |
| **S5-06** | **`feat(client): palier 2 — mascotte animée CSS (blink, ears, tail), MascotWidget guide-citoyen, confettis, toast, useScrollReveal, jauges animées, compteur enquête`** ✅ | **`lot:1` `type:design` `zone:client` `joy:palier-2` `prio:haute`** | **`feat/mascot-animations-widget`** | **1,5 j** | **J46–J47** |
| **S5-07** | **`chore(client): audit prefers-reduced-motion — vérifier neutralisation de toutes les animations`** ✅ | **`lot:1` `type:infra` `zone:client` `joy:palier-2`** | **`chore/reduced-motion-audit`** | **0,5 j** | **J47** |
| S5-08 | `chore: audit Lighthouse (perf / éco) + correctifs` ✅ | `lot:1` `type:infra` `zone:client` | `chore/lighthouse` | 0,5 j | J48 |
| S5-09 | `feat(api): seed de production — proposition piétonnisation + enquête stationnement réelles` ✅ | `lot:1` `type:feature` `zone:bdd` | `feat/seed-prod` | 0,5 j | J48 |
| S5-10 | `chore(infra): bascule SMTP Brevo (SPF/DKIM, pixel de suivi désactivé — conforme CNIL) + release v1.0.0 (tag) 🚀` ✅ | `lot:1` `type:infra` `zone:ci` `prio:haute` | `chore/brevo-release-v1` | 0,5 j | J49–J50 |

🎯 *Fin de sprint : le code est prêt et tagué v1.0.0 — pas encore réellement en ligne (voir Sprint 5ter).*

## 🔍 Sprint 5bis — Revue cahier des charges : ciblage et enquêtes *(Semaines 11–13 · J51–J64)*

> Trouvé en relisant le cahier des charges juste avant le déploiement (v1.4) : le moteur d'enquêtes livré au Sprint 4 ne vérifiait rien de la situation des répondants ni ne permettait de scinder une enquête par public — pourtant au cœur du premier cas d'usage (enquête stationnement, résidents/commerçants du centre historique). Traité **avant** la mise en ligne réelle (Sprint 5ter) : pas question de déployer et communiquer sur une enquête qui ne répond pas encore correctement à son propre cas d'usage. Découpé en tickets **indépendants et testables un par un**, précisément pour limiter le risque de régression sur un moteur déjà utilisé.

| ID | Issue | Labels | Branche | Estim. | Jours |
|---|---|---|---|:--:|:--:|
| **S5-11** | **`feat(api): schéma — situation citoyen, publication des résultats, branchement de questions`** ✅ | **`lot:1` `type:feature` `zone:bdd` `prio:haute`** | **`feat/schema-situation-branching`** | **0,5 j** | **J51** |
| **S5-12** | **`feat(api+client): situation déclarée du citoyen (inscription + Mon compte)`** ✅ | **`lot:1` `type:feature` `zone:api` `zone:client` `prio:haute`** | **`feat/citizen-situation`** | **1 j** | **J51–J52** |
| **S5-13** | **`feat(api+client): quartier précis en cascade pour "autre quartier" (6 quartiers IRIS)`** ✅ | **`lot:1` `type:feature` `zone:api` `zone:client`** | **`feat/quartier-cascade`** | **0,5 j** | **J53** |
| **S5-14** | **`feat(api+client): publication des résultats soumise à l'admin + vue détaillée`** ✅ | **`lot:1` `type:feature` `zone:api` `zone:client` `prio:haute`** | **`feat/survey-results-publish-stats`** | **1,5 j** | **J53–J54** |
| **S5-15** | **`feat(api+client): branchement conditionnel de questions dans le moteur d'enquête`** ✅ | **`lot:1` `type:feature` `zone:api` `zone:client` `prio:haute`** | **`feat/survey-branching-engine`** | **1,5 j** | **J55–J56** |
| **S5-16** | **`feat(client): interface de branchement dans le constructeur d'enquête`** ✅ | **`lot:1` `type:feature` `zone:client` `prio:haute`** | **`feat/survey-builder-branching-ui`** | **1,5 j** | **J56–J57** |
| **S5-17** | **`feat(api+client): enquête stationnement reconstruite en 4 parcours (habitant/patron/salarié/visiteur) + compteur "participants" réel + lien "Voir les enquêtes"`** ✅ | **`lot:1` `type:feature` `zone:bdd` `zone:api` `zone:client`** | **`feat/seed-prod-stationnement-v2`** | **1,5 j** | **J58–J59** |
| **S5-18** | **`feat(api+client): champ ville avec suggestions (API officielle geo.api.gouv.fr) pour les questions "quelle est cette ville ?"`** ✅ | **`lot:1` `type:feature` `zone:api` `zone:client`** | **`feat/survey-city-autocomplete`** | **1,5 j** | **J60–J61** |
| **S5-19** | **`feat(api+client): gestion simple des comptes — promouvoir/rétrograder un admin (sans la hiérarchie complète)`** ✅ | **`lot:1` `type:feature` `zone:api` `zone:client` `prio:haute`** | **`feat/simple-user-management`** | **1 j** | **J61–J62** |
| **S5-20** | **`feat(api+client): 2FA admin — mémoriser l'appareil de confiance pendant 1h`** ✅ | **`lot:1` `type:feature` `zone:api` `zone:client`** | **`feat/2fa-trusted-device`** | **0,5 j** | **J62** |
| **S5-21** | **`feat(api+client): résultats segmentés par profil de répondant + export impression/PDF (propositions et enquêtes)`** ✅ *(+ secret statistique : groupes de moins de 5 personnes masqués, réponses libres jamais détaillées par segment ni imprimées)* | **`lot:1` `type:feature` `zone:api` `zone:client`** | **`feat/results-segmented-export`** | **2 j** | **J62–J64** |

🎯 *Fin de sprint : l'enquête stationnement cible vraiment son public, ses résultats ne sont visibles que si l'admin les publie, et l'admin dispose d'une vue détaillée pour vérifier qui a réellement répondu.*

## 🛡️ Sprint 5 audit — Sécurité, RGPD, accessibilité avant mise en ligne *(Semaines 13–15 · J65–J71)*

> Issu de l'audit du 23/09/2026 (`21-audit-securite-rgpd-accessibilite.md`). Chaque issue cite sa référence (OWASP Top 10 2021, CNIL, ANSSI, RGAA 4.1). Ordre = gravité : ce qui ouvre une faille ou fausse des données d'abord, le confort réglementaire ensuite.

| ID | Issue | Labels | Branche | Estim. | Jours |
|---|---|---|---|:--:|:--:|
| **S5A-01** | **`fix(api): contrôle d'accès — rôle et existence du compte relus en base à chaque requête protégée + algorithme JWT épinglé (OWASP A01/A07)`** ✅ | **`lot:1` `type:bug` `zone:api` `prio:haute`** | **`fix/access-control-fresh-role`** | **0,5 j** | **J65** |
| **S5A-02** | **`fix(api): robustesse — P2002/P2025/Multer traduits en 409/404/400, profil travail enregistré à l'inscription, tests users réactivés (users.tests.js → users.test.js)`** ✅ | **`lot:1` `type:bug` `zone:api` `prio:haute`** | **`fix/api-error-mapping`** | **0,5 j** | **J65** |
| **S5A-03** | **`fix(client): polices auto-hébergées (fin des appels Google Fonts — CNIL) + retrait de nodemailer des dépendances client`** ✅ | **`lot:1` `type:bug` `zone:client` `prio:haute`** | **`fix/self-hosted-fonts`** | **0,5 j** | **J66** |
| **S5A-04** | **`docs(client): politique de confidentialité et mentions légales exactes (bases légales, destinataires, durées, droits, CNIL) + registre des traitements`** ✅ | **`lot:1` `type:docs` `zone:client` `prio:haute`** | **`docs/legal-pages-accuracy`** | **1 j** | **J66–J67** |
| **S5A-05** | **`feat(api+client): droits RGPD — export de mes données (accès/portabilité) + purge des comptes inactifs et des jetons expirés`** ✅ | **`lot:1` `type:feature` `zone:api` `zone:client`** | **`feat/gdpr-export-purge`** | **1 j** | **J67–J68** |
| **S5A-06** | **`feat(api+client): durcissement auth — essais 2FA limités, mot de passe exigé pour changer d'email ou supprimer son compte, révocation des sessions après changement de mot de passe, journal des actions admin (ANSSI/CNIL)`** ✅ | **`lot:1` `type:feature` `zone:api` `zone:client` `zone:bdd` `prio:haute`** | **`feat/auth-hardening`** | **1,5 j** | **J68–J69** |
| **S5A-07** | **`fix(client): RGAA — titre unique par page, erreurs reliées aux champs, annonce des changements de page, déclaration d'accessibilité + plan du site`** ✅ | **`lot:1` `type:bug` `zone:client` `prio:haute`** | **`fix/rgaa-conformity`** | **1,5 j** | **J70–J71** |
| **S5A-08** | **`chore(infra): préparation prod — trust proxy, URL absolue des images + CORP same-site, tuiles OSM, docker-compose/Dockerfile corrigés, npm audit en CI, ESLint client étendu aux .jsx, redirection après connexion refusant « // »`** ✅ | **`lot:1` `type:infra` `zone:ci` `prio:haute`** | **`chore/prod-readiness`** | **0,5 j** | **J71** |

🎯 *Fin de sprint : plus aucun point 🔴 de l'audit ouvert — le site peut être mis en ligne sans exposer ni ses visiteurs ni sa future relation avec la mairie.*

## 🧪 Sprint 5 recette — Retours de tests avant mise en ligne *(Semaines 15–17 · J72–J85)*

> Issu de la recette du 30/09/2026 (`23-retours-recette-2026-09-30.md`) : chaque issue reprend un ou plusieurs retours, le document donne le détail et les réponses aux questions posées. Ordre = ordre de traitement : d'abord ce qui bloque un citoyen, ensuite l'enquête, puis les outils d'administration.

| ID | Issue | Labels | Branche | Estim. | Jours |
|---|---|---|---|:--:|:--:|
| **S5R-01** | **`fix(api+client): vérification d'email fiable — un seul envoi du jeton, jeton déjà consommé par un compte vérifié = succès, renvoi de l'email de vérification, saisie de l'inscription conservée`** ✅ | **`lot:1` `type:bug` `zone:api` `zone:client` `prio:haute`** | **`fix/email-verification-flow`** | **1 j** | **J72** |
| **S5R-02** | **`fix(client): formulaires d'authentification — erreur sous chaque champ dès la sortie du champ, format d'email + suggestion de faute de frappe, œil à la connexion, quartier et rôle obligatoires si « je travaille à Senlis »`** ✅ | **`lot:1` `type:bug` `zone:client` `prio:haute`** | **`fix/auth-forms-inline-errors`** | **1 j** | **J73** |
| **S5R-03** | **`fix(client): module d'accessibilité — panneau défilant et bouton Fermer toujours atteignable, interlignage sur 3 niveaux + espacements lettres/mots/paragraphes (WCAG 1.4.12)`** ✅ | **`lot:1` `type:bug` `zone:client` `prio:haute`** | **`fix/a11y-widget-spacing`** | **0,5 j** | **J74** |
| **S5R-02b** | **`feat(api): vérification DNS du domaine de l'email — MX puis A/AAAA (« MX implicite »), « null MX » refusé, délai 2 s, tolérance aux pannes DNS (dans le doute, on accepte) — à l'inscription, au changement d'email et au renvoi du lien`** ✅ | **`lot:1` `type:feature` `zone:api`** | **`feat/email-domain-dns-check`** | **0,5 j** | **J74** |
| **S5R-04** | **`fix(client): accueil fidèle à la maquette — un seul cerf, guide « Cerf-tifié utile » avec questions fréquentes`** ✅ | **`lot:1` `type:design` `zone:client`** | **`fix/home-mascot-guide`** | **1 j** | **J75** |
| **S5R-05** | **`feat(api+bdd+client): moteur d'enquête v2 — total de questions adapté au parcours, conditions multiples (OU), fin anticipée, bornes min/max d'un nombre, nombre de choix max lié à une réponse, profil « travaille à Senlis » explicite`** ✅ | **`lot:1` `type:feature` `zone:api` `zone:bdd` `zone:client` `prio:haute`** | **`feat/survey-engine-v2`** | **2 j** | **J76–J77** |
| **S5R-05b** | **`fix(api+client): limiteur des routes d'authentification — réponse JSON lisible (et non « erreur réseau »), seuls les échecs comptent, limite large en développement`** ✅ *(constaté pendant la recette de S5R-05)* | **`lot:1` `type:bug` `zone:api` `zone:client`** | **`fix/auth-rate-limit-json`** | **—** | **J77** |
| **S5R-06** | **`feat(data+client): enquête stationnement v3 — parcours par profil, questions clés obligatoires, « Autre → laquelle ? », questions propres au centre historique, visiteurs venant en centre-ville ; page de présentation sans le « 34 questions » trompeur (nombre selon le profil)`** ✅ | **`lot:1` `type:feature` `zone:bdd`** | **`feat/parking-survey-v3`** | **1 j** | **J78** |
| **S5R-07** | **`feat(api+bdd+client): public visé d'une enquête par critères de profil (résidence, quartier, travail, rôle, hors Senlis)`** ✅ | **`lot:1` `type:feature` `zone:api` `zone:bdd` `zone:client`** | **`feat/survey-audience-profiles`** | **1 j** | **J79** |
| **S5R-08** | **`feat(api+client): résultats d'enquête lisibles — filtre par public puis par question, graphiques, export CSV et JSON (secret statistique conservé)`** ✅ | **`lot:1` `type:feature` `zone:api` `zone:client` `prio:haute`** | **`feat/survey-results-charts-export`** | **2 j** | **J80–J81** |
| **S5R-09** | **`feat(client): création d'enquête simplifiée — aides sous chaque champ, exemples, modèle prêt à l'emploi, dupliquer une question`** ✅ | **`lot:1` `type:feature` `zone:client`** | **`feat/survey-builder-help`** | **1 j** | **J82** |
| **S5R-10** | **`feat(api+bdd+client): zone d'une proposition — toute la ville ou quartiers IRIS ; coordonnées et GeoJSON sous « Avancé » ; aides de saisie`** ✅ | **`lot:1` `type:feature` `zone:api` `zone:bdd` `zone:client`** | **`feat/proposal-zone-quartiers`** | **1 j** | **J83** |
| **S5R-11** | **`feat(client): carte « Explorer » — propositions ET enquêtes ouvertes par quartier, emplacements réels des parkings (extraction figée)`** ✅ | **`lot:1` `type:feature` `zone:client`** | **`feat/explore-map-quartiers`** | **1,5 j** | **J84–J85** |
| **S5R-12** | **`fix(client): navigation admin — bouton « Voir » dans les listes admin, pages publiques Propositions/Enquêtes retirées du menu admin ; bandeau « Aperçu d'un brouillon » ; police du site pour les champs et boutons (`font: inherit`)`** ✅ | **`lot:1` `type:bug` `zone:client`** | **`fix/admin-navigation`** | **0,5 j** | **J85** |

🎯 *Fin de sprint : un premier citoyen s'inscrit, vérifie son adresse et répond à l'enquête stationnement sans accroc ; l'administratrice lit et exporte des résultats clairs.*

> S5R-13 (audit NIST + procédure de mise à jour des contours) est **reportée** dans le Sprint 5 recette 2 : la procédure doit couvrir aussi les quartiers du plan municipal (S5R2-06).

## 🧪 Sprint 5 recette 2 — Deuxième recette avant mise en ligne *(Semaines 18–21 · J86–J106)*

> Issu de la recette du 08/10/2026 et des décisions du 09/10 (`29-retours-recette-2026-10-08.md`, § 8). Ordre = ordre de traitement : les quartiers (S5R2-06) passent avant l'enquête v3.1 (S5R2-03), qui en dépend. S5R2-09 et S5R2-10 ont été **validées** le 09/10. S5R2-11 (rôle « Admin-test ») est ajoutée le 09/10 : elle s'appuie sur le mode test (S5R2-01), d'où sa place juste après. S5R2-12 (modèles en premier) est ajoutée le même jour, oubli de la recette du 08/10.

| ID | Issue | Labels | Branche | Estim. | Jours |
|---|---|---|---|:--:|:--:|
| **S5R2-01** | **`feat(api+client): mode test de l'admin — « Tester l'enquête », validation complète par l'API sans rien enregistrer (ni réponse, ni profil), parcours récapitulé, tests illimités ; vraie réponse d'un admin refusée`** ✅ | **`lot:1` `type:feature` `zone:api` `zone:client`** | **`feat/admin-survey-test-mode`** | **1 j** | **J86** |
| **S5R2-11** | **`feat(api+bdd+client): rôle « Admin-test » (EDITOR) pour la mairie ou un partenaire — accès à l'administration limité aux BROUILLONS : créer, modifier, supprimer et tester (mode test) propositions et enquêtes ; jamais publier, clôturer, voir les réponses réelles, gérer les comptes ; 2FA comme un admin ; actions journalisées ; promotion depuis « Comptes »`** ✅ | **`lot:1` `type:feature` `zone:api` `zone:bdd` `zone:client` `prio:haute`** | **`feat/editor-role`** | **1,5 j** | **J87–J88** |
| **S5R2-12** | **`feat(client): modèles en premier — « Partir d'un modèle » placé en tête du formulaire d'enquête (avant le titre), et modèles de proposition (aménagement de l'espace public, mobilité et stationnement, végétalisation, animation ou événement) en tête du formulaire de proposition : titre, accroche et argumentaire structuré (contexte, ce qui changerait, pour qui, questions ouvertes) préremplis`** ✅ | **`lot:1` `type:feature` `zone:client`** | **`feat/templates-first`** | **1 j** | **J89** |
| **S5R2-13** | **`feat(client): sauvegarde automatique des saisies en cours — l'enquête ou la proposition en cours de création ou de modification (admin, Admin-test) et les réponses déjà données à une enquête (citoyen, retour en arrière conservé) sont gardées dans le navigateur ; « Reprendre » ou « Repartir de zéro » au retour ; effacées après l'envoi, à la déconnexion et au bout de 7 jours ; jamais en mode test ; politique de confidentialité et registre mis à jour`** ✅ | **`lot:1` `type:feature` `zone:client` `rgpd`** | **`feat/autosave-drafts`** | **1 j** | **J90** |
| **S5R2-02** | **`feat(api+bdd+client): options conditionnelles — une option n'apparaît que si l'une de certaines réponses précédentes a été choisie (OU) ; API, moteur navigateur, constructeur`** ✅ | **`lot:1` `type:feature` `zone:api` `zone:bdd` `zone:client`** | **`feat/conditional-options`** | **1,5 j** | **J91–J92** |
| **S5R2-06** | **`feat(api+bdd+client): le centre en deux quartiers — « Centre historique » (ex-Centre-Sud du plan 2018) et « Quartier Saint-Vincent » (ex-Centre-Est – Saint-Vincent) ; contours tracés avec un outil admin d'après le plan municipal ; couleurs et autres quartiers inchangés`** ✅ | **`lot:1` `type:feature` `zone:api` `zone:bdd` `zone:client`** | **`feat/centre-saint-vincent`** | **2 j** | **J92–J94** |
| **S5R2-03** | **`feat(data): enquête stationnement v3.1 — relecture complète pour la présentation à la mairie ; EDPM, activités en 6 familles + « Autre » → « Laquelle ? » facultative, « voitures ou motos », bus régional pour les résidents d'une autre ville (option conditionnelle), Saint-Vincent hors du périmètre ; seed --remplacer (dev)`** ✅ | **`lot:1` `type:feature` `zone:api`** | **`feat/parking-survey-v3-1`** | **1 j** | **J94–J95** |
| **S5R2-04** | **`feat(client): résultats d'enquête avec Chart.js (barres, secteurs) — chargé seulement sur la page des résultats, nombres en texte conservés à côté (accessibilité)`** ✅ | **`lot:1` `type:feature` `zone:client`** | **`feat/results-chartjs`** | **1 j** | **J95–J96** |
| **S5R2-05** | **`feat(api+bdd+client): parkings gérés par l'administration — table Parking (nom, places, régime : gratuit / zone rouge / zone verte / gare / durée limitée, recharge existante ou en projet, PMR), écran admin avec placement sur la carte ; données initiales croisant le plan 2023 (noms, places) et le guide Indigo 2025 (zones, tarifs) ; légende des tarifs 2025 ; couche OpenStreetMap retirée`** ✅ | **`lot:1` `type:feature` `zone:api` `zone:bdd` `zone:client`** | **`feat/managed-parkings`** | **3 j** | **J96–J99** |
| **S5R-13** | **`docs: audit complété NIST (SP 800-63B, CSF 2.0) + procédure de mise à jour des quartiers et des parkings`** *(reportée de S5R)* ✅ | **`lot:1` `type:docs`** | **`docs/nist-iris-procedure`** | **0,5 j** | **J99** |
| **S5R-13b** | **`feat(api+bdd+client): politique des mots de passe CNIL + NIST combinée — 15 caractères minimum sans règle de composition, liste de blocage locale (mots de passe courants, suites, nom du site, email ou pseudo), longueur Unicode et NFC, 10 essais par heure et par compte avec alerte email au titulaire, rappel annuel de changement pour l'équipe ; comptes existants inchangés`** ✅ | **`lot:1` `type:feature` `zone:api` `zone:bdd` `zone:client` `securite` `rgpd`** | **`feat/password-policy`** | **1 j** | **J100** |
| **S5R2-07** | **`feat(api+client): lecture au survol avec les voix neuronales Azure AI Speech (offre gratuite F0) via un relais de l'API (clé jamais exposée, cache, limite) — seulement les éléments porteurs de texte, jamais les pages de compte ni les champs saisis ; Pause / Reprendre / Arrêter ; repli sur les voix du navigateur si le quota est atteint ; sous-traitant déclaré (registre, politique de confidentialité)`** ✅ | **`lot:1` `type:feature` `zone:api` `zone:client` `a11y` `rgpd`** | **`feat/hover-reading-azure`** | **2 j** | **J101–J102** |
| **S5R2-09** | **`feat(api): second email avant la suppression d'un compte inactif (ex-L3-07)`** ✅ | **`lot:1` `type:feature` `zone:api` `rgpd`** | **`feat/inactivity-second-email`** | **0,5 j** | **J103** |
| **S5R2-10** | **`feat(client): page 404 avec la mascotte « perdue dans la forêt » (extrait de S7-05)`** ✅ | **`lot:1` `type:design` `zone:client`** | **`feat/404-mascot`** | **0,5 j** | **J103** |
| **S5R2-08** | **`refactor: audit complet du code avant mise en ligne — hook commun de chargement (BACKLOG-03, règle set-state-in-effect repassée en error), code mort, doublons, dépendances, performance (Lighthouse), relecture sécurité des routes récentes ; rapport 31`** ✅ | **`lot:1` `type:refactor` `prio:haute`** | **`refactor/data-loading-hook`, `chore/deps-upgrade`, `fix/nombre-entier`, `refactor/audit-part3`** | **3 j** | **J104–J106** |

🎯 *Fin de sprint : l'administratrice teste ses enquêtes sans fausser les résultats, la mairie peut préparer des brouillons sans pouvoir rien publier et tient à jour les parkings elle-même ; la carte distingue le Centre historique du quartier Saint-Vincent ; la lecture au survol a une vraie voix ; le code est relu de bout en bout avant d'être exploité.*

## 🌍 Sprint 5ter — Mise en ligne réelle *(Semaines 22–23 · J107–J112)*

| ID | Issue | Labels | Branche | Estim. | Jours |
|---|---|---|---|:--:|:--:|
| **S5-22** | **`chore(infra): nom de domaine + déploiement chez un hébergeur souverain (Clever Cloud, France) — OVH pour le domaine ; protection de la branche main (PR depuis dev, CI verte), dev comme branche par défaut ; secrets régénérés (ADMIN_PASSWORD, JWT_SECRET, SMTP)`** ✅ *(en ligne le 30/11 ; document 34)* | **`lot:1` `type:infra` `zone:ci` `prio:haute`** | **`chore/domain-hosting`** | **1 j** | **J107** |
| **S5-23** | **`chore(infra): sauvegarde automatisée quotidienne de PostgreSQL (cron), stockage isolé, rétention 30 jours`** 🟡 *(code livré ; Cellar : document 34 § 6 bis)* | **`lot:1` `type:infra` `zone:bdd` `prio:haute`** | **`chore/db-backups`** | **1 j** | **J108** |
| **S5-24** | **`chore(infra): chiffrement des flux (TLS partout, HSTS, CSP sur le site statique) + chiffrement des données sensibles au repos`** ✅ *(02/12)* | **`lot:1` `type:infra` `zone:ci` `prio:haute`** | **`chore/encryption-transit-rest`** | **0,5 j** | **J109** |
| **S5-26** | **`feat(api+client): référencement technique — robots.txt, sitemap.xml généré par l'API, title et meta description par page, Open Graph (aperçus de partage), Schema.org, Lighthouse SEO ≥ 90`** | **`lot:1` `type:feature` `zone:api` `zone:client` `seo`** | **`feat/seo-technical`** | **1,5 j** | **J109–J110** |
| **S5-27** | **`chore: visibilité — Google Search Console (validation DNS OVH, sitemap), Bing Webmaster Tools, liens depuis le site de la mairie et les annuaires locaux`** | **`lot:1` `type:infra` `seo`** | **`chore/search-consoles`** | **0,5 j** | **J111** |
| **S5-25** | **`chore: communication de lancement — QR codes commerçants, réseaux locaux, approche des élus (mairie)`** | **`lot:1` `type:doc` `zone:comm`** | **`chore/launch-comms`** | **1 j** | **J111–J112** |

🎯 *Fin de sprint : **Lot 1 réellement en ligne**, hébergé en France, sauvegardé, chiffré, **trouvable sur les moteurs de recherche**, et annoncé aux Senlisiens.*

---

# 🏛️ Après la mise en ligne : offre d'évolutions à la mairie

> Depuis la v1.13, tout ce qui suit est une **offre** à présenter et à facturer, regroupée par thème et chiffrée dans **`30-offre-evolutions-mairie.md`**. Les tableaux ci-dessous sont conservés pour le détail technique ; ils n'ont **plus de jours de calendrier**.

## 💬 Ex-Sprint 6 — Commentaires & modération *(offre mairie, thème A1 · 10 j)*

| ID | Issue | Labels | Branche | Estim. | Jours |
|---|---|---|---|:--:|:--:|
| S6-01 | `feat(api): commentaires — stance pour/contre/neutre, statut PENDING` | `lot:2` `type:feature` `zone:api` | `feat/comments-api` | 1,5 j | — |
| S6-02 | `feat(api): endpoints de modération (approbation / rejet + motif)` | `lot:2` `type:feature` `zone:api` `prio:haute` | `feat/moderation-api` | 1,5 j | — |
| S6-03 | `feat(client): débat en colonnes pour/contre (empilées en mobile)` | `lot:2` `type:feature` `zone:client` | `feat/client-debate-columns` | 2 j | — |
| S6-04 | `feat(client): formulaire « Publier mon argument » + état "en modération"` | `lot:2` `type:feature` `zone:client` | `feat/client-comment-form` | 1,5 j | — |
| S6-05 | `feat(client): file de modération admin (contexte complet + motif obligatoire)` | `lot:2` `type:feature` `zone:client` | `feat/client-moderation` | 2,5 j | — |
| S6-06 | `test(api): modération a priori — rien ne se publie sans validation` | `lot:2` `type:test` `zone:api` | `test/moderation` | 1 j | — |

🎯 *Fin de sprint : le débat structuré est ouvert, sous contrôle.*

## 📣 Ex-Sprint 7 — Propositions citoyennes & notifications *(offre mairie, thèmes A2, B1, H1, I1)*

| ID | Issue | Labels | Branche | Estim. | Jours |
|---|---|---|---|:--:|:--:|
| S7-01 | `feat(api): soumission citoyenne → PENDING_REVIEW + modération des propositions` | `lot:2` `type:feature` `zone:api` | `feat/citizen-proposals` | 2 j | — |
| S7-02 | `feat(client): page /proposer — formulaire + localisation sur la carte` | `lot:2` `type:feature` `zone:client` | `feat/client-propose` | 2 j | — |
| S7-03 | `feat(api): notifications broadcast Brevo + lien de désinscription (obligation légale)` | `lot:2` `type:feature` `zone:api` `prio:haute` | `feat/notifications-broadcast` | 2 j | — |
| S7-04 | `feat(client): préférences de notification dans /mon-compte — désactivées par défaut (RGPD art. 25, migration notify* → false)` | `lot:2` `type:feature` `zone:client` `zone:bdd` | `feat/client-notif-prefs` | 1 j | — |
| **S7-05** | **`feat(client): palier 3 — widget cerf contextuel par page, confettis résultats, mascotte 404 « perdue dans la forêt »`** | **`lot:2` `type:design` `zone:client` `joy:palier-3`** | **`feat/joy-palier-3`** | **1 j** | — |
| S7-06 | `test(api): parcours Lot 2 — soumission, notification, désinscription` | `lot:2` `type:test` `zone:api` | `test/lot2-flows` | 0,5 j | — |
| S7-07 | `chore: recette finale complète + release v2.0.0 — MVP complet 🎉` | `lot:2` `type:infra` `prio:haute` | `chore/release-v2` | 1,5 j | — |

🎯 *Fin de sprint : **MVP complet en ligne**, dossier prêt pour la mairie.*

---

## 📦 Backlog non planifié *(offre mairie : BACKLOG-01 → E1, BACKLOG-02 → F1 ; BACKLOG-03 → intégré à S5R2-08)*

> Identifié en revoyant le contenu de l'enquête stationnement (v1.6/v1.7), mais volontairement **hors calendrier** : l'ampleur réelle (comparable à l'ensemble S5-11→S5-17 réunis) mérite une conception à part avant d'y mettre une estimation ou des jours précis. Pas de branche ni d'ID dans la séquence J1→J104 tant que ce n'est pas chiffré.

| ID | Issue | Pourquoi ce n'est pas encore chiffré |
|---|---|---|
| **BACKLOG-01** | `feat(api+client): détail de stationnement PAR VÉHICULE dans le moteur d'enquête (répétition d'un bloc de questions selon une réponse NOMBRE antérieure)` | Touche le modèle de données (suivre à quelle répétition appartient chaque réponse), le parcours répondant (génération dynamique de blocs), l'agrégation des résultats (regrouper avant de calculer les pourcentages), le constructeur admin (nouvelle interface de configuration), et son interaction avec le branchement déjà en place — un chantier à concevoir en détail avant de pouvoir l'estimer sérieusement. |
| **BACKLOG-02** | `feat(api+client): hiérarchie complète des rôles — admin mairie, salariés mairie, maisons de quartier (admins + délégués), circuit de validation avant publication` | Remplace le modèle binaire CITOYEN/ADMIN actuel par de vraies permissions granulaires (créer ≠ publier), vérifiées dans chaque contrôleur admin. Ajoute une entité "maison de quartier" qui n'existe pas encore. Ajoute un état intermédiaire "en attente de validation mairie" avec notification réelle. Ajoute un système d'invitation/délégation de droits (personne ne peut s'auto-déclarer salarié mairie). Comparable en ampleur à tout le moteur de branchement des enquêtes réuni — à concevoir en détail (notamment : le contenu d'une maison de quartier reste-t-il cloisonné, ou tout le monde voit tout une fois publié ?) avant de pouvoir l'estimer sérieusement. Un premier palier simple (promouvoir/rétrograder un compte admin, sans la hiérarchie) est déjà livré en S5-19. |
| **BACKLOG-03** | `refactor(client): chargement des données sans setState synchrone dans useEffect (règle react-hooks/set-state-in-effect, eslint-plugin-react-hooks 7)` | 18 avertissements, surtout le motif « setLoading(true) puis appel à l'API » au chargement d'une page. Piste : un hook commun (ex. `useApiQuery`) qui part d'un état « chargement » et ne met à jour l'état que dans les callbacks de la requête, ou une bibliothèque dédiée (TanStack Query). À faire en une fois, avec les tests de chaque page concernée ; la règle repasse ensuite en « error ». Constaté le 04/10/2026 (Dependabot : react-hooks 5 → 7). |

## 🏛️ Propositions Lot 3 — recette du 30/09/2026 *(offre mairie, thèmes B à G — chiffrées dans le document `30`)*

> Évolutions de fond qui dépendent d'un budget, d'un service tiers ou d'un choix de la future responsable de traitement. Pas de branche ni de jours tant que la mairie ne les a pas retenues. Détail et remarques : `23-retours-recette-2026-09-30.md`, §5.

| ID | Proposition |
|---|---|
| L3-01 | Site multilingue (traduction assistée par IA, ex. Mistral) |
| L3-02 | Aide à la rédaction : orthographe et grammaire (IA), en suggestion |
| L3-03 | Lecture à voix haute plus naturelle (voix neuronales) |
| L3-04 | Le cerf comme curseur de la lecture au survol |
| L3-05 | Trouver son quartier depuis son adresse, non conservée (API Adresse de l'État) |
| L3-06 | Zonage plus fin qu'un quartier IRIS (zones dessinées par l'administratrice) |
| L3-07 | Second email avant la suppression d'un compte inactif |
| L3-08 | Connexion simplifiée : FranceConnect, QR code |
| L3-09 | Notifications ciblées selon le profil, annonce des résultats |
| L3-10 | Tableau de bord d'administration (connexions, emails envoyés) |

> Lien avec **BACKLOG-01** : S5R-05 apporte une version simple de la demande « pas plus de places de stationnement cochées que de véhicules » (nombre de choix max lié à une réponse). Le détail **par véhicule** reste BACKLOG-01.

## 📅 Vue calendrier

| Semaine | Sprint | Issues | Jalon |
|:--:|---|---|---|
| 1 | S0 Fondations | S0-01 → S0-06 | URL publique + carte dérisquée + **joy layer posé** |
| 2 | S1 Auth | S1-01 → S1-04 | Inscription + connexion |
| 3 | S1 Auth | S1-05 → S1-09 | Parcours auth complet testé + **hero joyeux** |
| 4 | S2 Propositions | S2-01 → S2-03 | API propositions + votes |
| 5 | S2 Propositions | S2-04 → S2-06 | Vote de bout en bout |
| 6 | S3 Carte | S3-01 → S3-05 | Carte complète (IRIS, périmètres) |
| 7 | S4 Enquêtes | S4-01 → S4-03 | Moteur d'enquête côté API |
| 8 | S4 Enquêtes | S4-04 → S4-06 | Enquête remplissable + résultats |
| 9 | S5 Sécurité/access. | S5-01 → S5-04 | Mot de passe renforcé, 2FA admin, widget d'accessibilité |
| 10 | S5 Sécurité/access. | S5-05 → S5-10 | Release v1.0.0 (tag) — mascotte animée |
| 11 | S5bis Revue enquêtes | S5-11 → S5-15 | Schéma, situation + quartier, publication des résultats, branchement |
| 12 | S5bis Revue enquêtes | S5-16 → S5-18 | Constructeur, enquête stationnement v2, ville avec suggestions |
| 13 | S5bis + S5 audit | S5-19 → S5-21, S5A-01 → S5A-02 | Comptes admin, appareil de confiance, résultats segmentés · **failles critiques corrigées** |
| 14 | S5 audit | S5A-03 → S5A-07 | Polices locales, pages légales exactes, droits RGPD, auth durcie, RGAA |
| 15 | S5 audit + S5 recette | S5A-08, S5R-01 → S5R-04 | Préparation prod · **vérification d'email fiable**, formulaires, accessibilité, DNS de l'email, accueil |
| 16 | S5 recette | S5R-05 → S5R-08 | Moteur d'enquête v2, enquête stationnement v3, public visé, résultats et export |
| 17 | S5 recette | S5R-08 → S5R-12 | Création d'enquête, zones de proposition, carte, navigation admin ✅ |
| 18 | S5 recette 2 | S5R2-01, S5R2-11, S5R2-12, S5R2-13, S5R2-02 | Mode test admin, rôle Admin-test, modèles en premier, sauvegarde automatique, options conditionnelles |
| 19 | S5 recette 2 | S5R2-03 → S5R2-05, S5R-13 | Enquête v3.1, Chart.js, parkings gérés par l'admin, NIST |
| 20 | S5 recette 2 | S5R-13b, S5R2-07, S5R2-09, S5R2-10, S5R2-08 | Mots de passe CNIL + NIST, voix neuronales, audit et refactorisation |
| 21 | S5 recette 2 + S5ter | S5R2-08, S5-22 → S5-24, S5-26 | Domaine, hébergement, sauvegardes, chiffrement, SEO |
| 22 | S5ter Mise en ligne | S5-26, S5-27, S5-25 | Visibilité, communication · **🚀 Lot 1 en ligne (J112, semaine 23)** |

## Règles de fonctionnement (rappel)

- **1 issue = 1 branche = 1 PR** vers `dev` (vérifier « base: dev » avant de créer la PR) ; merge `dev → main` + tag en fin de sprint = déploiement
- Limite WIP : **une seule** issue « En cours » à la fois
- Une issue qui dépasse son estimation de ×2 → on la découpe, on ne s'enterre pas
- Tout imprévu hors périmètre → nouvelle issue au Backlog avec `lot:` adéquat, jamais « vite fait au passage »
- Les estimations supposent des journées pleines : à mi-temps, le calendrier double mais l'ordre ne change pas
- Les issues `joy:palier-*` sont des issues front pur — elles ne bloquent jamais une issue API ou BDD
- Livraison : un zip `senlis-<ID>-<résumé>.zip` par issue, arborescence exacte du dépôt, seulement les fichiers touchés ; tests vérifiés et mis à jour à chaque issue
