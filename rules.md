---
type: Project Rules
title: Règles de cisco-bug-tracker
description: Règles communes aux bug trackers et particularités des systèmes Cisco.
resource: https://github.com/frc-fr/cisco-bug-tracker
tags: [rules, cisco, ios, ios-xe, ios-xr, nx-os, asa, ftd, bug-tracker]
timestamp: 2026-12-22T18:00:00+01:00
product: IOS, IOS XE, IOS XR, NX-OS, Secure Firewall ASA, Secure Firewall Threat Defense
site: https://frc-fr.github.io/cisco-bug-tracker/
---

# Critères communs

Section identique dans forti-, juni-, palo-, cisco- et f5-bug-tracker. Toute modification se reporte dans les cinq.

## Architecture

- Site statique : pas de serveur, pas de base de données.
- Python côté collecte, JavaScript sans framework côté navigateur.
- Paquet Python `<fournisseur>bugs`, une commande par étape :
  - `collect` : met à jour l'état des sources et télécharge ce qui a changé.
  - `extract` : lit les documents en cache et écrit le rapport de traitement ; n'échoue que sous le seuil de publication.
  - `build` : croise les données et génère `dist/`.
  - `check` : échoue tout de suite si le code est à adapter (document non compris ou suspect, note que rien ne suit) ; pour un document inaccessible, au bout de 7 jours ; pour une source en échec, au bout de 48 heures. Avant, un simple avertissement.
- Modules communs : `collect`, `parser`, `extract`, `normalize` (matériel), `build`, `feed`, `report` (identique partout), `cli`.
- Modules propres au fournisseur (dates de support, fin de vie du matériel, sources annexes) : nommés d'après ce qu'ils lisent, décrits dans ses particularités.

### Répertoires

- `sources/` : état des sources (adresses, ETag, lastmod, dates de support). Commité.
- `.cache/` : documents bruts. Non versionné, gardé par le cache de la CI.
- `data/extracted/` : un JSON par document, une ligne par bug pour des diffs lisibles. Commité.
- `data/changes.json` : journal des nouveautés. Absent au départ : la première extraction sert de référence.
- `data/report.json` : rapport du dernier traitement, une ligne par document. Commité. Il couvre tous les documents suivis, même absents du cache.
- `site/` : `index.html`, `app.js` (affichage), `logic.js` (règles de statut, testables), `i18n.js`, `theme.js`, `style.css`, mentions légales FR/EN.
- `dist/` : site généré, avec `data/*.json` compacts et `feed.xml`. Non versionné.

### Modèle de données

- Un bug = identifiant, description, contournement, matériel cité, événements.
- Un événement = version, statut (`r` corrigé, `k` connu, `l` limitation…), page officielle.
- Les statuts par version sont calculés dans le navigateur, à partir des notes de la branche.

### Tests

- `pytest` : tests unitaires, plus tests sur les vrais documents en cache.
- `node --test tests/site/logic.test.js` : règles de statut et de comparaison.
- Test des clés de traduction et de la CSP.

## Sources et collecte

- Sources officielles et publiques du fournisseur en priorité.
- Source communautaire (ex. endoflife.date) seulement à défaut d'équivalent officiel, citée comme telle dans les mentions légales.
- robots.txt respecté : un chemin interdit n'est jamais interrogé.
- 2 secondes minimum entre deux requêtes, User-Agent du projet.
- Ne recharger que ce qui a changé (ETag, Last-Modified, lastmod du sitemap).
- Résultats d'extraction commités dans `data/` : vider le cache CI ne relance pas tout.
- Un document non compris est publié pour ce qui est compris ; un document qui ne se lit plus ou perd plus de la moitié de ses bugs garde sa dernière lecture valide.
- La mise à jour ne s'arrête que si moins de 75 % des documents sont lus : le site garde alors sa version précédente plutôt qu'un site vide.
- Une source annexe (dates de support…) en échec garde ses dernières valeurs.
- Une erreur réseau n'arrête que le document ou l'étape concernés : le reste est collecté, et le document est repris au passage suivant.
- Le navigateur ne contacte jamais de service tiers.

## Contenu

