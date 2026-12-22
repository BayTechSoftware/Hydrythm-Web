---
title: Contrôler l’équipement depuis Cora Max
description: Les pages d’appareils sur Cora Max pour Neptune Apex, Trident et DŌS, Red Sea ReefBeat, Jecod et AquaWiz, marque par marque.
section: Cora Max
reviewed: 2026-12-22
order: 6
group: Equipment
twin: mobile-device-control
---

Cette page explique ce que vous pouvez voir et faire sur la page de chaque appareil sur Cora Max, marque par marque. Cora Max joint le même équipement que votre téléphone. Ouvrez la page d’un appareil depuis l’icône des appareils dans la barre du haut, depuis **Paramètres → Appareils**, ou en touchant une tuile d’appareil sur le tableau de bord.

![La page d’un Apex sur Cora Max avec ses boutons de nourrissage et ses prises](img/max-device-control.webp "Feed A à D et Annuler, puis les prises, disposés pour un écran mural.")

:::warning Ces commandes agissent sur un équipement en fonctionnement
Il n’y a ni aperçu ni annulation. Une commande part dès que vous touchez, mais l’envoyer ne veut pas dire qu’elle est faite. Elle revient **Confirmé**, **Non confirmé**, **Refusé** ou **Aucun changement**, et vous voyez lequel dans le [Journal d’activité](/help/max-activity).
:::

