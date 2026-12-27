---
title: Lampes ATI Straton X
description: Associez une ATI Straton X à Cora, voyez le programme et les six canaux, lancez Tamisé, Photo ou Poissons, réglez les couleurs et pilotez-la à la voix.
section: Cora Mobile
reviewed: 2026-12-22
order: 20
group: Equipment
twin: max-device-control
---

L’ATI Straton X est une lampe récifale uniquement Bluetooth. Cora la lit et la commande par le Cora Max de l’aquarium : il faut donc un Cora Max près de la lampe. Commencez par **Appareils → Ajouter un appareil → ATI**.

## Ce qu’il vous faut {#what-you-need}

- Un Cora Max dans l’aquarium, près de la lampe. Le Cora Max lit la lampe en Bluetooth et lui transmet vos commandes. Sans lui, la ligne **ATI** affiche **Nécessite Cora Max** et reste grisée.
- Votre téléphone près de la lampe pendant l’ajout, avec le Bluetooth activé et l’autorisation Bluetooth pour Cora.
- L’application ATI Reef Pilot fermée sur tous les téléphones (voir ci-dessous).

## Ajouter une lampe {#adding-a-light}

1. Fermez d’abord l’application ATI Reef Pilot. La lampe n’apparaît que si rien d’autre n’y est connecté.
2. Allez dans **Appareils → Ajouter un appareil → ATI**.
3. Votre téléphone trouve la lampe par son nom. Choisissez-la.
4. Choisissez l’aquarium et donnez un nom à la lampe.

Une lampe appartient à un aquarium. Cora n’associe pas la lampe, ne la réinitialise pas, ne met pas son micrologiciel à jour et ne modifie pas ses réglages Wi-Fi.

Vous pouvez ajouter plusieurs lampes d’un coup. Cora ne demande un nom que si vous n’ajoutez qu’une seule lampe.

## La page de la lampe {#the-lights-page}

Sur le téléphone, la lampe a sa propre page avec les mêmes actions que sur le Cora Max. Elle affiche :