- Objet : bugs connus et bugs corrigés. Jamais la sécurité.
- Entrées de sécurité écartées, références CVE retirées des descriptions.
- Chaque fait renvoie à la page officielle exacte qui le porte.
- Textes des bugs laissés en anglais, tels que publiés.
- Statuts déduits des notes, jamais inventés ; « Inconnu » expliqué et masqué par défaut.
- Un modèle cité ne veut pas dire « seul ce modèle est touché ». Filtre matériel inclusif : avec un modèle choisi, bugs qui le citent, ceux qui ne citent que sa famille et ceux qui ne citent aucun matériel.
- Un bug à la fois correction et changement de comportement n'est compté qu'une fois.
- Une version annoncée mais pas encore publiée est marquée « non publiée ».
- Toutes les branches restent consultables ; les branches supportées sont mises en avant.
- Une version choisie ne liste que les bugs cités dans les notes de sa branche ; les autres sont seulement comptés, avec un lien vers la recherche sans filtre de version.
- Pas d'affirmation générale ou trop assurée dans les textes.

## Interface

- Français et anglais, sans page /en/ séparée.
- Bandeau visible : « vos sélections ne sont ni enregistrées ni transmises ».
- Onglets : Rechercher, Comparer, Matériel, puis Quoi de neuf à droite de Matériel.
- Comparaison : pastilles triées par ordre alphabétique, « Tous » en premier.
- Libellé court « Correction » ; risques (nouveaux, toujours présents) mis en valeur.
- Panneau « À lire » replié par défaut, il ne s'ouvre que si l'utilisateur le déplie.
- Listes déroulantes filtrables à la frappe ; bouton Réinitialiser.
- Tableau sélectionnable en entier et bouton « Copier le tableau ».
- Bouton de retour en haut de page.
- Logos RSS puis GitHub, minimalistes et presque transparents, à gauche de « EN ».
- Thème clair et sombre ; pas de noir trop profond.
- Textes longs justifiés, sur toute la largeur.
- Cron et date de dernière mise à jour affichés.
- Placeholders neutres : ne jamais révéler le matériel de l'utilisateur.
- Même forme dans tous les sites, quelle que soit la façon de présenter du fournisseur : on cherche au même endroit.
- Données uniformes entre fournisseurs : pas d'information propre à un seul fournisseur si elle n'aide pas l'exploitation (ex. date de mise en vente).
- Plusieurs systèmes : sélecteur de logiciel, libellé visible « Logiciel », jamais un choix de matériel.

## État du traitement

- Page `etat.html`, liée en bas de page sur la ligne des mentions légales, en petit. Aucune pastille ailleurs.
- Même page, même `status.js`, même style et mêmes textes dans les cinq sites ; seuls les codes de règle propres au fournisseur diffèrent.
- Statuts : lu, écarté par règle, suspect, non compris, inaccessible. Seuls les quatre derniers sont détaillés.
- Chaque identifiant de bug listé par l'éditeur finit lu, écarté par règle ou non compris ; sinon il est « non compté » et le document est suspect.
- Chaque constat donne la page exacte de l'éditeur, l'endroit (section, légende), le nombre de bugs, quelques identifiants et la date depuis laquelle il dure.
- Contenus non exploités : sections jamais lues, identifiants cités hors des listes de bugs.
- Sources : chaque étape de la collecte, son dernier succès et ses erreurs.
- Spécification détaillée : `bug-trackers-status-spec.md` (hors dépôts).

## Matériel et nouveautés

- Onglet Matériel : pastilles « Tous », « Aucune fin annoncée », « Fin de vie annoncée », « Plus maintenu », dans cet ordre.
- « Plus maintenu » : le fournisseur ne publie plus de version pour ce modèle (dernière version avant la dernière branche, fin de maintenance logicielle ou fin de support passée). La note de l'onglet dit laquelle.
- Colonnes : Modèle, Première version, Dernière version, Statut <logiciel>, Version recommandée, Fin de support. Mêmes libellés partout.
- Filtre « Modèle ou famille » ; un modèle qu'aucun bug ne cite renvoie vers sa famille.
- Statut tiré d'une source officielle du fournisseur : il dit, sans le deviner, si le matériel est encore maintenu.
- Fin de vie annoncée par référence : variantes affichées séparément, pièces détachées et modules écartés.
- Pas de source : « Aucune fin annoncée », jamais « supporté ».
- Version recommandée seulement si le fournisseur la publie sans compte ; sinon la colonne est absente, et la note dit pourquoi. Libellé fidèle au mot du fournisseur (« suggérée », « actuelles ») : ne pas affirmer plus que lui.
- Rechercher : un modèle choisi affiche ce que le fournisseur dit de lui (statut, version recommandée, fin de support).
- Quoi de neuf : cartes « Dernière version publiée », « Dernière note mise à jour », puis la version recommandée du fournisseur si elle existe, avec son mot (« Recommandée par Fortinet », « Suggérée par Juniper »).

