---
title: Groupes de lampes, carte de lumière et disposition
description: Regroupez des lampes de toute marque, voyez le PAR et le spectre de tout l’aquarium sur la carte de lumière, placez chaque lampe et étalonnez l’estimation avec un PAR-mètre.
section: Cora Mobile
reviewed: 2026-11-29
order: 23
group: Equipment
twin: max-device-control
---

Cette page traite de quatre choses pour les lampes d’un aquarium : les groupes de lampes, la carte de lumière, la disposition des lampes et l’étalonnage avec un PAR-mètre. Chaque marque a sa propre page : [EcoTech](/help/mobile-ecotech#radion), [GNC](/help/mobile-gnc) et [ATI Straton X](/help/mobile-straton). Les mêmes fonctions sur l’écran mural sont dans [Contrôler l’équipement depuis Cora Max](/help/max-device-control#light-groups-and-map).

## Groupes de lampes {#light-groups}

Un groupe de lampes est un ensemble nommé de lampes d’un même aquarium. Les lampes peuvent être de n’importe quelle marque, et le groupe s’affiche sur le tableau de bord comme une seule tuile. Vous créez un groupe là où vous choisissez une lampe pour une tuile.

### Créer un groupe {#make-a-light-group}

1. Dans l’éditeur du tableau de bord, touchez **Ajouter une tuile**, puis **Éclairage** (voir [Modifier votre tableau de bord](/help/mobile-dashboard-editing)).
2. En haut de la liste, touchez **Nouveau groupe de lampes**.
3. Saisissez un **Nom du groupe**. Il peut avoir jusqu’à 40 caractères.
4. Sous **Lampes de ce groupe**, cochez les lampes. Un groupe demande au moins deux lampes et en contient jusqu’à 24. Tant que vous n’en avez pas coché deux, Cora dit *Choisissez au moins deux lampes.* Un réseau Radion est une seule entrée de la liste.
5. Touchez **Enregistrer le groupe**. La tuile affiche alors le groupe.

Si l’enregistrement échoue, Cora dit que le groupe n’a pas pu être enregistré et vous demande de vérifier la connexion puis de réessayer.

### Renommer, modifier ou supprimer un groupe {#edit-a-light-group}

Quand vous choisissez une lampe pour une tuile, les groupes sont listés en premier, chacun avec son nombre de lampes, par exemple *Lampes du récif (4)*. Touchez le crayon (**Modifier le groupe**) à côté d’un groupe que vous avez créé pour le renommer ou pour cocher et décocher ses lampes. **Supprimer le groupe** se trouve dans la même fenêtre. Supprimer un groupe ne touche pas à ses lampes. Une tuile qui affiche encore un groupe supprimé dit *Ce groupe de lampes a été supprimé.* Retirez cette tuile ou choisissez-lui une autre lampe.

Sur Cora Max, la suppression d’un groupe demande d’abord confirmation, comme sur votre téléphone.

### Groupes ATI lus sur les lampes {#ati-light-groups}

Reef Pilot peut regrouper des lampes ATI Straton X. Quand deux lampes ou plus de l’aquarium indiquent le même groupe, Cora les liste comme **ATI Straton X, groupe 1**, **ATI Straton X, groupe 2** et ainsi de suite. Cora lit ces groupes sur les lampes, ils n’ont donc pas de crayon : vous ne pouvez ni les renommer ni les supprimer dans Cora. Une lampe avec un ancien firmware peut ne pas indiquer son groupe. Créez alors un groupe à vous. Si un groupe que vous avez créé contient exactement les lampes d’un groupe ATI, seul le vôtre est listé.

### Ce qu’ouvre une tuile de groupe {#light-group-tile}

La tuile affiche le nom du groupe et son nombre de lampes. Touchez-la pour ouvrir la page du groupe.

- Un groupe d’une seule marque ouvre la page Lampes de cette marque avec seulement les lampes du groupe. **Tout l’aquarium** y agit sur le groupe seul.
- Un groupe de plusieurs marques ouvre une page avec le nom du groupe et une ligne par marque, par exemple *ATI dans ce groupe (2)*, *GNC dans ce groupe (1)*. Une ligne ouvre la page Lampes de cette marque avec seulement les lampes du groupe de cette marque, et **Tout l’aquarium** y agit sur ces lampes ensemble. Chaque réseau Radion du groupe garde sa propre ligne.

## La carte de lumière {#light-map}

La carte de lumière estime le PAR et le spectre en tout point de l’aquarium. Elle utilise le programme de chaque lampe à l’heure affichée, l’endroit où chaque lampe est suspendue et la taille de l’aquarium.

**Ouvrez-la** avec **Carte de lumière** (un cube) sur la page d’une lampe Radion, GNC, ATI. Sur le téléphone, vous voyez l’aquarium en 3D.

Pour ouvrir la carte de lumière :

1. Ouvrez **Appareils**, puis une lampe Radion, GNC, ATI, ou un groupe de lampes. Dans un groupe de plusieurs marques, touchez la ligne d’une marque.
2. Touchez **Carte de lumière**.
3. Touchez un endroit de l’aquarium, ou utilisez les curseurs sous **Point** : **Depuis la gauche**, **Depuis l’arrière** et **Profondeur**.
4. Pour voir la journée, touchez le bouton de lecture (**Lire la journée**) ou faites glisser le curseur de l’heure. **Maintenant** revient à l’heure actuelle.

**Ce qu’elle montre :**

- Une mention en haut : **Estimation · non calibrée**, **Estimation · positions des lampes supposées**, **Estimation · modifié depuis l’étalonnage**, **Estimation · une lampe s’acclimate**, ou **Étalonné le** avec une date (voir [Étalonner avec un PAR-mètre](#light-calibration)).
- **Bac** montre la taille et le verre d’après les réglages de votre aquarium. Touchez-le pour les changer là-bas. En dessous se trouvent **Positions des lampes** et **Calibrer avec un PAR-mètre**.
- L’aquarium en 3D, avec le PAR en nuage de points dans l’eau et les lampes au-dessus. Choisissez **3D**, **Coupe en long**, **Coupe en travers** ou **Vue du dessus**. Une coupe passe par le point choisi. Faites glisser pour faire tourner l’aquarium. Pour zoomer, pincez ou touchez + et −. **Réinitialiser la vue**, ou un double toucher, ramène la vue.
- **Intensité.** Déplacez le curseur pour voir la carte à une autre intensité. Le bouton **Programme** y revient. Rien n’est envoyé aux lampes.
- **Le point.** Le PAR à cet endroit, ce à quoi il convient (**Lumière faible** sous 50, **Bon pour les coraux mous** dès 50, **Bon pour les coraux mous et les LPS** dès 75, **Bon pour les LPS** dès 150, **Bon pour les SPS** dès 200), ce qu’apporte chaque lampe et un graphique du spectre. Touchez **Bandes** sous le graphique pour lire le rôle de chaque bande de couleur. Si une lampe n’a pas de données de spectre, Cora dit *Pas de données de spectre pour ... : PAR seulement.*
- **Afficher où le PAR atteint au moins.** Choisissez **Tout**, **Mous** (50), **LPS** (75), **SPS** (200) ou **Élevé** (350). Les points sous ce PAR sont masqués.
- **Vos coraux.** Les coraux que vous avez marqués sur la [carte des coraux](/help/mobile-stocking#coral-map) apparaissent ici avec leur nom et leur PAR.

Les valeurs sont des estimations d’après les données publiées des lampes et la disposition, pas des mesures. Si aucune lampe n’est liée à l’aquarium, vous voyez *Aucune lampe n’est encore liée à cet aquarium.* Tant que vous n’avez pas indiqué où sont les lampes, Cora devine et affiche **Estimation · positions des lampes supposées**. Seules comptent les lampes au-dessus de l’aquarium (voir **Lampes au-dessus de cet aquarium** plus bas).

![La carte de lumière dans Cora Mobile, avec un point choisi et la vue de côté en dessous](img/mobile-light-map.webp "La carte de lumière à 14:16 : le PAR estimé dans l'aquarium, avec le PAR au point choisi.")

## Lire le spectre {#reading-the-spectrum}

Le spectre de la page d'une lampe et de la carte de lumière est **estimé à partir des réglages de votre lampe**. Rien n'est mesuré : il ne peut donc pas montrer une LED en panne ni une lampe vieillie. Une lampe pour laquelle Cora n'a pas de modèle n'affiche aucun spectre.

Le graphique montre des bandes de couleur nommées. Touchez une bande pour lire son rôle.

- **Le bleu roi et le cyan** sont les mieux étayés et favorisent la couleur fluorescente, avec une intensité suffisante.
- **Le violet** fait briller certains pigments à vos yeux. Rien de solide ne montre qu'il modifie le corail lui-même.
- **Le vert, l'ambre et le rouge** changent surtout l'aspect du bac à vos yeux.


## Positions des lampes {#light-layout}

Touchez **Positions des lampes** sur la carte de lumière. Les positions ne changent rien sur les lampes. Touchez **Appliquer** en haut quand vous avez fini. Si cela échoue, Cora dit *Impossible d’enregistrer la disposition. Vérifiez la connexion et réessayez.*

De haut en bas :

- **Bac.** La taille et le verre d’après les réglages de votre aquarium. Touchez-le pour les changer là-bas.
- **L’aquarium vu de dessus**, la vitre arrière en haut. Chaque lampe est une boîte portant son nom. Faites glisser une boîte pour déplacer la lampe, ou touchez-la pour la sélectionner. Les distances entre lampes voisines et jusqu’aux vitres sont indiquées en cm. Touchez une paroi pour passer de **Verre nu** à **Sombre** et inversement. Le verre nu renvoie la lumière dans l’aquarium. Une paroi peinte, noire ou couverte (le fond d’une péninsule, par exemple) ne le fait pas. Une paroi que vous n’avez pas réglée compte comme du verre nu.
- **Lampes au-dessus de cet aquarium.** Une pastille par lampe liée à l’aquarium. Désactivez une lampe qui n’éclaire pas cet aquarium, comme celle de la décantation ou du refuge. La carte l’ignore alors. Une lampe que vous réactivez et qui n’a pas encore de place commence au milieu de l’aquarium.
- **La lampe sélectionnée.** Son modèle et sa taille (vous choisissez un modèle seulement quand Cora ne reconnaît pas la lampe), **Depuis la gauche** et **Depuis l’arrière** (le centre de la lampe, en cm), **Au-dessus de l’eau** (de 0 à 60 cm) et **Rotation**, par pas de 5 degrés. Les curseurs ont des boutons − et +.
- **Entre les lampes.** L’espace libre entre les bords des lampes voisines. Le déplacer répartit les lampes régulièrement sur la longueur, dans leur ordre. Il apparaît quand deux lampes ou plus sont alignées. **Centrer et espacer régulièrement** les range en une fois.

Une disposition contient jusqu’à 12 lampes.

## Étalonner avec un PAR-mètre {#light-calibration}

La carte commence comme une estimation. Avec un PAR-mètre, vous pouvez l’ajuster à votre aquarium. Touchez **Calibrer avec un PAR-mètre** sur la carte de lumière.

1. Mesurez le PAR dans l’eau en quelques points. Les cercles sur le plan montrent les meilleurs endroits.
2. Sous **Où vous mesurez**, touchez sur le plan l’endroit où vous teniez le capteur.
3. **Prise à** est l’heure de la mesure. Laissez **Maintenant**, ou réglez-la avec − et +. Cora utilise les couleurs que vos lampes avaient à cette heure.
4. Réglez la **Profondeur du capteur** et, sous **Votre PAR-mètre affiche**, la valeur (avec − et +, ou touchez-la pour la saisir). À côté, Cora affiche **Estimation de Cora ici**.
5. Touchez **Ajouter la mesure**. Chaque mesure est enregistrée dès son ajout. Sous **Mesures**, les colonnes **Mesure**, **Avant**, **Après**, **Des autres** et **Écart** la comparent à l’ajustement. La corbeille retire une mesure de l’ajustement.
6. Vérifiez **Résultat** : l’écart de l’ajustement, et ce que donne chaque lampe par rapport à sa valeur publiée. Avec 4 mesures ou plus réparties sur le côté, Cora ajuste aussi la forme du faisceau. Si vous lisez *Cet ajustement n’est pas encore fiable*, vérifiez vos mesures.
7. Touchez **Appliquer**. Cora dit *Étalonnage enregistré.* et la carte indique maintenant **Étalonné le** avec la date.

**Supprimer l’étalonnage** revient à l’estimation propre de Cora.
