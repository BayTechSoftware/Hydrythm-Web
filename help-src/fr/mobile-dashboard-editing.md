---
title: Modifier votre tableau de bord
description: Ajoutez, déplacez, redimensionnez et retirez des widgets, choisissez les styles de tuile et les modèles de départ, et modifiez un tableau de bord Cora Max.
section: Cora Mobile
reviewed: 2026-12-22
order: 8
group: Your dashboard
twin: max-dashboard-editing
---

L’éditeur de tableau de bord définit quels widgets apparaissent sur le tableau de bord d’un aquarium et comment ils sont disposés. Chaque aquarium a sa propre disposition, et elle suit votre compte sur tout téléphone où vous vous connectez.

## Ouvrir l’éditeur {#opening-the-editor}

Touchez **Modifier le tableau de bord**, à côté du titre **Paramètres**. Si vous avez masqué **Paramètres**, le bouton est en bas du tableau de bord. L’éditeur s’ouvre sous le nom **Modifier le tableau de bord**, avec l’indication **Appuyez longuement sur une tuile pour la déplacer. Appuyez pour la configurer.**

![L’écran Modifier le tableau de bord dans Cora Mobile](img/mobile-edit.webp "Les colonnes en haut, puis les sections, puis chaque tuile avec son nom et son type. Touchez une croix rouge pour la retirer.")

## Choisir le nombre de colonnes {#setting-the-column-count}

Choisissez **2**, **3** ou **4** à côté de **COLONNES** en haut de l’éditeur. La grille s’allonge vers le bas à mesure que vous ajoutez des widgets, et le tableau de bord défile.

| Colonnes | À utiliser quand |
|---|---|
| 2 | Vous suivez peu de paramètres et voulez de grandes tuiles |
| 3 | Le réglage par défaut. Convient à la plupart des aquariums |
| 4 | Vous voulez une vue serrée, ou vous avez un grand téléphone |

## Ajouter un widget {#adding-a-widget}

1. Touchez **Ajouter une tuile** sous la grille, ou touchez une case vide.
2. Dans **Ajouter une tuile**, choisissez son genre. Le tableau ci-dessous les liste.
3. Choisissez le paramètre, la prise ou l’appareil.
4. Pour un paramètre, choisissez son apparence : **Essentiel**, **Plage**, **Tendance**, **Variation**, **Détaillé**, **Jauge**, **Graphique** ou **État**. La [Référence des widgets](/help/mobile-widgets) décrit chacune.

| Dans **Ajouter une tuile** | Ce que vous obtenez |
|---|---|
| **Paramètre** | Un seul paramètre |
| **Combiné** | Plusieurs mesures dans une tuile |
| **Dosage** | Vos têtes de dosage dans une tuile, quand l’aquarium en a |
| **Prise** | Une prise, comme une prise Apex |
| **ReefBeat**, **Trident**, **DŌS**, **Jecod** | Une tuile pour cet équipement |
| **Éclairage**, **Pompe de brassage**, **Pompe**, **Écumeur**, **Doseur** | Tous les appareils de ce genre sur l’aquarium, quelle que soit la marque. Une ReefDose ou un doseur Jecod est sous **Doseur** |

La plupart des lignes d’équipement n’apparaissent que si l’aquarium a cet équipement.

Vous ne voyez que les paramètres de l’aquarium. Un paramètre sans source apparaît dès que vous connectez un équipement qui le mesure, ou que vous notez une mesure à la main.

La grille contient jusqu’à 20 lignes. Quand elle est pleine, Cora indique **Le tableau de bord est plein : retirez une tuile d’abord.** Un graphique a besoin de deux cases libres côte à côte.

Une prise Meross s’ajoute avec **Prise**. Elle a sa propre tuile avec le nom de la prise, **Allumée** ou **Éteinte**, son prochain horaire et un bouton d’alimentation. Touchez la tuile pour ouvrir la page de la prise. Le bouton d’alimentation commute réellement la prise : vérifiez d’abord de laquelle il s’agit.

Avec au moins deux lampes de la même marque dans l’aquarium, **Ajouter une tuile** propose aussi des tuiles de groupe : **Toutes les lampes ATI**, **Toutes les lampes GNC**. Une tuile de groupe ouvre la page de ce groupe.

Quand vous retirez un appareil d’un aquarium, ses tuiles quittent le tableau de bord toutes seules, sur votre téléphone et sur chaque Cora Max de cet aquarium. Une tuile dont l’appareil a disparu affiche **Cet appareil n'est plus dans cet aquarium** et n’ouvre rien.

## Disposer les widgets {#arranging-widgets}

- Pour déplacer un widget, gardez le doigt dessus, puis faites-le glisser. Les autres se réorganisent autour.
- Pour retirer un widget, touchez la croix rouge dans son coin, ou touchez le widget puis **Retirer**. Touchez **Annuler** dans le message pour le récupérer.
- Pour changer les réglages d’un widget, touchez-le.