## Design

- Même structure et mêmes jetons de couleur dans les cinq sites.
- Couleur du fournisseur en touche seulement : bordure haute et nom du produit.
- Contraste professionnel, rien qui « pique les yeux ».
- Cohérence entre pages : mêmes pastilles partout, pas de tuiles géantes.

## Publication

- Cron du lundi au vendredi : 9 h 15, 14 h 15, 19 h 00, Europe/Paris.
- Horaire décrit dans `sources/schedule.yml` et affiché sur le site, qui le lit au build.
- Workflow GitHub sans déclencheur `schedule` (retardé ou oublié par GitHub) : lancé par `workflow_dispatch`.
- Ordre : tests, collecte, extraction, commit des données, build, GitHub Pages, puis tests sur le corpus réel et `check` : un passage rouge demande d'adapter le code, ou signale un incident qui dure ; le site est déjà à jour.
- Flux RSS/Atom des nouveautés.
- CSP stricte : aucun script, style ou service tiers.

## Mentions et licence

- Outil créé et maintenu par FR Consulting ; contact@fr-consulting.fr ; lien vers fr-consulting.fr.
- Site indépendant, non affilié au fournisseur. Jamais « approuvé par ».
- Mentions légales FR et EN, avec la liste des services et composants tiers. Lien « État du traitement » sur la même ligne.
- Code sous AGPL 3.0 ou ultérieure ; contenus du fournisseur exclus.
- README générique : rien de sensible ni de personnel.
- Plan unique des README : Fonctionnalités, Ce que disent les notes, Sources, Mise à jour, Liens utiles chez <fournisseur>, Développement, Licence, Contact.
- Plan unique des particularités de ce fichier : Logiciels (si plusieurs), Versions, Sources, Extraction, Matériel, Affichage, Citations.

# Particularités IOS, IOS XE, IOS XR, NX-OS, ASA et FTD

## Six logiciels

- IOS, IOS XE, IOS XR, NX-OS, ASA, FTD : un onglet et des données par système.
- Le sélecteur choisit un logiciel, jamais un matériel : libellé visible « Logiciel », nom complet en infobulle.
- Gammes Routeurs, Switch et Firewall, listées dans `sources/catalog.json`.
- Ajouter une gamme : ajouter sa page « Release Notes » et le motif de ses notes au catalogue.
- Une note peut couvrir plusieurs gammes ; une version peut être décrite par plusieurs notes.

## Versions

- Un format par système, toujours lu comme branche, maintenance, rebuild :

| Système | Exemple | Branche | Rebuild |
|---|---|---|---|
| IOS | `15.9(3)M13`, `15.9(3)M0a` | `15.9(3)M` | lettre |
| IOS XE | `17.12.3a` | `17.12` | lettre |
| IOS XR | `7.11.21` | `7.11` | 3e chiffre : rebuild de `7.11.2` |
| NX-OS | `10.5(5)M`, `10.3(4a)M` | `10.5` | lettre |
| ASA | `9.22(1.1)` | `9.22` | interim |
| FTD | `7.4.2.1` | `7.4` | patch |

- Une maintenance porte les corrections des maintenances précédentes de sa branche.
- Un rebuild ne suit que sa maintenance : `17.12.3a` vaut pour `17.12.3b`, rien ne dit pour `17.12.4`.
- Même logique que les -S de Junos et les -h de PAN-OS.

## Sources