Vous ajoutez l’équipement sur Cora Max (**Ajouter un appareil** dans **Paramètres → Appareils**) ou sur votre téléphone. Le déplacer vers un autre aquarium et le retirer se font sur votre téléphone. Cora Max l’affiche dès que votre compte l’a. Voir [Ajouter et retirer des appareils](/help/max-devices#adding-and-removing-devices) et [Connecter votre équipement](/help/mobile-connections).

## Ce qui a une page {#what-has-a-page}

| Appareil | Affiche |
|---|---|
| **Neptune Apex** | Sondes et prises, et vous pouvez commander chaque prise |
| **Trident** | L’état du test, les niveaux de réactifs et de déchets, et un bouton pour lancer un test |
| **DŌS**, y compris le DŌS QD | Le dosage, le programme, l’autonomie et le volume du réservoir de chaque tête (avec pause, remplissage, dose immédiate et une mesure unique de vingt secondes) |
| **Red Sea ReefBeat** | Ce que l’appareil possède : têtes de dosage, réservoir, jours de rouleau, mode de pompe |
| **Jecod** | Le mode et l’intensité de la pompe, et son programme journalier |
| **AquaWiz** | Ses mesures et sa pompe, **Lire maintenant**, et l’interrupteur **Lire aussi son pH** |

La plupart des pages d’appareils ont en haut à droite un menu à trois points avec **Renommer**, **Alertes**, **Paramètres**, **Déplacer vers un autre aquarium** et **Retirer**, qui n’affiche que ce que l’appareil prend en charge. La page de l’Apex n’en a pas. Pour les lampes, choisissez une lampe ou un groupe avant **Renommer**. Un nouveau nom apparaît aussi sur votre téléphone. Plus de détails dans [Appareils et état des appareils](/help/max-devices).

## Quand Internet est coupé {#internet-down}

Ce Cora Max commute certains équipements directement sur votre réseau domestique, par exemple vos prises Neptune Apex sur le Cora Max de l’aquarium. Un appui à cet endroit peut donc fonctionner même sans Internet. Les commandes de votre téléphone, les scènes, les automatisations et les commandes d’un second Cora Max passent par Cora Cloud : elles ont besoin d’Internet.

## En cours {#running-now}

Tant que quelque chose tourne, une pastille **En cours** apparaît dans l’en-tête : un mode nourrissage, une scène minutée, un dosage, un téléchargement de mise à jour ou un étalonnage. Touchez-la pour ouvrir une carte avec une ligne par tâche en cours et son compte à rebours. Une ligne a un bouton **Arrêter** quand Cora sait arrêter ce type de tâche, et un bouton qui ouvre la page de l’appareil. Après votre appui sur **Arrêter**, il devient **Arrêté**, ou **Non confirmé** en orange si l’appareil n’a pas confirmé. Un nourrissage lancé hors de Cora n’apparaît pas.

## Neptune Apex {#neptune-apex}

La page de l’Apex liste vos sondes et vos prises, avec vos cycles de nourrissage en haut. Chaque prise passe de **Auto** à **Off** ou **On**, et les prises avec un cadenas demandent une confirmation. Le fonctionnement des trois états et du mode nourrissage est expliqué dans [Prises et commandes](/help/max-controls).

Vous pouvez aussi atteindre les prises depuis le panneau **Nourrissage et prises**, que vous faites glisser vers le haut depuis le bas du tableau de bord. Il liste les prises activées pour ce tableau de bord (ou toutes, si vous n’en avez choisi aucune).

Un grand Apex avec plusieurs modules affiche toutes ses prises et sondes. Les têtes DŌS n’apparaissent jamais dans la liste des prises, vous ne pouvez donc pas en allumer une là et la laisser tourner. Dosez depuis la page de la tête.

La feuille d’une prise a aussi **Éteindre 30 min**. Il éteint la prise tout de suite, et Cora la rallume quand le temps est écoulé. Choisissez 1, 5, 10, 15, 20, 30, 45, 60, 90 ou 120 minutes avec **Plus court** et **Plus long**. Cora dit *Éteint. Cora le rallume dans 30 min.* Si elle n’a pas pu régler la minuterie, ou si aucun Cora Max en ligne ne peut rallumer la prise, elle le dit, et vous la rallumez vous-même. Le bouton n’est pas proposé quand la prise est déjà éteinte, et toute commande ultérieure à la prise annule la minuterie.

Si un autre Neptune Apex répond à l’adresse de votre aquarium, avec un autre numéro de série, Cora Max affiche une carte qui dit **Un autre Neptune Apex répond ici**. Si vous avez remplacé ou réinitialisé votre Apex, touchez **C’est mon nouveau Neptune Apex**, puis **L’utiliser** dans la fenêtre **Utiliser ce Neptune Apex ?** : *Cora utilisera le nouveau Neptune Apex dès la prochaine lecture.* Sinon, touchez **Continuer à chercher**.

### Trident {#trident}

La page du Trident affiche l’état du test et les niveaux de réactifs et de déchets. Vous pouvez lancer un test d’ici, et régler une alerte de réapprovisionnement avec **Alertes** dans le menu à trois points de la page.

## Têtes DŌS {#dos-heads}

Vous devez mesurer une tête DŌS une fois avant que Cora ne dose avec elle à la main. **Mesurer pour doser** fait tourner la tête vingt secondes dans un récipient gradué, et vous saisissez la quantité sortie. Cora garde une mesure par tête et utilise la plus récente, quel que soit le Cora Max qui l’a prise. La page de la tête indique où et quand elle a été mesurée.

Après une dose manuelle, une tête que vous aviez mise sur Off dans Apex Fusion reste sur Off. Toute autre tête repasse sur Auto.

Un DŌS n’a pas de capteur de niveau et continue de doser depuis un réservoir vide. Réglez une alerte de réapprovisionnement avec **Alertes** dans le menu à trois points de la page du DŌS. Plus de détails dans [Alertes des doseurs](/help/mobile-device-control#doser-alerts).

Le bouton **Consommation** en haut de la page du DŌS ouvre **Utiliser ce doseur pour le suivi de consommation**, un seul interrupteur pour tout le DŌS, et le produit **Compte comme** de chaque tête, comme sur votre téléphone. Voir [Consommation](/help/mobile-dosing#consumption).

### Quand une tête dose peut-être encore {#dos-held-head}

Après un dosage manuel, Cora Max arrête la tête et vérifie qu’elle s’est arrêtée. S’il ne peut pas le confirmer, une bannière rouge le dit : *Cora n’a pas pu confirmer l’arrêt de Iode après un dosage manuel : la tête dose peut-être encore. Ouvrez Apex Fusion maintenant et remettez la tête sur Auto. Cora continue d’essayer de l’arrêter.* Vous recevez aussi une seule notification critique, *Iode : dose peut-être encore*, et votre téléphone affiche la même bannière. Ouvrez Apex Fusion et remettez la tête sur Auto. Quand elle n’est plus sur Manual On, effacez l’avertissement avec le bouton de la bannière et confirmez **Effacer l’avertissement pour Iode ?** Cora cesse alors d’essayer, et rien n’est envoyé à l’Apex.

### À quoi sert une tête {#what-a-head-is-used-for}

Dans la feuille de réglages d’une tête (**Paramètres** dans le menu à trois points), vous pouvez régler son type d’usage sous **Utilisée pour**. Les options sont **Complément**, **Changement d’eau : entrée d’eau salée neuve**, **Changement d’eau : sortie d’eau ancienne**, **Kalkwasser**, **Réacteur à calcium**, **Nourriture** ou **Appoint**, et **Autre**. Le type d’usage change deux choses.

- La taille du réservoir qu’elle peut suivre. Chaque type d’usage peut suivre un réservoir jusqu’à 1 000 litres. Au-delà du compteur de 150 litres de l’Apex, Cora suit lui-même le volume, et Cora remet le compteur de l’Apex à zéro tous les 100 litres.
- Si elle peut faire une grosse dose à la main. Les têtes Complément et Nourriture gardent le plafond actuel, petit et prudent. Tout autre type d’usage peut avoir sa propre limite de **Dosage manuel maximal**, jusqu’à un plafond absolu de 10 litres, et sa propre **Limite quotidienne pour les automatisations et l’Assistant**.

Vous pouvez associer une paire de changement d’eau (entrée d’eau salée neuve, sortie d’eau ancienne) comme **Tête associée** et régler une valeur d’**Alerte d’équilibre au-dessus de**. Si les totaux du jour des deux têtes s’écartent de plus que cette valeur, Cora vous prévient. Une paire déséquilibrée veut en général dire qu’un côté ne pompe pas comme il devrait.


## Red Sea ReefBeat {#red-sea}

Chaque appareil Red Sea a une page adaptée à ce qu’il fait : têtes et réservoirs ReefDose, réservoir ReefATO+, jours de rouleau ReefMat et vitesses de pompe ReefRun. Les alertes de consommables des têtes ReefDose, du réservoir ReefATO+ et du rouleau ReefMat se règlent avec **Alertes** dans le menu à trois points de la page de l’appareil. Sur la page d’un ReefDose, le bouton **Dosage** regroupe **File de dosage**.

Sur la page d'un ReefDose, vous pouvez aussi régler ici **Utiliser ce doseur pour le suivi de consommation** et le produit **Compte comme** de chaque tête, comme sur votre téléphone. Cora Max liste les produits intégrés ; un produit personnalisé créé sur votre téléphone s'affiche comme **Produit personnalisé**. Voir [Consommation](/help/mobile-dosing#consumption).

Si un appareil Red Sea s’arrête de lui-même, sa page vous dit ce qui ne va pas et place la solution juste à côté. C’est **Reprendre**, **Effacer l’urgence**, **Capteur nettoyé**, **J’ai déjà chargé un nouveau rouleau**, ou **Réinitialiser** pour une tête de dosage.

### Dose quotidienne maximale {#reefdose-max-daily}

Chaque tête a une **Dose quotidienne maximale**, de 300 mL par jour au départ. Elle limite ce que les automatisations, l’assistant, la voix et la dose quotidienne que vous réglez peuvent doser en une journée. Touchez la tuile **Dose quotidienne maximale**, saisissez les mL par jour (plus de 0, jusqu’à 10 000) et enregistrez, ou touchez **Utiliser la valeur par défaut**. Au-delà, Cora dit *40 mL dépasse la dose quotidienne maximale de 30 mL de cette tête. Augmentez d’abord la dose quotidienne maximale dans les réglages de cette tête.* Un Neptune DŌS garde sa propre **Limite quotidienne pour les automatisations et l’assistant**, de 10 mL au départ.

### Appoint minuté {#reefato-timed}

À côté de **Démarrer l’appoint** et **Arrêter l’appoint**, il y a un appoint minuté. Réglez de 1 à 60 secondes (10 au départ) et touchez **Remplir 10 secondes**. Cora demande **Lancer un remplissage minuté ?** : *L’eau osmosée coule dans le bac pendant 10 secondes, puis Cora Max arrête la pompe.* Puis elle dit *Remplissage pendant 10 secondes. Cora Max arrête la pompe à la fin.* Un appoint minuté passe toujours par le Cora Max de l’aquarium et par Internet, il faut donc qu’il y en ait un en ligne. Sinon, Cora dit *Un remplissage minuté passe par Internet, et Cora n’a pas pu le joindre. Rien n’a été lancé.* Pendant qu’un appoint tourne, un deuxième dit *Un remplissage minuté est déjà en cours sur ce ReefATO+. Rien de nouveau n’a été lancé.* Le Journal d’activité affiche **Remplissage minuté**.

La page liste aussi chaque mesure que l’appareil remonte, et chacune peut servir dans une règle. La lecture brute de fuite s’appelle **Valeur brute du capteur de fuite ATO**, et elle n’est pas traitée comme un détecteur de fuite.



## Jecod {#jecod}

La page Jecod affiche le mode et l’intensité de la pompe, et vous pouvez changer les deux. Toutes les pages de pompe de brassage du Cora Max (Jecod) ont la même organisation : l’état de la pompe dans la ligne de titre, à côté de son nom, puis une barre du haut avec l’interrupteur et **Nourrissage**, puis deux cartes, **Manuel** et **Programme**.

Sur une pompe Jecod, la barre du haut contient l’interrupteur, le motif en cours et **Nourrissage** avec quatre pastilles : **5**, **10**, **15** et **30** min. Touchez une pastille pour mettre la pompe en pause pendant ce temps. Sous la barre, les deux cartes :

- **Manuel** : touchez un réglage pour l’exécuter toute la journée.
- **Programme** : le graphique de la journée et la liste des plans, avec **maintenant** sur le plan en cours. **Modifier** ouvre l’éditeur, et le menu ⋮ contient **Copier le programme vers…**, **Enregistrer le programme sous…**, **Programmes enregistrés…** et **Copier depuis…**.

La carte en cours a un contour et une pastille **En marche**. Une pompe Jecod n’a pas de bouton **Terminer le nourrissage**. Toute pompe Jecod qui peut se mettre en pause pour le nourrissage affiche les pastilles **5**, **10**, **15** et **30** min. Sur une Jecod Pro, la tuile Nourrissage des types de vague fait la même chose, pour 10 minutes. Par un Cora Max éloigné de l’aquarium, une pompe Jecod ne se nourrit que 10 minutes. Une pompe qui ne peut pas se nourrir pour le moment en donne la raison en une courte ligne sous les pastilles, et un appui long affiche la phrase complète. Un nourrissage lancé depuis le téléphone est aussi terminé par le Cora Max : à la fin du temps, la pompe revient à son programme.

Vous pouvez écrire les programmes journaliers des pompes Jecod au mur comme sur votre téléphone. L’éditeur est le même, avec un graphique de la journée, une liste de périodes et une rangée d’actions. Les plans de la carte Programme sont seulement à lire : toute modification du programme passe par l’éditeur, et rien n’est envoyé avant que vous touchiez **Enregistrer sur la pompe** dans l’éditeur. Un programme choisi dans **Programmes enregistrés…** ou **Copier depuis…** s’ouvre de la même façon dans l’éditeur. Si vous fermez l’éditeur avec des modifications non enregistrées, il vous le demande d’abord. Plus de détails dans [Programmer l’équipement](/help/mobile-schedules).

### Copier un programme {#copying-a-schedule}

**Copier depuis…** reprend le programme d’une autre pompe de brassage, sur n’importe quel aquarium servi par ce Cora Max. Chaque plan reçoit le mode le plus proche dont dispose cette pompe, les vitesses sont limitées à ce qu’elle peut faire, et **Ce qui change sur cette pompe** liste chaque changement. **Charger dans l’éditeur** place la copie dans l’éditeur de cette pompe. Rien n’est envoyé avant que vous y touchiez **Enregistrer sur la pompe**. Une pompe dont Cora n’a pas encore lu le programme est grisée, avec la raison.

**Copier le programme vers…** donne cette journée à d’autres pompes de chaque aquarium que ce Cora Max dessert, chacune affichée comme *Aquarium · Pompe*. Cochez les pompes et touchez **Vérifier**. Rien n’est encore envoyé. **Vérifier les copies** liste chaque pompe avec son état, **Non enregistré**, **Enregistré sur la pompe** ou **Échec** avec la raison, et le nombre de changements qu’elle reçoit. **Ouvrir l'éditeur** ouvre l’éditeur propre de cette pompe sur la journée copiée, et seul son propre enregistrement l’envoie, à cette pompe seulement. Si un enregistrement échoue, le brouillon est gardé pour que vous puissiez réessayer. Si vous partez alors que certaines pompes ne sont pas enregistrées, Cora demande d’abord *Abandonner les copies non enregistrées ?*

### Faire tourner en opposition à une autre pompe {#jecod-anti-sync}

Dans l’éditeur de programme, **Anti-sync depuis** charge la journée d’une autre pompe Jecod du même aquarium dans l’éditeur de cette pompe, avec chaque vitesse inversée : 30 % là-bas devient 70 % ici. Les périodes d’arrêt et de nourrissage restent telles quelles. Choisissez l’autre pompe dans **En opposition avec quelle pompe ?** Rien n’est envoyé à cette pompe avant que vous touchiez **Enregistrer sur la pompe**. Si aucune autre pompe Jecod de l’aquarium n’a de programme, Cora dit *Aucune autre pompe Jecod de ce bac n’a de programme à inverser.*


## AquaWiz {#aquawiz}

Un AquaWiz KH Controller a sa propre page sur Cora Max. Ouvrez-la depuis sa ligne dans **Appareils**. **Lire maintenant** demande au contrôleur une mesure fraîche, au plus une fois toutes les 15 minutes par contrôleur. Cora dit *Mis à jour*, ou *Mis à jour récemment, prochaine actualisation possible à 14:20*, ou *Impossible de joindre AquaWiz. Réessayez dans un instant.* L’interrupteur **Lire aussi son pH** ajoute la sonde pH du contrôleur à vos autres sources de pH. Vous pouvez le renommer depuis sa ligne dans **Appareils**. Ajoutez-le avec **Ajouter un appareil → AquaWiz** ou sur le téléphone. Voir [Connecter votre équipement](/help/mobile-connections). Une règle ou une scène peut aussi le lire, avec l’étape **Lire l'AquaWiz maintenant**.

### Lecture horaire par Cora Max {#aquawiz-hourly}

AquaWiz ne laisse Cora lire son cloud que toutes les 12 heures. Pour garder l’alcalinité à jour, le Cora Max principal de l’aquarium lit aussi le contrôleur directement, une fois par heure, dix minutes avant l’heure pile :

- Il se connecte quelques secondes au Wi-Fi propre du contrôleur, lit le dernier résultat et revient aussitôt sur votre Wi-Fi domestique. Le Cora Max est hors ligne environ 4 secondes pendant ce temps.
- Le mot de passe de votre Wi-Fi domestique n’est jamais enregistré ni envoyé nulle part pour cela.
- Seul le Cora Max principal de l’aquarium le fait. Un deuxième Cora Max sur le même aquarium ne le fait pas.
- Il attend tant que le Cora Max est occupé (il vous parle, se met à jour, s’associe ou change de Wi-Fi) et réessaie toutes les minutes ou deux jusqu’à la fin de cette heure. Ensuite, il attend l’heure suivante.
- Le contrôleur doit être à portée Wi-Fi du Cora Max, et son firmware doit offrir un accès local. Si deux lectures de suite échouent, le Cora Max n’essaie plus jusqu’à la fin de la journée et la lecture cloud toutes les 12 heures continue.

Une mesure venue du Cora Max affiche **Toutes les heures depuis votre Cora Max** sur la carte AquaWiz du téléphone. Elle apporte aussi les alertes de niveau de la boîte à eau décrites dans [Alertes](/help/mobile-alerts#equipment-faults). Les alertes de pompe et de sonde pH n’ont pas besoin d’un Cora Max.


## Quand le Bluetooth ne fonctionne plus {#bluetooth-stopped}

Cora Max lit les éclairages, pompes et capteurs en Bluetooth. Si son Bluetooth s’arrête et que seul un redémarrage le remet en marche, une carte apparaît sur l’écran : **Le Bluetooth ne fonctionne plus**, avec **Redémarrer maintenant** et **Plus tard**. Les étapes sont dans [Cora Max affiche "Le Bluetooth ne fonctionne plus"](/help/troubleshooting#bluetooth-stopped-working).

## Consommables {#consumables}

Vous réglez ici les seuils de réapprovisionnement (réactif, réservoirs de dosage, réservoirs d’osmolateur) sur la page de l’appareil lui-même, comme sur votre téléphone. Plus de détails dans [Consommables](/help/mobile-consumables).

## Noter et calculer devant l’aquarium {#logging-and-calculating-at-the-tank}

Deux choses sont souvent plus faciles au mur que sur un téléphone.

- **Enregistrer les paramètres** vous permet de taper les résultats de test avec le clavier à l’écran. C’est dans le menu de l’aquarium.
- **Calculateur de dose** calcule une correction à partir du volume de l’aquarium et de la concentration de vos produits. Ouvrez-le depuis la page d’un paramètre. Il utilise le même volume et les mêmes concentrations que votre téléphone : une dose calculée ici correspond donc à une dose calculée là-bas. Plus de détails dans [Dosage](/help/mobile-dosing).

## Sur un deuxième Cora Max {#on-a-second-cora-max}

Quand plusieurs Cora Max affichent un aquarium, l’un d’eux lit l’équipement de cet aquarium. Les pages d’appareils l’appellent le Cora Max de l’aquarium. Les autres peuvent toujours ouvrir les pages d’appareils, et une étiquette d’état **Cloud** veut dire que vous êtes sur l’un d’eux. Ils affichent ce que le Cora Max de l’aquarium a lu en dernier et il y a combien de temps. Chaque commande passe par Cora Cloud jusqu’au Cora Max de l’aquarium, qui l’exécute.

Quelques fonctions ne marchent que sur le Cora Max de l’aquarium.

- **Mesurer pour doser** et **Remesurer** n’apparaissent que là. Une fois une tête mesurée, **Doser maintenant** fonctionne depuis n’importe quel Cora Max.
- Vous ne pouvez changer un programme Jecod depuis un autre Cora Max que si le Cora Max de l’aquarium a lu la pompe dans la dernière heure, et jamais pour une pompe qui ne communique qu’en Bluetooth. Un seul **Enregistrer sur la pompe** depuis là envoie au plus 12 changements, alors envoyez une grosse modification en plusieurs fois.

## Ce qui a été changé, et par quoi {#what-was-changed-and-by-what}

Chaque action est enregistrée avec ce qui l’a causée. Plus de détails dans [Journal d’activité sur Cora Max](/help/max-activity).
