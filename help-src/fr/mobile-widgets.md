---
title: Référence des widgets
description: Tous les widgets du tableau de bord de Cora Mobile, des styles de nombre, jauges et graphiques aux tuiles combinées, de dosage, de prise et d’appareils.
section: Cora Mobile
reviewed: 2026-12-22
order: 9
group: Your dashboard
---

Un widget est une tuile de votre tableau de bord, et il affiche une seule chose. Cette page passe en revue chaque type et ce que vous pouvez y régler.

Vous ajoutez et disposez les widgets dans [l’éditeur de tableau de bord](/help/mobile-dashboard-editing). Touchez-y un widget pour ouvrir ses réglages : **Type** et **Paramètre** pour un paramètre, la prise ou l’appareil pour les autres, puis **Largeur** et **Hauteur**, et **Plage de temps** pour un graphique.

![La feuille de réglages d’un widget dans Cora Mobile](img/mobile-widget-config.webp "La moitié inférieure des réglages d’un widget : le paramètre, la largeur, la hauteur et la plage de temps, puis Retirer et Terminé.")

## Les types de widget {#the-widget-types}

| Type | Affiche |
|---|---|
| **Essentiel**, **Plage**, **Tendance**, **Variation**, **Détaillé** | Une mesure en chiffre, en cinq styles |
| **Jauge** | La mesure sur une échelle |
| **Graphique** | Une tendance sur une plage de temps que vous choisissez |
| **État** | La mesure en texte simple |
| **Combiné** | Plusieurs mesures dans une tuile |
| **Dosage** | Vos têtes de dosage dans une tuile |
| **Prise** | Une commande à trois positions : Auto, Off, On |
| **Meross** | Une prise Meross : Allumée ou Éteinte et son prochain horaire |
| **ReefBeat** | Un appareil Red Sea, avec son propre résumé |
| **Module Apex** | Un module Apex installé, comme un Trident ou un DŌS |
| **Jecod** | Une pompe Jecod, avec son mode et son intensité |
| **Hydor** | Une pompe Hydor Koralia, avec ce que Cora a réglé en dernier |
| **Radion** | Une lampe EcoTech Radion, un réseau maillé Radion associé, une lampe GNC ou une lampe ATI Straton X |
| **Versa** | Un doseur EcoTech Versa, avec ses têtes |
| **Caméra** | Une vue en direct de l’une de vos caméras, jusqu’à trois colonnes de large et deux lignes de haut |

Les tuiles listées après **Prise** sont des tuiles d’**appareil**. Chacune appartient à un équipement plutôt qu’à un paramètre, et affiche ce que cet appareil remonte. Cora Max a aussi une tuile **Scène**, que vous ajoutez sur Cora Max. Voir [Modifier le tableau de bord Cora Max](/help/max-dashboard-editing).

Vous ne voyez ces tuiles qu’une fois l’appareil ajouté. Les tuiles Radion, Versa, Hydor, GNC et ATI s’ajoutent depuis **Éclairage**, **Pompe de brassage**, **Pompe**, **Écumeur** ou **Doseur** dans l’éditeur de tableau de bord. Une prise Meross s’ajoute avec **Prise**.

## Taille {#sizing}

**Largeur** et **Hauteur** peuvent chacune valoir **1×** ou **2×** : un widget fait donc une ou deux cases de large et une ou deux cases de haut. Les tuiles **Combiné** et **Dosage** peuvent être aussi larges que le tableau de bord. Une caméra peut faire jusqu’à **3×** de large. Les tuiles graphique et combinées font au moins deux cases de large.

## Ce qu’affiche un widget de paramètre {#what-a-parameter-widget-shows}