## Réglages du widget {#widget-settings}

Touchez un widget dans l’éditeur pour ouvrir ses réglages. Selon le widget, vous pouvez régler :

| Réglage | Concerne |
|---|---|
| **Type** | Widgets de paramètre : l’un des cinq styles de nombre, **Jauge**, **Graphique** ou **État**. Tuiles **Combiné** : les mesures affichées |
| **Chauffage et refroidissement** | La tuile combinée **Température** : ce qu’est chaque prise, ou **Masqué** |
| Têtes de dosage | La tuile **Dosage** : faites glisser pour les ordonner, désactivez une tête pour la masquer |
| **Paramètre** | Widgets de paramètre : le paramètre affiché |
| La prise ou l’appareil | Tuiles de prise et d’équipement : celle ou celui qui est affiché |
| **Afficher le reste en** | Tuiles de doseur : **Jours** ou **Millilitres (mL)** |
| **Largeur** | **1×** ou **2×**. Les tuiles **Combiné** et **Dosage** peuvent être aussi larges que le tableau de bord, et une caméra aller jusqu’à **3×**. Les tuiles graphique et combinées font au moins 2 de large |
| **Hauteur** | Tous les widgets : **1×** ou **2×** |
| **Plage de temps** | Graphique : 1 h, 6 h, 24 h, 7 j, 30 j ou 1 an |

Touchez **Terminé** pour garder les réglages, ou **Retirer** pour enlever le widget.

Un widget n’a pas d’étiquette, de source ni de plage à lui. Sa plage d’alerte vient des seuils d’alerte de l’aquarium : faites un appui long sur le widget dans le tableau de bord, ou voyez [Alertes et seuils](/help/mobile-alerts). La source suivie par un paramètre se règle par aquarium dans l’[Association des paramètres](/help/mobile-probes).

## Modèles de départ {#starter-layouts}

Touchez **Modèles de départ** sous la grille, choisissez **Vue d’ensemble**, **Chimie** ou **Minimal**, puis touchez **Utiliser ce modèle**.

Il remplace vos tuiles de mesure et passe le tableau de bord à 2 colonnes. Vos tuiles d’appareils et de prises restent, sous les nouvelles. Rien n’est conservé tant que vous n’avez pas touché **Enregistrer**.

## Sections {#dashboard-sections}

Sous **Sections**, en haut de l’éditeur, vous pouvez faire glisser **Aujourd’hui**, **Paramètres** et **Plus pour cet aquarium** dans un autre ordre, et désactiver une partie pour la masquer. **Caméras** figure aussi dans la liste. **Plus pour cet aquarium** peut être déplacé, mais pas désactivé. C’est le chemin vers votre journal, votre population, l’entretien et plus encore.

## Enregistrer {#saving}

Touchez **Enregistrer** pour garder la disposition. Pour abandonner vos changements, touchez l’icône de fermeture. Si vous avez changé quelque chose, Cora demande **Abandonner les modifications ?** Touchez **Abandonner**, ou **Continuer à modifier** pour revenir.

Un tableau de bord a besoin d’au moins une tuile pour être enregistré. L’éditeur du téléphone n’a pas de designs enregistrés. Les mesures, l’historique et les entrées du journal sont stockés à part de la disposition : modifier un tableau de bord ne peut donc jamais les effacer.

## Modifier le tableau de bord Cora Max {#editing-the-cora-max-dashboard}

Vous modifiez le tableau de bord Cora Max à part, depuis **Appareils →** votre Cora Max **→ Disposition du tableau de bord**, sur la carte de l’aquarium. Il utilise une grille fixe qui ne défile pas, et rien n’arrive sur Cora Max tant que vous ne touchez pas **Enregistrer et publier**.

Cet éditeur liste aussi vos prises Meross par leur nom. Sur Cora Max, la tuile montre le nom, **Allumée** ou **Éteinte**, le prochain horaire et un bouton pour les programmes de la prise. Voir [Modifier le tableau de bord Cora Max](/help/max-dashboard-editing).

Cet éditeur a trois atouts que le tableau de bord du téléphone n’a pas :

- **Mes tableaux de bord** garde jusqu’à 30 designs enregistrés sur votre compte. N’importe quel Cora Max du compte peut en charger un. Les tuiles que la cible ne peut pas remplir sont listées sous **Laissées de côté :** avant le chargement.
- **Modèles** ouvre **Modèles de tableau de bord** : **Vue d'ensemble**, **Équipement**, **Caméra** (si l’aquarium a une caméra) et **Paramètres**. C’est ouvert avec tous les forfaits et n’utilise pas l’IA.

- **Concevoir avec l'IA**, avec un forfait payant ou pendant l’essai, propose une disposition complète à partir de ce que l’aquarium remonte et a associé. Vous pouvez créer 5 designs par aquarium et par jour.

Le fonctionnement de chacun est expliqué dans [Modifier le tableau de bord Cora Max](/help/max-dashboard-editing).