- Pages HTML sur www.cisco.com/c/en/us/td/docs/, autorisées par robots.txt.
- Nouvelles notes trouvées sur la page « Release Notes » de chaque gamme (`/c/en/us/support/`).
- Lien de ces pages qui ressemble à une note (motif `note` du catalogue) : suivi par un motif, ou écarté par une exclusion qui dit pourquoi ; sinon erreur de la source « notes », le passage finit en rouge.
- Rapport complet à chaque passage : ce que le rapport dit d'un document est commité dans `data/summaries.json`, refait quand le document est relu.
- FTD 10.0 et suivantes : Cisco publie deux notes par branche, « management center » et « device manager », avec les mêmes bugs ; la première est lue, la seconde écartée.
- Note en « livre » : suivie jusqu'aux chapitres qui contiennent des bugs.
- Pages HTML sans ETag ni Last-Modified : HEAD sur le PDF généré de la note pour savoir si elle a changé.
- Note inchangée depuis plus de 18 mois : vérifiée une fois par semaine.
- Bug Search Tool jamais interrogé : il demande un compte.
- IOS XE : annonces End-of-Sale and End-of-Life des listes « ios-xe-17 » et « ios-xe-16 » (End of SW Maintenance Releases, Last Date of Support). Chaque branche est annoncée à son tour : une branche absente et plus ancienne que la dernière annoncée est terminée (17.1).
- NX-OS : tableau du Cisco NX-OS Software Lifecycle Support Statement (EoSWM, EoVSS/LDoS ; la plus tardive des deux dates).
- FTD : tableaux du Threat Defense Compatibility Guide ; dernière version FTD par plateforme Firepower/ASA (« Arrêt après »).
- IOS XE, IOS XR, ASA : annonces End-of-Sale and End-of-Life de leur page « EoS/EoL notices », chacune lue une fois.
- Liste d'annonces : une branche non annoncée reste supportée sans date, sauf si elle est plus ancienne que toutes les annoncées.
- Lignes de modules (« Firepower 9300: SM-24… ») ignorées : le châssis continue avec d'autres modules.
- IOS : pas de table Cisco. Branche « active » si une note a été révisée dans les 12 derniers mois, et le site le précise.

## Extraction

- Les notes ne listent qu'une sélection de bugs ouverts et résolus : le site le dit.
- Un tableau = un bug par ligne, identifiant `CSCwu11498` et titre.
- Le titre de section donne la version ; la légende du tableau donne le statut.
- Règles propres à Cisco : `no_caption` (tableau sans légende sous « Resolved and Open Bugs »), `behavior_change` (bugs cités dans « Behavior Changes »), `branch_unnamed` (bugs d'une branche sans version nommée).
- Identifiant listé : cellule qui commence par `CSC…` ; dans une ligne déjà lue, seule la cellule de l'identifiant compte.
- Règle `rommon` : correctifs du firmware ROMMon (tableaux « What's New in the ROMMon Release ») écartés, ce ne sont pas des bugs du logiciel suivi.
- Règle `withdrawn` : note dont l'adresse mène à une page d'accueil du support, retirée par Cisco ; une erreur HTTP reste « inaccessible ».
- Sections du cadre cisco.com (« Bias-Free Language », « Contact Cisco »…) jamais listées comme contenus non exploités.
- Avis de sécurité écartés, CVE retirées des titres.

## Matériel

- Famille d'un bug = famille des notes qui le listent : fiable.
- Modèle connu seulement quand le titre du bug le cite.
- Fin de vie : bulletins End-of-Sale and End-of-Life des pages « EoS/EoL notice listing » de chaque gamme (`sources/hardware.json`).
- Un bulletin est lu une fois ; ses références sont gardées entières, le build choisit les châssis.
- Écartés : pièces `=`, Cisco ONE `C1-`, cartes, modules, ventilateurs, alimentations, licences, bulletins logiciels (« OS SW »).
- Pas de dernière version logicielle chez Cisco : statut = fin des versions de maintenance logicielle, puis Last Date of Support.
- Un châssis est rangé sous le modèle cité qui le préfixe (C9300-24T sous C9300) ; sinon il est son propre modèle.
- Gamme sans bulletin publié : « Aucune fin annoncée », jamais « supporté ».
- Pas de version recommandée : Cisco ne la publie pas sans compte.

## Affichage

- Identifiants Cisco complets (`CSCwu11498`).
- Comparaison : sections de mise à niveau des notes de la version cible.
- Couleur de marque : bleu Cisco.

# Citations

[1] [robots.txt de www.cisco.com](https://www.cisco.com/robots.txt)
[2] [IOS XE EoS/EoL notices](https://www.cisco.com/c/en/us/products/ios-nx-os-software/ios-xe-17/eos-eol-notice-listing.html)
[3] [Cisco NX-OS Software Lifecycle Support Statement](https://www.cisco.com/c/en/us/products/collateral/ios-nx-os-software/nx-os-software/guide_c07-658595.html)
[4] [Secure Firewall Threat Defense Compatibility Guide](https://www.cisco.com/c/en/us/td/docs/security/secure-firewall/compatibility/threat-defense-compatibility.html)
[5] [IOS XR EoS/EoL notices](https://www.cisco.com/c/en/us/products/ios-nx-os-software/ios-xr-software/eos-eol-notice-listing.html)
[6] [ASA EoS/EoL notices](https://www.cisco.com/c/en/us/products/security/asa-firepower-services/eos-eol-notice-listing.html)