Une tuile de paramètre affiche le nom du paramètre et la dernière valeur. Une mesure dans la plage ne porte aucun avertissement. Une mesure à surveiller fait passer la tuile à l’orange ou au rouge et dit pourquoi, par exemple **Proche limite** ou **Au-dessus de la cible**. Voir [Couleurs](/help/mobile-dashboard#colours).

Dès qu’une mesure a plus de 15 minutes, la tuile affiche aussi son âge, comme `1 h` ou `2 j`. Plus de détails dans [Lire votre tableau de bord](/help/mobile-dashboard#how-to-read-a-parameter-widget).

Un widget de paramètre n’a pas de réglage de plage ni de source à lui. La plage vient des seuils d’alerte de l’aquarium (appui long sur le widget dans le tableau de bord), et la source de l’[Association des paramètres](/help/mobile-probes). Touchez le widget dans le tableau de bord pour voir tout son historique, chaque source qui le signale et votre plage d’alerte.

## Tuiles de nombre {#value}

Une tuile de nombre affiche la mesure en grands caractères. Choisissez un style :

| Style | Ce qui s’ajoute au chiffre |
|---|---|
| **Essentiel** | Rien. Juste la valeur et l’éventuel avertissement |
| **Plage** | Une barre qui situe la valeur par rapport à votre cible |
| **Tendance** | De combien elle a bougé et un petit graphique |
| **Variation** | La variation en grands caractères, et la valeur de départ |
| **Détaillé** | Un graphique plus grand avec le minimum, le maximum, la moyenne et la cible |

Les résultats de kit de test et de laboratoire sont comparés au test précédent. Les sondes et les testeurs automatiques sont comparés à la valeur d’il y a 24 heures.

Une petite tuile en montre moins. **Détaillé** demande une tuile de deux cases de large et deux de haut, et s’affiche comme **Tendance** quand la place manque. **Plage** s’affiche aussi comme **Tendance** quand il n’y a pas de plage. Sur une tuile étroite, comme sur un tableau de bord à 4 colonnes, vous ne voyez parfois que le nom, la valeur et l’unité.

## Jauge {#gauge}

Une jauge montre où se situe la valeur sur une échelle. Une grande tuile dessine un arc avec la valeur au milieu. Une petite tuile montre la valeur avec une fine barre en dessous. Des repères rouges apparaissent au bout de l’échelle quand la valeur est près de cette limite ou la dépasse. Sans plage, il n’y a pas de repère de valeur.

Utilisez-la pour les paramètres que vous gérez activement, comme l’alcalinité, le pH, la salinité ou la température.

## Graphique {#graph}

Un graphique est une mini-courbe sur une plage de temps que vous choisissez : 1 h, 6 h, 24 h, 7 j, 30 j ou 1 an. Il marque le point haut et le point bas et indique la valeur actuelle.

Pour un paramètre que vous testez (avec un Trident ou un kit de test), la courbe relie vos vrais tests. S’il n’y a qu’un test dans la période, la courbe part du test précédent, et il n’y a ni point haut ni point bas. S’il n’y a aucun test dans la période, ou rien d’antérieur à relier à un test unique, la tuile affiche **Collecte en cours…** à la place d’une courbe.

Utilisez-le pour tout ce qui bouge, comme le pH au fil de la journée, la température pendant une canicule ou l’alcalinité entre deux doses.

Un graphique fait toujours **au moins deux cases de large**. Une mini-courbe serrée dans une seule case ne vous apprend rien, donc l’éditeur ne vous laisse pas en créer une.

:::note Choisissez la plage adaptée au paramètre
Le pH oscille sur un cycle quotidien, donc 24 heures vous montrent le schéma. L’alcalinité évolue sur plusieurs jours, donc 7 ou 30 jours vous en disent bien plus.
:::

## État {#status}

Il affiche la mesure en texte simple. Quand elle demande un coup d’œil, il indique **Proche limite** ou **Hors plage**. Utilisez-le pour un paramètre qui n’a pas de plage de jauge utile.

## Combiné {#combined}

Une seule tuile pour plusieurs mesures. Touchez une mesure pour ouvrir son historique.

- **Chimie** : alcalinité, calcium et magnésium.
- **Nutriments** : nitrates et phosphates.
- **Température** : les dernières 24 heures, avec sous le graphique une ligne qui montre quand votre chauffage, votre refroidisseur ou votre ventilateur était en marche. Vérifiez sous **Chauffage et refroidissement**, dans les réglages de la tuile, que chaque prise est bien désignée.
- **pH et CO₂ ambiant** : les deux sur un seul graphique. La tuile est proposée quand l’aquarium mesure le CO₂ ambiant.

## Dosage {#dosing-tile}

Une seule tuile pour les têtes de dosage de l’aquarium, de votre Apex DŌS, de votre ReefDose ou de vos doseurs Jecod.

- Une barre pleine représente ce que la pompe déclare avoir distribué.
- Un repère noir montre où le programme devrait en être à cet instant.
- Une barre vide en pointillés veut dire que le doseur ne remonte pas ses distributions. Une dose prévue n’est jamais affichée comme distribuée.

Bleu veut dire conforme au programme, orange qu’il reste peu, et rouge une dose manquée, un récipient vide ou une panne. La tuile écrit la raison. Elle montre aussi la prochaine dose et ce qui reste quand le doseur les remonte.

La tuile ne montre que ce que le doseur remonte. Elle ne peut pas savoir si le liquide est bien arrivé dans l’aquarium : vérifiez donc vos récipients et testez votre eau comme d’habitude.

Dans les réglages de la tuile, vous pouvez ordonner les têtes et en masquer certaines.

## Prise {#outlet}

C’est un interrupteur à trois positions pour une prise, comme une prise Apex : **Auto**, **Off** et **On**. Vous choisissez la prise qu’il commande.

- **Auto** rend la prise à ce qui la pilote normalement. Ce peut être un programme, une règle ou le contrôleur auquel elle appartient.
- **Off** et **On** sont des forçages manuels. Ils restent en place jusqu’à ce que vous les changiez.

:::warning Les forçages manuels ne s’arrêtent pas tout seuls
Off veut dire éteint jusqu’à ce que vous remettiez sur Auto. Si vous éteignez une pompe de remontée pour travailler dans l’aquarium, remettez-la sur Auto quand vous avez fini. Cora ne le fera pas pour vous.
:::

## ReefBeat {#reefbeat}

C’est une seule tuile pour tout un équipement. Elle affiche le résumé propre de l’appareil plutôt qu’un seul paramètre, par exemple l’état et le réservoir d’un osmolateur, les têtes d’un doseur ou le nombre de jours restants d’un rouleau filtrant. Vous choisissez l’appareil qu’elle affiche.

Les appareils qui peuvent avoir une tuile dépendent de ce que vous avez connecté. Voir [Connecter votre équipement](/help/mobile-connections).

## Tuiles de doseur {#doser-tiles}

Une tuile de doseur (un DŌS Apex, un EcoTech Versa ou un ReefDose) affiche une ligne par tête. Un nom de tête n’est jamais réduit en dessous d’une taille lisible. Sur une tuile haute, la ligne prend deux lignes, avec le nom sur la première et ce qui reste sur la seconde, par exemple *40 j* et *2,8 L*. Sur une tuile basse, la ligne de détail disparaît et le nom reste lisible.

Choisissez ce qui vient en premier avec **Afficher le reste en** : **Jours** ou **Millilitres (mL)**. Une tête ReefDose sans nom propre est affichée avec le nom de l’appareil suivi de « tête » et de son numéro. Une tuile de doseur Jecod est en lecture seule et affiche le plan quotidien, car Jecod n’indique pas combien il reste dans le flacon.

Une base Versa avec plus d'une tête, comme une VX-4, peut être une seule tuile, comme un ReefDose. Dans l'éditeur, sous **Doseur**, choisissez l'entrée qui porte le nom de la base et son nombre de têtes, par exemple *Base Versa (4 têtes)*. La tuile affiche le nom de la base et une ligne par tête : ce qui reste, et ce que la tête a dosé aujourd'hui par rapport à son objectif, par exemple *5 / 12 mL*. L'objectif est le programme du jour de la tête. Un badge à côté du nom compte les têtes à vérifier. Touchez une tête pour ouvrir sa page.
