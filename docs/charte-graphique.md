# Loum Natura

Charte graphique de l'application Loum Natura, tirée du site [loum-bienetre.fr](https://www.loum-bienetre.fr/) de Charlotte Lluch Bosca (Loum, doula et naturopathe, Millau). Relevé fait le 29/11/2026 sur le code du site (feuilles de style et styles calculés), son logo et ses photos.

Version visuelle (palette, styles, aperçus des composants) : [charte Loum Natura](https://claude.ai/artifact/2BrMYuEBeRDtyEZZKkVXnH) (privée). Les jetons techniques sont dans [design/](../design).

Chaque valeur est marquée **relevée** (présente telle quelle sur le site) ou **proposée** (ajoutée pour les besoins d'une application, dans l'esprit du site). Les valeurs des titres et du texte du site ont été réduites pour un écran d'application ; l'échelle d'origine est rappelée plus bas.

## L'esprit Loum

Le site dit : « Ici on prend le temps de se regarder, de vibrer, de se faire du bien, de s'aimer et de célébrer la vie. » La marque est douce, féminine, lumineuse et sobre :

- **Peu de couleurs.** Un taupe chaud, des gris, beaucoup de blanc et de crème. La couleur vient des photos, pas de l'interface.
- **Un serif élégant pour les titres** (Playfair Display), **une linéale fine pour le texte** (Raleway), toujours en graisse normale pour les titres.
- **De l'air.** Textes centrés dans les blocs de présentation, sections séparées par de grands espaces et par l'alternance blanc / crème.
- **Des formes simples.** Boutons à coins légèrement arrondis (8 px), photos carrées sans bordure ni ombre, aucun dégradé.

## Le ton

- Le site tutoie majoritairement (« Je te répondrai avec plaisir », « Racontes-moi ») mais vouvoie sur certaines pages (contact, cartes cadeaux). **Dans l'application, choisir une seule forme** et s'y tenir : le tutoiement est le plus fidèle au site pour l'espace des personnes accompagnées ; l'interface de la praticienne peut rester neutre (infinitifs : « Ajouter une note »).
- Phrases courtes, chaleureuses, au présent. Mots du site à réutiliser : *prendre le temps*, *se faire du bien*, *bien-être*, *vitalité*, *énergie*, *le corps, le cœur, le mental, l'être*.
- Mise en valeur par l'italique (« le respect de leur *nature* et de leur *singularité* ») et par le gras dans le texte courant.
- Boutons en capitales sur le site (« LET'S GO », « PRENONS LE TEMPS D'ÉCHANGER »). On garde les capitales, avec des libellés qui disent l'action : « ENREGISTRER LA SÉANCE » plutôt que « LET'S GO ».
- Pas d'émojis dans l'interface.

## Logo

Le logo est typographique : **LOUM** en capitales serif, sur une ligne, avec la signature **L'ART D'ÊTRE SOI** en petites capitales linéales très espacées, encre gris foncé (`encre-logo`, #41403F) sur fond crème (`fond-logo`, #F9F6F0). Dans l'en-tête du site, il apparaît en blanc sur la photo d'accueil, accompagné de « DES FEMMES QUI RAYONNENT ».

- Seule version disponible : l'icône du site (PNG 192 × 192 px, groupe Logos). **Il faut récupérer le fichier source (SVG ou PNG haute définition) auprès de Charlotte** avant toute production.
- Pour l'application : « LOUM » en Playfair Display + « NATURA » ou la signature en `etiquette` (capitales espacées). À valider avec Charlotte : faut-il un logo propre à Loum Natura ou reprendre celui de Loum ?
- Ne pas déformer, ne pas colorer en pivoine ou sauge, ne pas poser sur une photo chargée sans voile sombre.

## Couleurs

### Relevées sur le site

| Jeton | Valeur | Rôle sur le site |
|---|---|---|
| `taupe` | #5E5A56 | Titres h1 à h4, liens, fond des boutons |
| `encre` | #464646 | Texte courant, petits titres |
| `encre-douce` | #6C6C6C | Accroches, texte secondaire |
| `fond` | #FFFFFF | Fond principal |
| `fond-creme` | #F6F3E8 | Sections alternées, pied de page |
| `fond-gris` | #F2F2F2 | Sections neutres |
| `bordure` | #E1DEDB | Filets |
| `encre-logo` / `fond-logo` | #41403F / #F9F6F0 | Logo |

### Proposées, tirées des photos

Le site n'a pas de couleur d'accent : ses touches de couleur viennent des photos (Kateline Durand). Une application a besoin de quelques repères de couleur, d'où ces teintes prélevées dans les images du site :

| Jeton | Valeur | Origine | Usage |
|---|---|---|---|
| `pivoine` | #B34F50 | Pivoines du bloc « Racontes-moi » | Accent rare : élément actif, rappel important |
| `sauge` | #5D5E45 | Pull vert, feuillage | Plantes, hygiène de vie, graphiques |
| `caramel` | #8A6544 | Bois, lumière chaude | Alimentation, graphiques |
| `sable` | #CFC4B1 | Lin, bois clair | Décor seulement, jamais de texte |

### Proposées pour les états

`succes` #4F6B4A, `attention` #8A5E12, `erreur` #A2453B, `info` #4A6478. Toujours avec une icône ou un mot, jamais la couleur seule.

### Règles

- Proportions : environ 70 % de blanc et crème, 20 % de gris et taupe (texte), 10 % au plus d'accents.
- Un écran n'utilise qu'un accent à la fois.
- Contrastes vérifiés (WCAG AA, 4,5:1 pour le texte) : `taupe` sur blanc 6,8:1, `encre` sur crème 8,5:1, `encre-douce` sur crème 4,7:1, `pivoine` sur blanc 5,1:1. Tous les couples du thème sombre dépassent 5,7:1.
- Le thème sombre est **proposé** (le site n'en a pas) : fond brun très foncé, textes crème, taupe éclairci en `#D8CFC0`.

## Typographie

Deux familles Google Fonts, gratuites, déjà utilisées par le site :

- **Playfair Display** (400 et 400 italique) pour les titres et les citations. Les titres ne sont jamais en gras.
- **Raleway** (400 et 700) pour le texte, les boutons, les champs.

Échelle relevée sur le site (ordinateur) : h1 70 px, h2 50 px, h3 36 px, h4 28 px, h5 22 px, h6 18 px, texte 20 px (interligne 1,5), boutons 18 px ; le site réduit tout à 87,5 % sur tablette et mobile. Pour l'application, l'échelle est resserrée (voir les styles `affiche` à `etiquette`) : texte à 16 px, titres de 22 à 40 px.

## Espacements, formes, ombres

- Grille de **8 px** (relevée sur le site), jetons `espace-1` à `espace-7`.
- Arrondis : `arrondi-md` 8 px pour boutons et cartes (relevé), `arrondi-pilule` pour filtres et menu (relevé), `arrondi-sm` 4 px pour les champs.
- Le site est plat : pas d'ombre sauf pour ce qui flotte (`ombre-douce`, proposée).

## Composants

- **Bouton** : principal plein `taupe`, texte blanc en capitales, 8 px d'arrondi, comme « LET'S GO » sur le site. Secondaire en contour taupe. Discret : texte taupe souligné.
- **Carte** : image carrée en haut, titre en Playfair centré, texte court, bouton, comme les cartes « Célébrations / Maternité / Rebozo ».
- Champs de saisie, listes, onglets : à construire avec les mêmes jetons quand la pile technique sera choisie (web ou mobile).

## Images

- Photos lumineuses, tons chauds et naturels, grain doux, beaucoup de crème et de blanc : visages et corps de femmes, mains, tissus (rebozo), fleurs (lys, pivoines, monnaie-du-pape), lin.
- Les photos du site sont de **Kateline Durand** : les réutiliser dans l'application suppose son accord et la mention du crédit.
- **Aucune photo de personne accompagnée** dans l'application ni dans le dépôt (données de santé).
- Icônes : le site n'en a presque pas (Instagram, mail, téléphone en blanc). Proposé : un jeu d'icônes au trait fin (1,5 px), coins arrondis, couleur `taupe`.

## Ce qui n'a pas pu être relevé

- Le fichier source du logo (seule l'icône 192 px est en ligne).
- Une couleur d'accent officielle : le site n'en a pas, les accents ci-dessus sont des propositions.
- Les intentions de Charlotte : cette charte décrit ce que le site montre. À relire avec elle.