- Le programme du jour sous forme de graphique, et les six canaux : **UV**, **Bleu 1**, **Bleu 2**, **Blanc 1**, **Blanc 2** et **Rouge**.
- L’état : en ligne ou non, quand le Cora Max l’a lue pour la dernière fois, le modèle, le micrologiciel et l’adresse **MAC**, ainsi que les températures de **LED 1**, **LED 2** et du **Contrôleur**.
- Le curseur de **Luminosité**.
- **Modifier le programme** et **Programmes**.
- **Tamisé**, **Photo**, **Poissons** et **Couleurs**.
- Le **PAR** et les watts estimés (voir [Luminosité, PAR et watts](#brightness-par-watts)).

Sur le Cora Max, la lampe apparaît sur la page Éclairage avec les lampes Radion et GNC. Voir [Commander les équipements depuis le Cora Max](/help/max-device-control#ati-straton-x).

## Modes et couleurs {#modes-and-colours}

**Tamisé**, **Photo** et **Poissons** sont des modes minutés. La durée par défaut est de 15 minutes, et à la fin la lampe reprend son programme. **Couleurs** règle à la main les six canaux pendant 15 minutes.

Quand vous touchez **Tamisé**, **Photo** ou **Poissons**, Cora demande la durée : 1, 5, 15, 30 ou 60 minutes. **Tamisé** utilise le **niveau d’atténuation** des paramètres de la lampe, et **Photo** et **Poissons** utilisent les couleurs réglées à cet endroit.

## Programmes {#schedules}

Cora affiche le dernier programme qu’elle a envoyé. Cora Max peut aussi lire le programme que la lampe exécute réellement (voir [Clair de lune, Saisons et plus](#moonlight-seasons-more)).

- **Modifier le programme** change le programme que la lampe exécute.
- **Programmes** liste les programmes intégrés : **Cora**, **SPS**, **LPS**, **Mixed**, **Deep Sea**, **Shallow Reef** et **Toms Korallen**. Vous pouvez aussi enregistrer le programme actuel sous un nom.
- Avant chaque changement de programme, Cora enregistre le programme précédent sous **Avant chaque modification** dans **Programmes** (les 20 derniers sont conservés), de sorte que vous pouvez y revenir. Un changement de luminosité s’annule avec **Annuler**.
- Un programme enregistré peut être renommé ou supprimé. Cora demande confirmation avant d’en supprimer un.
- Un programme enregistré peut être utilisé sur toutes les lampes ATI de l’aquarium.

## Outils de l’éditeur de programme {#editor-tools}

L’éditeur de programme propose ces outils, pour toutes les marques de lampes :

- **Décaler** avance ou recule le programme par pas de 15 minutes.
- **Fin** allonge ou raccourcit la fin du plateau par pas de 15 minutes.
- **Charger depuis une autre lampe** copie le programme d’une autre lampe dans l’éditeur. Cela fonctionne aussi entre marques : Cora fait correspondre les canaux au mieux.
- **À partir d’un code de partage** et, sur le téléphone, **À partir d’un fichier** sont deux sources de plus dans **Charger depuis une autre lampe**. Elles remplissent l’éditeur de la même façon, avec la même correspondance des canaux.

## Partager un programme {#share-a-schedule}

Vous pouvez partager le programme d’une lampe avec un autre récifiste, pour toutes les marques de lampes.

- **Partager** (sur le programme actuel d’une lampe et sur un programme enregistré) crée un code de partage de la forme `CORA-7K2M-9QXD`. Envoyez le code à l’autre personne. Un code fonctionne pendant un an. Vous voyez vos codes et vous pouvez en révoquer un à tout moment ; un code révoqué cesse de fonctionner aussitôt.
- Sur le téléphone, **Exporter un fichier** enregistre le même programme sous forme de fichier que vous pouvez envoyer par message ou par e-mail.
- L’autre personne ouvre **Charger depuis une autre lampe** dans l’éditeur de programme et choisit **À partir d’un code de partage** (saisir le code) ou, sur le téléphone, **À partir d’un fichier**. Cora lit aussi le fichier de programme exporté par ATI Reef Pilot. Cora fait correspondre les canaux au mieux, et rien ne change sur la lampe tant que la personne n’a pas touché **Enregistrer**.
- Un partage ne contient que le programme : son nom, la marque de la lampe, les noms des canaux et les points (jusqu’à 48 points et 16 canaux). Il ne contient ni données d’aquarium ni données personnelles. Vous pouvez créer 20 codes par jour.

## Toutes les lampes ATI {#all-ati-lights}

Quand l’aquarium compte plusieurs lampes ATI, touchez la ligne de groupe **ATI** dans **Appareils**, ou la tuile **Toutes les lampes ATI** du tableau de bord, pour ouvrir la page **Toutes les lampes ATI**. Elle propose les mêmes actions que la page d’une seule lampe. En haut, la puce **Tout l’aquarium** et une puce par lampe permettent d’agir sur toutes les lampes ensemble ou sur une seule.

## Luminosité, PAR et watts {#brightness-par-watts}

**Luminosité** correspond au canal le plus lumineux du programme, sous forme de curseur sur la page de la lampe. Quand vous le déplacez, Cora met tout le programme à l’échelle pour que son canal le plus lumineux atteigne la valeur choisie. Les points que vous avez modifiés sont conservés, seulement mis à l’échelle. Après un changement, **Annuler** dans le message en bas remet la luminosité précédente.

Le PAR (aux profondeurs que vous choisissez, voir [Clair de lune, Saisons et plus](#moonlight-seasons-more)) et les watts affichés sont des estimations calculées à partir des niveaux des canaux. La lampe ne les mesure pas.

## Clair de lune, Saisons et plus {#moonlight-seasons-more}

Elles utilisent les fonctions propres à la lampe : ce que vous pouvez faire dépend donc de son firmware.

- **Clair de lune.** La nuit, la lampe montre la lune de votre récif : sa phase, son lever et son coucher. Activez **Clair de lune** dans les réglages de la lampe et choisissez le niveau maximal, de 0,2 à 0,5 %, la même plage que Reef Pilot. Le réglage vaut pour tout l’aquarium. Cora Max l’écrit sur chaque lampe compatible et le réécrit si une lampe est réinitialisée.
- **Saisons.** La durée du jour suit un lieu de récif. Choisissez l’un des neuf récifs (par exemple la Grande Barrière de corail ou la mer Rouge) ou saisissez vos propres coordonnées. C’est aussi un réglage valable pour tout l’aquarium.
- **PAR par profondeur.** Saisissez la hauteur de l’aquarium et la distance entre la lampe et l’eau, puis choisissez jusqu’à quatre profondeurs. Cora estime le PAR à chaque profondeur pour les couleurs que la lampe affiche en ce moment, par lampe, et l’évalue pour des coraux SPS, LPS ou mixtes. C’est une estimation à partir des données de référence d’ATI, pas une mesure.
- **Spectre.** Un graphique de la sortie de la lampe selon les longueurs d’onde pour les couleurs actuelles, avec les bandes utilisées par les coraux.
- **Aperçu du jour.** Joue toute la journée sur la lampe en 20 à 60 secondes, puis la lampe reprend son programme.
- **Vérification du programme.** Cora Max lit le programme que la lampe exécute réellement et vous dit s’il est identique à celui envoyé par Cora. Si la lampe exécute un autre programme, par exemple parce que vous l’avez modifié dans ATI Reef Pilot, Cora Max le reprend (voir [Modifications faites hors de Cora](#changes-outside-cora)). Dans les 10 minutes qui suivent un enregistrement depuis Cora, il ne le fait pas, et vous pouvez alors garder le programme de la lampe comme programme de Cora, ou restaurer celui de Cora. Cora enregistre d’abord le programme précédent. Reef Buddy utilise le programme propre de la lampe lorsqu’il est plus récent que celui de Cora.
- **Voix.** Cora Assistant peut activer ou désactiver **Clair de lune** et **Saisons**, et lire la lune, le PAR et si la lampe exécute le programme de Cora. À la voix, le clair de lune monte jusqu’à 0,5 %. Pour une lune plus vive, utilisez l’application.

**Firmware.** Une lampe avec un firmware plus ancien continue de fonctionner comme avant. **Clair de lune** et **Saisons** nécessitent le firmware 1.4 ou plus récent de la lampe. Cora les affiche comme indisponibles sur une lampe plus ancienne, avec le message « Nécessite le firmware 1.4 ou plus récent de la lampe (mise à jour dans ATI Reef Pilot) ». Cora ne met jamais à jour le firmware : utilisez ATI Reef Pilot pour cela.

## Modifications faites hors de Cora {#changes-outside-cora}

Si vous modifiez le programme d’une lampe en dehors de Cora, par exemple dans ATI Reef Pilot, Cora Max voit que la lampe exécute un autre programme que la copie de Cora et reprend le programme de la lampe comme programme de Cora. Il n’envoie rien à la lampe. Votre programme précédent reste dans **Programmes**, et [Journal d’activité](/help/mobile-activity) indique « Le programme de la lampe a été modifié en dehors de Cora ». Cora Max ne le fait pas dans les 10 minutes qui suivent un enregistrement depuis Cora, car les lampes peuvent encore être en train de se transmettre ce programme. Le téléphone affiche le programme repris par Cora Max.

Trois choses n’existent que sur Cora Max : un avis sur la page de la lampe (« Modifié hors de Cora 09:07 : Cora affiche maintenant le programme de la lampe. L'ancien est dans Programmes. »), **Enregistrer comme programme** dans l’éditeur de programme, et un interrupteur **Lumière lunaire** qui montre ce que les lampes exécutent tant que Cora n’a pas de réglage de lumière lunaire pour l’aquarium. Voir [Contrôler l’équipement depuis Cora Max](/help/max-device-control#ati-straton-x).

## Carte de lumière et groupes de lampes {#light-map-and-groups}

**Carte de lumière** (un cube) sur la page d’une lampe ouvre la carte de tout l’aquarium. Vous pouvez aussi mettre des lampes ATI dans un groupe de lampes, seules ou avec des lampes d’autres marques. Voir [Groupes de lampes, carte de lumière et disposition](/help/mobile-lights).


## La feuille Clair de lune {#moonlight-sheet}

Une feuille **Clair de lune** liste toutes les lampes de l’aquarium, avec la commande adaptée à chaque marque :

- **ATI Straton X** (firmware 1.4 ou plus récent) : activez ou désactivez le **Clair de lune** et choisissez le niveau maximal, comme dans [Clair de lune, Saisons et plus](#moonlight-seasons-more).
- **Radion** : la feuille affiche le réglage lunaire de la lampe et le modifie là où Cora peut le faire en toute sécurité. Sinon, elle n’affiche que l’état.
- **GNC** : le fait que la lune suive la phase lunaire est un réglage du programme GNC. La feuille l’affiche donc en lecture seule, avec un lien vers l’éditeur de programme.
- **Saisons** n’existe que pour l’ATI Straton X. Les autres lampes affichent « Non disponible pour cette lampe ».

## Réglages et alertes {#settings-and-alerts}

**Paramètres** dans le menu à trois points de la page de la lampe ouvre les **Paramètres de la lampe** :

- **Modes** : le **niveau d’atténuation** (5 à 100 %, 30 % au départ) et les couleurs du **mode photo** et du **mode poissons**. **Rétablir les valeurs par défaut** remet les couleurs de Cora. Les réglages de **Tamisé**, **Photo** et **Poissons** sont partagés par toutes les lampes ATI de l’aquarium.
- **Lecture** : la fréquence à laquelle le Cora Max lit la lampe (5, 15, 30 ou 60 minutes).
- **Alertes**, toutes activées par défaut :
  - **La lampe ne répond plus**. Voir [Alertes et seuils](/help/mobile-alerts#stopped-reporting).
  - **Alerte de surchauffe** : quand **LED 1**, **LED 2** ou le contrôleur atteint 60 °C.
  - **Horloge décalée de plus de 5 min** : vous pouvez régler les minutes de 1 à 60.
- **Renommer** et **Retirer l’appareil** sont dans le menu à trois points de la page, et l’aquarium se change dans **Paramètres de la lampe**. Si vous retirez la lampe, ses programmes enregistrés et ses réglages restent avec l’aquarium. Ajoutez de nouveau la lampe au même aquarium et ils reviennent. La déplacer vers un autre aquarium y copie ses programmes enregistrés, ses réglages et son nom.

**Régler l’horloge** se trouve sur la page de la lampe. Il règle l’horloge de la lampe, et la page affiche le fuseau horaire de la lampe. Le fuseau horaire n’est envoyé que s’il diffère de celui de l’aquarium.

Une règle ou une scène peut régler l’horloge de la lampe sur l’heure et le fuseau propres au Cora Max avec l’étape **ATI : régler son horloge** (**Régler son horloge** sur le téléphone). Les problèmes d’appareil **ATI Straton trop chaud** et **Horloge de l'ATI Straton décalée** peuvent aussi déclencher une règle. La façon dont l’onglet Appareils juge une lampe devenue silencieuse est décrite dans [Appareils Bluetooth](/help/mobile-devices#devices-bluetooth).

## Automatisations, voix et Journal d’activité {#automations-voice-activity}

- **Automatisations.** Les automatisations du téléphone et les scènes du Cora Max peuvent lancer **Tamisé**, **Photo** ou **Poissons** pendant 1 à 60 minutes, l’arrêter, passer à un programme intégré ou enregistré, ou régler la luminosité en % du programme. Voir [Automatisations](/help/mobile-automation).
- **Lumière lunaire et saisons.** Une règle ou une scène peut aussi activer ou désactiver la lumière lunaire et les saisons.
- **Voix.** Cora Assistant peut lire la lampe. Après votre confirmation, il peut lancer ou arrêter un mode, passer à un programme intégré ou régler la luminosité.
- **Horloge à la voix.** Cora Assistant peut aussi régler l’horloge de la lampe sur l’heure du Cora Max, après votre confirmation.
- **Journal d’activité.** Les actions apparaissent dans le [Journal d’activité](/help/mobile-activity) sous **ATI**.

## Dépannage {#troubleshooting}

Si la lampe ne répond pas :

- Vérifiez que l’application Reef Pilot est fermée sur tous les téléphones.
- Vérifiez que la lampe est alimentée.
- Vérifiez que le Cora Max est à portée Bluetooth de la lampe.
- Si la lampe n’apparaît pas à l’ajout, fermez Reef Pilot et relancez la recherche.

La même lampe sur l’écran mural est décrite dans [Commander les équipements depuis le Cora Max](/help/max-device-control#ati-straton-x).
