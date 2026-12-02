# 📚 senlis-participatif-docs

> Documentation de conception du projet [Senlis Participatif](https://github.com/Nathalie-Leduc/senlis-participatif) — de l'idée au plan d'exécution. Les diagrammes sont en Mermaid : GitHub les affiche nativement.
>
> **Dernière revue complète : 23/09/2026** — tous les documents ont été confrontés au code de la branche `dev` (le code fait foi) et un audit sécurité / RGPD / accessibilité a été ajouté (document 21).

## Sommaire

| # | Document | Contenu |
|---|---|---|
| 01 | [Cahier des charges v1.4](01-cahier-des-charges-v1.4.md) | Besoins, objectifs, MVP en 2 lots, Lot 3 collectivités, technos, routes front et API réelles, user stories, risques — *avec journal des décisions* |
| 02 | [Diagramme ERD](02-diagramme-erd.md) | Base de données v1.2 + contraintes d'unicité + règles RGPD de suppression |
| 03 | [Dictionnaire de données](03-dictionnaire-de-donnees.md) | Les 10 entités et 12 énumérations, attribut par attribut + classement RGPD |
| 04 | [Use cases](04-use-cases.md) | 7 cas détaillés (scénarios nominaux + exceptions), dont 2FA admin et publication des résultats |
| 05 | [Diagramme de séquence](05-diagramme-sequence.md) | Soumission d'une réponse d'enquête (branchement, transaction, 409, synchro profil) |
| 06 | [Diagramme d'architecture](06-diagramme-architecture.md) | Client / API / BDD / services externes — hébergement Clever Cloud |
| 07 | [Diagramme d'activité](07-diagramme-activite.md) | Cycle de vie d'une proposition |
| 08 | [Merise : MCD · MLD · MPD](08-merise-mcd-mld-mpd.md) | Du conceptuel français au SQL réellement généré par Prisma |
| 09 | [Charte graphique](09-charte-graphique.md) | **« La pierre, la rivière et le cerf »** : palette (contrastes recalculés), mascotte, composants, accessibilité |
| 10 | [Wireframes](10-wireframes.html) | 6 écrans basse fidélité annotés |
| 11 | [Maquettes](11-maquettes.html) | Haute fidélité non interactive (à ouvrir dans un navigateur) |
| 12 | [Diagramme des cas d'utilisation](12-diagramme-use-cases.md) | Acteurs, héritage, include/extend |
| 13 | [Diagramme de packages](13-diagramme-package.md) | Organisation réelle du monorepo et dépendances |
| 14 | [Sitemap](14-sitemap.md) | Arborescence de navigation par niveau d'accès |
| 15 | [Kanban, sprints & Git](15-kanban-sprints-git.md) | Méthode : colonnes, labels, branches (`dev`), Definition of Done, livraison en zip |
| 16 | [Backlog complet des issues](16-kanban-issues-complet.md) | v1.13 — jusqu'à la mise en ligne (21 semaines), avec état ✅ / 🔶, les blocs « Sprint 5 audit » et « Sprint 5 recette », et les propositions Lot 3 |
| 17 | [Prototype joyeux](17-senlis-participatif-joyeux.html) | Prototype interactif de référence pour la direction artistique |
| 18 | [Logo](18-logo-senlis-participatif.svg) | Logo vectoriel |
| 19 | [schema.prisma](19-schema.prisma) | Copie de référence du schéma — la source vivante est `api/prisma/schema.prisma` du dépôt de code |
| 20 | Centre historique — parkings (`.mmd` / `.svg`) | Schéma des parkings de report |
| 21 | [Audit sécurité, RGPD, accessibilité](21-audit-securite-rgpd-accessibilite.md) | OWASP, ANSSI, CNIL, RGAA : constats, gravité, correctifs, issues associées |
| 22 | [Registre des traitements](22-registre-des-traitements.md) | RGPD art. 30 : une fiche par traitement (finalité, base légale, données, destinataires, durées, sécurité) |
| 23 | [Retours de recette du 30/09/2026](23-retours-recette-2026-09-30.md) | Triage des tests avant mise en ligne : corrections (Sprint 5 recette), réponses aux questions, propositions Lot 3 |
| 24 | [Dépannage terminal, Git, npm, VS Code](24-depannage-terminal-vscode.md) | Problèmes réellement rencontrés pendant le projet : symptôme, cause, solution, prévention |
| 25 | [Enquête stationnement v3](25-enquete-stationnement-v3.md) | Parcours par profil, réponse à chaque point de la recette, liste des 39 questions avec leurs conditions |
| 26–28 | Guides de référencement, territorial (API citoyenne, SEO, réseaux sociaux) et d'approche de la mairie | Réservés (rédigés à part) |
| 29 | [Retours de recette du 08/10/2026](29-retours-recette-2026-10-08.md) | Deuxième recette : mode test admin, enquête v3.1, Chart.js, parkings officiels, quartiers municipaux, lecture au survol, SEO, audit |
| 30 | [Offre d'évolutions à la mairie](30-offre-evolutions-mairie.md) | Sprints 6–7, backlogs et Lot 3 regroupés par thème et chiffrés en jours |
| 31 | [Rapport d'audit et de refactorisation](31-rapport-audit-refactorisation.md) | Audit avant mise en ligne (S5R2-08) : chargement des données, dépendances (0 faille), défauts de recette, code mort, **grille OWASP Top 10:2025**, Lighthouse |
| 32 | [Procédure de mise à jour des quartiers et des parkings](32-procedure-mise-a-jour-quartiers-parkings.md) | Vérification annuelle des contours INSEE (script), limite de Saint-Vincent, parkings et tarifs, check-list (S5R-13) |
| 33 | [Procédure des voix naturelles (Azure)](33-procedure-voix-azure.md) | Lecture au survol : créer la ressource Azure gratuite, brancher la clé, vérifier, surveiller le quota, changer la clé (S5R2-07) |
| 34 | [Procédure de mise en ligne](34-procedure-mise-en-ligne.md) | GitHub (`dev` par défaut, `main` protégée), secrets neufs, Clever Cloud (API, site Caddy, PostgreSQL, FS Bucket, purge nocturne), DNS OVH, premier déploiement, vérifications, **sauvegardes chiffrées et restauration (§ 6 bis, S5-23)**, dépannage (S5-22) — remplace `guide-clever-cloud.docx` |

Annexes Word : workflow GitHub, installation de Prisma 7, résumé technique.

## Comment lire cette documentation

Parcours conseillé : **01** (le pourquoi et le quoi) → **02-03** (les données) → **04-07** (les comportements) → **09-11** (le visuel) → **15-16** (le comment et le quand) → **21** (ce qui reste à sécuriser avant la mise en ligne). Le document 08 (Merise) reprend 02-03 sous l'angle académique MCD/MLD/MPD.

## Conventions

- Tout changement de périmètre passe par le **journal des décisions** du cahier des charges (document 01) — la documentation garde la mémoire de ses choix
- Les documents évoluent par PR, comme le code : une décision = un commit tracé
- **Le code fait foi** : quand un document et le code divergent, on corrige le document (ou on ouvre une issue si c'est le code qui est faux)
- Les images PNG des diagrammes sont régénérées depuis le Mermaid après chaque modification (voir ci-dessous)

## Régénérer les PNG des diagrammes

```bash
# Une fois : l'outil Mermaid en ligne de commande (mmdc)
sudo snap install mermaid-cli
# (ou, sans rien installer : remplacer « mmdc » par « npx -y @mermaid-js/mermaid-cli »)

# Puis, pour chaque document (exemple : le 06) — un seul bloc mermaid par fichier :
awk '/^```mermaid/{f=1;next} /^```/{f=0} f' 06-diagramme-architecture.md > ~/06.mmd
mmdc -i ~/06.mmd -o ~/06-Diagramme-architecture.png -b white -w 2000
mv ~/06-Diagramme-architecture.png .
rm ~/06.mmd
```

> 💡 **Pourquoi passer par `~` ?** Installé par **snap**, `mmdc` vit dans une bulle : il a son propre `/tmp` (il ne voit pas celui du terminal) et ne lit et n'écrit que dans le dossier personnel. D'où « Input file "/tmp/06.mmd" doesn't exist ». Avec la version 12 (par `npx`), `-w 2000` n'existe plus : utiliser `-s 2`.

Alternative sans installation : coller le bloc dans [mermaid.live](https://mermaid.live) puis « Export PNG ».
