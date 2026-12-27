---
title: Programmer l’équipement
description: Créez le programme d’une pompe Jecod dans l’éditeur, copiez-le depuis ou vers d’autres pompes, enregistrez-le, partagez-le et vérifiez que la pompe l’a pris.
section: Cora Mobile
reviewed: 2026-12-23
order: 14
group: Equipment
---

Cette page explique comment donner à une pompe Jecod un **programme journalier** : un ensemble de périodes, chacune avec sa propre intensité, qui se répète tous les jours. Ouvrez-le depuis **Appareils** → touchez la pompe.

Les lampes et pompes d’autres marques gardent leurs programmes sur leurs propres pages : [EcoTech](/help/mobile-ecotech), [Hydor](/help/mobile-hydor), et les ReefDose de Red Sea dans [Contrôler votre équipement](/help/mobile-device-control#red-sea).

![La page d’une pompe Jecod dans Cora Mobile avec son programme](img/mobile-schedules.webp "Mode nourrissage et Mode manuel, ce que fait la pompe en ce moment, puis son programme avec le graphique de la journée.")

## Manuel, ou Programme {#same-all-day-or-schedule}

La page de la pompe a deux boutons en haut, **Mode nourrissage** (*10 min*) et **Mode manuel** (*choisir une vague et une vitesse*). En dessous se trouve la carte **En ce moment** : l’interrupteur, un anneau de vitesse, ce qui tourne, jusqu’à quand, ce qui vient ensuite, et **Régler la vitesse**. Vient ensuite la carte **Programme** : un état comme **En marche**, un bouton d’actualisation, **Programmes** et **Modifier le programme**, le graphique de la journée et une tuile par bloc.

Une pompe fonctionne dans l’un de ces deux modes :

- **Manuel** tourne à une seule intensité en continu.
- **Programme** suit un programme journalier fait de périodes.

Pour changer, touchez **Mode manuel** et choisissez **Manuel** ou **Programme** en haut du panneau. Celui qui fonctionne est marqué *· en cours*. Les réglages de vague et de vitesse sont sous **Manuel**. Tant que le mode manuel tourne, la carte Programme indique **Mode manuel · programme en pause**, et **Retour au programme** vous y ramène au programme.

Pendant que le programme tourne, l’anneau montre la vitesse de son bloc le plus fort, et le texte à côté le bloc en cours. En manuel, l’anneau montre la vitesse de la pompe.

**Régler la vitesse** change tout le programme, même en mode manuel. Vous réglez la vitesse du bloc le plus fort, et les autres blocs sont ajustés dans la même proportion, dans les limites de la pompe. Touchez **Appliquer** et Cora écrit le nouveau programme dans la pompe.

Cora envoie votre choix directement à la pompe quand votre téléphone est sur son réseau. Sinon, il passe par le Cora Max de l’aquarium. Une pompe Bluetooth doit être à portée. Tant qu’elle ne l’est pas, votre choix ne change que ce que vous voyez à l’écran.

Une pause nourrissage sort la pompe de son programme pendant un moment, et sur votre téléphone le programme ne reprend que tant que la page de la pompe reste ouverte. Voir [Pause nourrissage](/help/mobile-device-control#jecod-feeding).

## L’éditeur de programme

Pour changer le programme d’une pompe Jecod (Jebao), ouvrez sa page et touchez **Modifier le programme** sur la carte Programme. Toucher la tuile d’un bloc ouvre l’éditeur sur ce bloc.

L’éditeur comprend les parties suivantes.

En haut : le bouton de fermeture, **Annuler**, **Rétablir** et le menu ⋮.

Le graphique montre toute la journée de 0 à 24 heures. La hauteur d’un bloc correspond à son intensité, et vous pouvez faire glisser ses bords.

En dessous se trouve le bloc choisi. Passez au bloc précédent ou suivant, ajoutez-en un ou supprimez-le, et réglez son début et sa fin. Plus bas, vous choisissez sa vague et ses réglages.

Touchez **Appliquer** en bas pour envoyer le programme à la pompe. Cora écrit toute la journée d’un coup. S’il n’y parvient pas, l’éditeur en donne la raison et garde vos modifications. Si vous fermez l’éditeur avant, Cora demande d’abord *Abandonner ces changements ?*

Le menu ⋮ contient **Copier depuis une autre pompe**, **Anti-sync depuis**, **Copier vers d'autres pompes**, **Charger…** et **Enregistrer sous…**.


Une pompe Hydor Koralia Wi-Fi utilise le même éditeur, avec des plages à l’heure ou à la demi-heure qui se répètent chaque jour. La pompe ne fait que recevoir des commandes : sa page affiche donc le programme que Cora a envoyé en dernier, pas ce que la pompe indique. Voir [Pompes Hydor](/help/mobile-hydor#schedule).

:::warning Appliquer écrit le programme dans l’appareil
Quand vous touchez **Appliquer** dans l’éditeur ou dans **Régler la vitesse**, Cora envoie le programme à l’équipement, qui l’exécute avec sa propre horloge. Il continue de tourner, que Cora puisse le joindre ou non.
:::

## Copier un programme d’une pompe à l’autre {#copying-a-program-between-pumps}

Si plusieurs pompes doivent se comporter de la même façon, créez un programme et copiez-le. Vous pouvez copier dans les deux sens, et rien n’est envoyé avant que vous touchiez **Appliquer**.

- **Copier depuis…** (sous **Programmes** ; dans le menu ⋮ de l’éditeur, c’est **Copier depuis une autre pompe**) reprend le programme d’une autre pompe de brassage, sur n’importe lequel de vos aquariums : une pompe Jecod ou Hydor. Chaque période reçoit le mode le plus proche dont dispose cette pompe, les vitesses sont limitées à ce qu’elle peut faire, et **Ce qui change sur cette pompe** liste chaque changement. **Charger dans l’éditeur** place la copie dans l’éditeur de cette pompe, où vous pouvez l’ajuster puis toucher **Appliquer**. Une pompe dont Cora n’a pas encore lu le programme est grisée, avec la raison.
- **Copier le programme vers…** donne la journée de cette pompe à d’autres pompes de n’importe lequel de vos aquariums (Jecod ou Hydor), chacune listée sous la forme *Aquarium · Pompe*. Cochez les pompes et touchez **Vérifier**. Rien n’est encore envoyé. **Vérifier les copies** liste chaque pompe avec son état, **Non enregistré**, **Enregistré sur la pompe** ou **Échec** avec la raison, et le nombre de changements qu’elle reçoit. **Ouvrir l'éditeur** ouvre l’éditeur propre de cette pompe sur la journée copiée, avec son propre **Appliquer**, qui l’envoie à cette pompe seulement. Si un enregistrement échoue, le brouillon est gardé pour que vous puissiez réessayer. Si vous partez alors que certaines pompes ne sont pas enregistrées, Cora demande d’abord *Abandonner les copies non enregistrées ?*

## Garder et partager un programme

Une fois que vous avez un programme qui vous plaît, vous n’avez pas à le refaire.

- **Enregistrer le programme sous…** le garde sous un nom. **Programmes enregistrés…** le retrouve plus tard : **Charger dans l’éditeur** l’ouvre dans l’éditeur, et **Appliquer** l’envoie. Dans le menu ⋮ de l’éditeur, ces deux choix s’appellent **Enregistrer sous…** et **Charger…**.
- **Partager ce programme** le transforme en code court. **Coller un code de programme…** charge dans l’éditeur un code qu’on vous a envoyé, et rien n’est envoyé avant que vous touchiez **Appliquer**. C’est une fonction de Cora Mobile. Le code ne contient que le programme. Il ne donne à personne l’accès à votre compte.

## Loin du réseau de la pompe

Quand votre téléphone n’est pas sur le réseau de la pompe, Cora Mobile passe par le Cora Max de l’aquarium. Quelques points fonctionnent différemment.

- Dans le panneau **Mode manuel**, **Manuel** et **Programme** changent le mode de la pompe par ce Cora Max.
- Une modification du programme que vous envoyez ne passe que si ce Cora Max a joint la pompe dans la dernière heure. Sinon, le programme vous le dit, et vous ne pouvez pas le changer d’où vous êtes.
- **Copier le programme vers…**, **Enregistrer le programme sous…**, **Programmes enregistrés…**, **Partager ce programme**, **Coller un code de programme…** et **Copier depuis…** demandent que votre téléphone soit sur le réseau de la pompe. En attendant, ils sont grisés et le menu vous explique pourquoi.

Sans Cora Max à l’aquarium, vous ne pouvez changer une pompe que lorsque votre téléphone est sur son réseau. Plus de détails dans [Connecter votre équipement](/help/mobile-connections#local-only).

Une pompe Bluetooth n’est joignable que depuis un téléphone proche. Restez à portée pour changer son mode, modifier son programme ou utiliser l’un de ces éléments de menu.

## Appliquer un programme

Vous pouvez donner à une pompe un programme enregistré en une seule étape, sans recréer les périodes. Ouvrez la pompe, touchez **Programmes** sur la carte **Programme** et choisissez **Programmes enregistrés…**. La liste contient tous les programmes enregistrés pour cet aquarium, y compris ceux créés sur une autre pompe. Choisissez-en un et touchez **Charger dans l’éditeur**. Vérifiez-le dans l’éditeur, puis touchez **Appliquer**. Il remplace toute la journée de la pompe.

## Vérifier que c’est passé

Après avoir appliqué le programme, la page de l’appareil affiche le programme que la pompe exécute. S’il ne correspond pas à ce que vous avez enregistré, le changement n’est pas passé. Vérifiez que l’appareil est joignable et réessayez.
