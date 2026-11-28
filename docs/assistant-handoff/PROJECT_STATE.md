# MON BOL · État du projet

Dernière mise à jour documentaire : 2026-11-28

## Identité
- Projet : **Mon Bol**, bibliothèque culinaire personnelle consacrée aux soupes, avec un premier univers ramen.
- Dépôt : `therealist001/mon-bol` (public, branche `main`, d'après l'état GitHub vérifié le 2026-11-28).
- Hébergement : Cloudflare Pages, déploiements automatiques depuis `main`.
- URL de production connue : non consignée ici ; la retrouver dans les paramètres Cloudflare ou le README avant de l'affirmer.
- D1 : le README du dépôt indique un binding `DB` et une synchronisation par `/api/state`. Le nom exact de la base doit être vérifié dans Cloudflare.

## Vision et périmètre
Mon Bol est une encyclopédie culinaire vivante, pas un simple carnet de recettes. L'utilisateur veut pouvoir consulter, comprendre, apprendre, créer et relier des composants.
Univers de départ : soupes et particulièrement ramen. Contenu cible :
- bouillons (clairs, émulsionnés, régionaux, dashi) ;
- tares ;
- huiles aromatiques ;
- nouilles ;
- garnitures ;
- ingrédients ;
- techniques transversales ;
- recettes complètes, assemblages et bols personnels.

Ordre éditorial proposé : bouillons → tares → huiles → nouilles → garnitures → recettes et assemblages.

## Priorité utilisateur
Le contenu pédagogique et la richesse de la bibliothèque passent avant les retouches cosmétiques, les images, le favicon ou le logo. L'Alpha a été testée et approuvée : modification de fiches et création de recettes fonctionnent.

## Architecture vérifiée dans le dépôt au 2026-11-28
Le README et le schéma SQL ont été lus :
- `index.html` : application web statique et bibliothèque ;
- `schema.sql` : schéma D1 ;
- `functions/api/state.js` : API de synchronisation de l'état.
- Déploiement Cloudflare Pages : preset None, commande de build vide, répertoire de sortie `.`, racine vide.
- L'application fonctionne aussi en stockage local si D1 n'est pas configuré.
- `/api/state` synchronise l'état via D1.
- Le schéma contient une table `app_state` (snapshot JSON), et un modèle relationnel cible avec `entries`, `ingredients`, `entry_ingredients`, `entry_steps`, `entry_relations`, `tags` et `entry_tags`.
- Les types d'entrée connus : recipe, preparation, ingredient, technique.
- Les statuts SQL présents : draft, tested, validated. Vérifier leur usage réel dans l'interface avant de les étendre.

Le README indique que les fiches de référence sont ajoutées de manière additive au chargement ; les recettes et préparations personnelles ne doivent pas être écrasées. Les listes d'ingrédients et de techniques sont dédupliquées par nom.

## État récent connu
Dernier commit repéré le 2026-11-28 via GitHub :
- `2471bcf9fe07165383ef2dff1729b8327b725e8e` — `Link personal ramen bowls from preparation fiches` (2026-11-15).
Autres commits récents :
- `dfe3d59016644cdd1303df497d2aeb0ce9294687` — correction navigation mobile et canonicalisation du bouillon jambon-chorizo.
- `681c7bb65d49faddbb824c9e6bd0fb57f15bf239` — priorité à l'ouverture des cartes recette et préparation.
- `9a7fbc5a97fc37a9ccb427b117b185054a5af971` — empêche le démarrage hors ligne d'écraser D1.
- `0d83da67c87f6ad21c0a08d1edfdd0e1ce12ed4c` — persistance de la déduplication des bouillons et protection du fallback D1.

L'Alpha initiale comptait 4 recettes, 11 préparations, 10 ingrédients et 8 techniques au moment du lancement ; ce décompte est historique, pas un inventaire actuel.

## Sécurité alimentaire
Le README rappelle que bouillons, viandes, œufs et huiles aromatisées maison sont périssables. Refroidir rapidement, répartir les volumes importants en contenants peu profonds, réfrigérer sans délai, respecter la chaîne du froid et congeler les portions non utilisées rapidement. Les huiles contenant ail ou aromates frais ne doivent pas être conservées à température ambiante. Les durées doivent être établies selon le procédé, l'hygiène et les recommandations sanitaires applicables.
Référence belge déjà indiquée dans le README : SPF Santé publique, « Cinq clefs pour des aliments plus sûrs ».

## À vérifier à la reprise
- Inventaire réel de la bibliothèque et cohérence des catégories.
- Modèle de données effectivement utilisé par l'interface et éventuel écart avec le modèle relationnel cible.
- État réel de D1 et comportement du mode hors ligne.
- URL Pages et dernier déploiement.
- État actuel des fiches de bols personnels et de leurs relations aux fiches de préparation.