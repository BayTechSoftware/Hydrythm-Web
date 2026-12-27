---
title: Contrôler l’équipement depuis Cora Max
description: Les pages d’appareils sur Cora Max pour Neptune Apex, Trident et DŌS, Red Sea ReefBeat, Jecod et AquaWiz, marque par marque.
section: Cora Max
reviewed: 2026-12-27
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
| **EcoTech** | Lampes Radion et doseurs Versa, chacun avec sa propre page. Les commandes vers Versa ne sont pas encore prouvées sur du matériel |
| **GNC** | Les températures et couleurs d’une lampe BluRay X, **Orage**, **Tamisé**, **Photo**, **Poissons** et **Couleurs**, la luminosité et, avec un compte GNC associé, ses programmes, que vous pouvez modifier. Ouverte depuis sa ligne dans **Appareils** ou sa tuile du tableau de bord |
| **ATI** | Une lampe ATI Straton X : le programme du jour, les six canaux, la luminosité, **Modifier le programme**, **Programmes**, **Tamisé**, **Photo**, **Poissons** et **Couleurs**. S’ouvre depuis la page Lights |
| **Inkbird** | Mesures de l’air ambiant, en lecture seule |
| **Hydor** | L’alimentation, la pause nourrissage, le réglage **Manuel** et le programme journalier d’une pompe Koralia Wi-Fi |
| **Caméra** | Une image de votre caméra, en tuile sur le tableau de bord ou sur sa propre page, avec la surveillance de l’écumeur |


La plupart des pages d’appareils ont en haut à droite un menu à trois points avec **Renommer**, **Alertes**, **Paramètres**, **Déplacer vers un autre aquarium** et **Retirer**, qui n’affiche que ce que l’appareil prend en charge. La page de l’Apex n’en a pas. Pour les lampes, choisissez une lampe ou un groupe avant **Renommer**. Un nouveau nom apparaît aussi sur votre téléphone. Plus de détails dans [Appareils et état des appareils](/help/max-devices).

## Quand Internet est coupé {#internet-down}

Ce Cora Max commute certains équipements directement sur votre réseau domestique, par exemple vos prises Neptune Apex sur le Cora Max de l’aquarium. Un appui à cet endroit peut donc fonctionner même sans Internet. Les commandes de votre téléphone, les scènes, les automatisations et les commandes d’un second Cora Max passent par Cora Cloud : elles ont besoin d’Internet.
C’est pareil pour les prises Meross sur le Cora Max qui les gère.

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

Sur la page d'un ReefDose, vous pouvez aussi régler ici **Utiliser ce doseur pour le suivi de consommation** et le produit **Compte comme** de chaque tête, comme sur votre téléphone. Cora Max liste les produits intégrés ; un produit personnalisé créé sur votre téléphone s'affiche comme **Produit personnalisé**. Voir [Consommation](/help/mobile-dosing#consumption). Sous les têtes, **Dans la bibliothèque des suppléments** montre ce qu’apporte le produit d’une tête et ouvre sa page. Il faut un produit sous **Compte comme** ou un nom de tête que Cora connaît.

Si un appareil Red Sea s’arrête de lui-même, sa page vous dit ce qui ne va pas et place la solution juste à côté. C’est **Reprendre**, **Effacer l’urgence**, **Capteur nettoyé**, **J’ai déjà chargé un nouveau rouleau**, ou **Réinitialiser** pour une tête de dosage.

### Dose quotidienne maximale {#reefdose-max-daily}

Chaque tête a une **Dose quotidienne maximale**, de 300 mL par jour au départ. Elle limite ce que les automatisations, l’assistant, la voix et la dose quotidienne que vous réglez peuvent doser en une journée. Touchez la tuile **Dose quotidienne maximale**, saisissez les mL par jour (plus de 0, jusqu’à 10 000) et enregistrez, ou touchez **Utiliser la valeur par défaut**. Au-delà, Cora dit *40 mL dépasse la dose quotidienne maximale de 30 mL de cette tête. Augmentez d’abord la dose quotidienne maximale dans les réglages de cette tête.* Les autres doseurs partagent ce réglage. Un Versa démarre à 500 mL. Un Neptune DŌS garde sa propre **Limite quotidienne pour les automatisations et l’assistant**, de 10 mL au départ.

### Appoint minuté {#reefato-timed}

À côté de **Démarrer l’appoint** et **Arrêter l’appoint**, il y a un appoint minuté. Réglez de 1 à 60 secondes (10 au départ) et touchez **Remplir 10 secondes**. Cora demande **Lancer un remplissage minuté ?** : *L’eau osmosée coule dans le bac pendant 10 secondes, puis Cora Max arrête la pompe.* Puis elle dit *Remplissage pendant 10 secondes. Cora Max arrête la pompe à la fin.* Un appoint minuté passe toujours par le Cora Max de l’aquarium et par Internet, il faut donc qu’il y en ait un en ligne. Sinon, Cora dit *Un remplissage minuté passe par Internet, et Cora n’a pas pu le joindre. Rien n’a été lancé.* Pendant qu’un appoint tourne, un deuxième dit *Un remplissage minuté est déjà en cours sur ce ReefATO+. Rien de nouveau n’a été lancé.* Le Journal d’activité affiche **Remplissage minuté**.

La page liste aussi chaque mesure que l’appareil remonte, et chacune peut servir dans une règle. La lecture brute de fuite s’appelle **Valeur brute du capteur de fuite ATO**, et elle n’est pas traitée comme un détecteur de fuite.



## Jecod {#jecod}

La page Jecod affiche le mode et l’intensité de la pompe, et vous pouvez changer les deux. Toutes les pages de pompe de brassage du Cora Max (Jecod et Hydor) ont la même organisation : l’état de la pompe dans la ligne de titre, à côté de son nom, puis une barre du haut avec l’interrupteur et **Nourrissage**, puis deux cartes, **Manuel** et **Programme**.

Sur une pompe Jecod, la barre du haut contient l’interrupteur, le motif en cours et **Nourrissage** avec quatre pastilles : **5**, **10**, **15** et **30** min. Touchez une pastille pour mettre la pompe en pause pendant ce temps. Sous la barre, les deux cartes :

- **Manuel** : touchez un réglage pour l’exécuter toute la journée.
- **Programme** : le graphique de la journée et la liste des plans, avec **maintenant** sur le plan en cours. **Modifier** ouvre l’éditeur, et le menu ⋮ contient **Copier le programme vers…**, **Enregistrer le programme sous…**, **Programmes enregistrés…** et **Copier depuis…**.

La carte en cours a un contour et une pastille **En marche**. Une pompe Jecod n’a pas de bouton **Terminer le nourrissage**. Toute pompe Jecod qui peut se mettre en pause pour le nourrissage affiche les pastilles **5**, **10**, **15** et **30** min. Sur une Jecod Pro, la tuile Nourrissage des types de vague fait la même chose, pour 10 minutes. Par un Cora Max éloigné de l’aquarium, une pompe Jecod ne se nourrit que 10 minutes. Une pompe qui ne peut pas se nourrir pour le moment en donne la raison en une courte ligne sous les pastilles, et un appui long affiche la phrase complète. Un nourrissage lancé depuis le téléphone est aussi terminé par le Cora Max : à la fin du temps, la pompe revient à son programme.

Vous pouvez écrire les programmes journaliers des pompes Jecod au mur comme sur votre téléphone. L’éditeur est le même, avec un graphique de la journée, le bloc choisi et une rangée de boutons. Les plans de la carte Programme sont seulement à lire : toute modification du programme passe par l’éditeur, et rien n’est envoyé avant que vous touchiez **Appliquer** dans l’éditeur. Un programme choisi dans **Programmes enregistrés…** ou **Copier depuis…** s’ouvre de la même façon dans l’éditeur. Si vous fermez l’éditeur avec des modifications non enregistrées, il vous le demande d’abord. Plus de détails dans [Programmer l’équipement](/help/mobile-schedules).

### Copier un programme {#copying-a-schedule}

**Copier depuis…** reprend le programme d’une autre pompe de brassage, sur n’importe quel aquarium servi par ce Cora Max : une pompe Jecod ou Hydor. Chaque plan reçoit le mode le plus proche dont dispose cette pompe, les vitesses sont limitées à ce qu’elle peut faire, et **Ce qui change sur cette pompe** liste chaque changement. **Charger dans l’éditeur** place la copie dans l’éditeur de cette pompe. Rien n’est envoyé avant que vous y touchiez **Appliquer**. Une pompe dont Cora n’a pas encore lu le programme est grisée, avec la raison.

**Copier le programme vers…** donne cette journée à d’autres pompes de chaque aquarium que ce Cora Max dessert (Jecod ou Hydor), chacune affichée comme *Aquarium · Pompe*. Cochez les pompes et touchez **Vérifier**. Rien n’est encore envoyé. **Vérifier les copies** liste chaque pompe avec son état, **Non enregistré**, **Enregistré sur la pompe** ou **Échec** avec la raison, et le nombre de changements qu’elle reçoit. **Ouvrir l'éditeur** ouvre l’éditeur propre de cette pompe sur la journée copiée, et seul son propre enregistrement l’envoie, à cette pompe seulement. Si un enregistrement échoue, le brouillon est gardé pour que vous puissiez réessayer. Si vous partez alors que certaines pompes ne sont pas enregistrées, Cora demande d’abord *Abandonner les copies non enregistrées ?*

### Faire tourner en opposition à une autre pompe {#jecod-anti-sync}

Dans l’éditeur de programme, **Anti-sync depuis** charge la journée d’une autre pompe Jecod du même aquarium dans l’éditeur de cette pompe, avec chaque vitesse inversée : 30 % là-bas devient 70 % ici. Les périodes d’arrêt et de nourrissage restent telles quelles. Choisissez l’autre pompe dans **En opposition avec quelle pompe ?** Rien n’est envoyé à cette pompe avant que vous touchiez **Appliquer**. Si aucune autre pompe Jecod de l’aquarium n’a de programme, Cora dit *Aucune autre pompe Jecod de ce bac n’a de programme à inverser.*

La page d’un doseur Jecod a la même carte **Consommation** que sur votre téléphone : **Utiliser ce doseur pour le suivi de consommation** pour le doseur et le produit **Compte comme** de chaque tête. Voir [Consommation](/help/mobile-dosing#consumption).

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


## EcoTech, Inkbird et caméras {#ecotech-inkbird-and-cameras}

Vous les ajoutez ici avec **Ajouter un appareil** ou sur votre téléphone, et un Cora Max de l’aquarium fait la lecture.

### EcoTech {#ecotech}

Les lampes Radion et les doseurs Versa ont chacun leur propre page. Les alertes de consommables d’un Versa sont sous **Alertes** dans le menu à trois points ; les alertes d’une Radion sont sous **Paramètres** dans ce menu. [Lampes et doseurs EcoTech](/help/mobile-ecotech) donne les détails. L'onglet **Appareil** d'un Versa a la même carte **Consommation** que sur votre téléphone.

**Rechercher maintenant** demande à ce Cora Max de chercher l’appareil tout de suite, avec les mêmes messages que sur votre téléphone. S’il dit qu’il ne capte pas l’appareil, **Redémarrer le Bluetooth de Cora Max et rechercher à nouveau** redémarre un instant le Bluetooth de ce Cora Max et cherche de nouveau. Cela coupe un instant chaque liaison Bluetooth de ce Cora Max. Les détails sont dans [Lampes et doseurs EcoTech](/help/mobile-ecotech#look-for-it-now).


### Inkbird {#inkbird}

Un moniteur d’air ambiant Inkbird a sa propre page sur le Cora Max. Elle affiche les mesures et rien d’autre.

### Caméras et surveillance de l’écumeur {#cameras}

Pour afficher une caméra au mur, ajoutez une tuile **Caméra** dans l’[éditeur du tableau de bord](/help/max-dashboard-editing). Touchez la tuile pour ouvrir la caméra en plein écran. Ses boutons s’estompent au bout de quelques secondes, et un appui les fait revenir.

Avec la surveillance de l’écumeur activée, la tuile caméra et la vue plein écran affichent le niveau du godet et l’âge de la mesure, par exemple *Godet 42 % · il y a 5 min*. La puce passe à l’orange à moins de 10 points de votre niveau d’alerte et au rouge quand il est atteint. Sur la caméra en plein écran, **Alerte à 80 %** (ou votre niveau) ouvre **Alerte du godet de l'écumeur**, où vous réglez le niveau. Vous recevez une seule notification quand le godet est vraiment à ce niveau. La puce indique aussi dans combien d’heures le godet devrait être plein, par exemple *Plein dans ~6 h* en troisième ligne sur la petite tuile. Le niveau affiché est la valeur médiane des cinq derniers contrôles, une image aberrante ne le déplace donc pas. Un vrai changement apparaît après environ trois contrôles (30 à 45 minutes), et un vidage n’est compté que pour un godet rempli à au moins 40 %.

La configuration d’une caméra et de la surveillance de l’écumeur est expliquée dans [Caméras et surveillance de l’écumeur](/help/mobile-cameras).

## GNC {#gnc}

Vous ajoutez une lampe GNC BluRay X ici avec **Ajouter un appareil → GNC** ou sur votre téléphone, et le Cora Max placé à côté la lit en Bluetooth. Gardez ce Cora Max près de la lampe. Orage et Couleurs s’exécutent sur le Cora Max qui lit l’équipement de l’aquarium (le [Cora Max principal](/help/max-devices#primary-cora-max)).

**Couleurs** fonctionne aussi depuis un second Cora Max du foyer. La commande passe par le cloud jusqu’au Cora Max qui lit la lampe.

Une lampe GNC est listée dans **Appareils** sur Cora Max, dans un groupe **GNC** à elle, avec une ligne par lampe. Touchez la ligne pour ouvrir la page de la lampe. Vous pouvez aussi la mettre sur le tableau de bord : ajoutez une tuile **Éclairage** dans l’[éditeur de tableau de bord](/help/max-dashboard-editing) et choisissez la lampe par son nom. La tuile affiche le nom de la lampe, sa température de LED la plus élevée ou son programme, et **Orage** pendant qu’un orage dure. Avant la première mesure, elle indique **En attente de la lampe GNC**. Touchez la tuile pour ouvrir la page de la lampe.

La page Lumières et les outils de l’éditeur de programme fonctionnent de la même façon pour les lampes GNC que pour les lampes ATI (voir [ATI Straton X](#ati-straton-x)). Les réglages de **Tamisé**, **Photo** et **Poissons** sont partagés par toutes les lampes GNC de l’aquarium.

La page affiche les températures de la lampe avec un avertissement quand elle chauffe, ses effets et les couleurs qu’elle montre en ce moment. Si votre compte GNC est associé sur le téléphone, elle affiche aussi le programme du jour sous forme de graphique. L’anneau **Luminosité** correspond au canal le plus lumineux du programme, comme sur une lampe ATI : il met tout le programme à l’échelle pour que son canal le plus lumineux atteigne la valeur. **100 %** est votre programme tel que réglé. Quand vous le relâchez, Cora dit *Luminosité réglée à 60 %* et propose **Annuler**. La barre du bas propose **Programme**, **Orage**, **Tamisé**, **Photo**, **Poissons** et **Couleurs**. **Tamisé**, **Photo** et **Poissons** demandent chacun pour combien de temps (1, 5, 15, 30 ou 60 minutes) ; ensuite la lampe reprend son programme. Plus de détails dans [Lampes GNC](/help/mobile-gnc#brightness-and-modes). Sur la page des éclairages, **Tout l’aquarium** applique l’anneau, **Modifier le programme** et **Utiliser ce programme** à chaque lampe sélectionnée, car les lampes d’un même aquarium GNC partagent un programme. **Puissance lumineuse actuelle** affiche seulement une puissance estimée, calculée à partir des 140 W nominaux de la lampe, sans PAR. Avant chaque changement de programme, Cora garde une copie du précédent, sous **Avant chaque modification** avec **Restaurer**.

Sous **Paramètres** dans le menu à trois points, les **Alertes** de la lampe ont deux interrupteurs : **La lampe ne répond plus** et **Alerte de surchauffe**.

- **Orage** demande *Combien de temps l’orage doit-il durer ?* Choisissez 1, 5, 15, 30 ou 60 minutes. Le bouton compte à rebours **Arrêt dans 10 s**, puis devient **Arrêter l’orage**. Après un arrêt, la lampe reprend son programme en une dizaine de secondes.
- **Couleurs** ouvre sept barres. Faites glisser une barre et la lampe suit en quelques secondes. Les couleurs manuelles durent jusqu’à 30 minutes, avec un compte à rebours. Touchez **Retour au programme** pour arrêter plus tôt.
- **Programme** (et **Modifier le programme** au-dessus du graphique) ouvre l’éditeur du programme que la lampe exécute en ce moment. Modifiez les points puis enregistrez : un modèle GNC est copié et la lampe reçoit la copie. **Programmes** ouvre les programmes de votre compte GNC, avec **Utiliser ce programme**, **Modifier le programme**, **Dupliquer**, **Supprimer le programme**, **Nouveau programme** et **Rétablir le programme GNC par défaut**. Un modèle ne peut pas être modifié (*Dupliquez un modèle pour le modifier.*). Dans l’éditeur, vous pouvez aussi renommer le programme et ajouter une description. Sans compte associé, il indique *Associez votre compte GNC sur le téléphone pour modifier le programme de cette lampe.*

Une scène peut aussi lancer ou arrêter un orage, avec l’étape **Contrôler une lampe GNC**. Vous pouvez aussi le demander à Cora à la voix : *« Lance un orage sur la lampe du récif pendant 10 minutes. »* (Cora Max 0.28.192 ou plus récent). Voir [Scènes sur Cora Max](/help/max-automation) et [Parler à Cora](/help/max-voice). Les orages, les couleurs et le reste apparaissent dans le [Journal d’activité](/help/max-activity).

**Paramètres** dans le menu à trois points de la page ouvre les réglages de la lampe, où **Lire les lampes toutes les** règle la fréquence de lecture de la lampe par le Cora Max (30 minutes au départ). **Changer de Wi-Fi** fait passer la lampe sur un autre réseau Wi-Fi, mais il est désactivé tant qu’il n’a pas été testé (*Cette commande est désactivée tant qu’elle n’a pas été testée*). Il n’existe que sur le Cora Max principal.

Tout le reste, y compris l’association de votre compte GNC, le retrait de la lampe et l’alerte de surchauffe (avertissement à 57 °C, critique à 60 °C, avec un interrupteur), se trouve sur votre téléphone. Voir [Lampes GNC](/help/mobile-gnc).

## ATI Straton X {#ati-straton-x}

Vous ajoutez une lampe ATI Straton X ici avec **Ajouter un appareil → ATI**, ou depuis le téléphone (**Appareils**, **Ajouter**, marque **ATI**), application ATI Reef Pilot fermée. Le Cora Max à proximité la lit et la commande en Bluetooth : gardez donc ce Cora Max près de la lampe.

Sur le Cora Max, la lampe apparaît sur la page Éclairage avec les lampes Radion et GNC. Elle affiche :

- Le programme du jour sous forme de graphique, les six canaux (**UV**, **Bleu 1**, **Bleu 2**, **Blanc 1**, **Blanc 2**, **Rouge**) et l’anneau de **Luminosité**. La **Luminosité** correspond au canal le plus lumineux du programme : l’anneau met tout le programme à l’échelle pour que son canal le plus lumineux atteigne la valeur, et vos points modifiés sont conservés.
- **Modifier le programme** et **Programmes**. La lampe ne peut pas indiquer son propre programme : Cora affiche donc le dernier qu’elle a envoyé. Avant chaque changement de programme, Cora enregistre le programme précédent sous **Avant chaque modification** (les 20 derniers sont conservés), de sorte que vous pouvez y revenir. Vous pouvez passer à un programme intégré ou enregistrer l’actuel sous un nom.
- **Tamisé**, **Photo** et **Poissons** : des modes minutés, 15 minutes par défaut, après lesquels la lampe reprend son programme. **Couleurs** règle les six canaux pendant 15 minutes.

La page Lumières propose **Tout l’aquarium** et chaque lampe. **Tout l’aquarium** affiche le **PAR moyen** et la **Puissance totale**, en ne comptant que les lampes en ligne. Chaque lampe n’apparaît qu’une fois.

L’éditeur de programme propose **Décaler** (par pas de 15 minutes), **Fin** (allonge ou raccourcit la fin du plateau par pas de 15 minutes) et **Charger depuis une autre lampe** (aussi entre marques, avec les canaux mis en correspondance). Un programme enregistré peut être utilisé sur toutes les lampes ATI de l’aquarium, et les réglages de **Tamisé**, **Photo** et **Poissons** sont partagés par toutes les lampes ATI ou GNC de l’aquarium.

Le PAR (à 30 cm et à 60 cm) et les watts affichés sont des estimations calculées à partir des niveaux des canaux, et non mesurées par la lampe.

Les réglages comprennent une carte **Modes** (le niveau d’atténuation, de 5 à 100 %, et les couleurs de **Photo** et **Poissons**, avec le bouton **Par défaut**), **Régler l’horloge** (le fuseau horaire n’est envoyé que s’il diffère de celui de l’aquarium), l’intervalle de lecture et les alertes, toutes activées par défaut : **La lampe ne répond plus**, **Alerte de surchauffe** (quand **LED 1**, **LED 2** ou le contrôleur atteint 60 °C) et **Horloge décalée de plus de 5 min** (vous pouvez régler les minutes de 1 à 60).

Une scène peut passer à un programme intégré ou enregistré, lancer **Tamisé**, **Photo** ou **Poissons** pendant 1 à 60 minutes ou l’arrêter, ou régler la luminosité, avec l’étape **Contrôler une lampe ATI Straton X**. Cora Assistant peut lire la lampe et, après votre confirmation, lancer ou arrêter un mode, passer à un programme intégré ou régler la luminosité. Les actions apparaissent dans le [Journal d’activité](/help/max-activity) sous **ATI**.

**Modifié hors de Cora.** Si la lampe exécute un autre programme que la copie de Cora, par exemple parce que vous l’avez modifié dans ATI Reef Pilot, Cora Max reprend le programme de la lampe comme programme de Cora et n’envoie rien à la lampe. La page de la lampe dit « Modifié hors de Cora 09:07 : Cora affiche maintenant le programme de la lampe. L'ancien est dans Programmes. », et [Journal d’activité](/help/max-activity) indique « Le programme de la lampe a été modifié en dehors de Cora ». Cora Max attend 10 minutes après un enregistrement depuis Cora avant de le faire, car les lampes peuvent encore être en train de se transmettre le programme.

**Enregistrer comme programme.** Dans l’éditeur de programme ATI, l’icône de marque-page (**Enregistrer comme programme**) demande un nom (jusqu’à 60 caractères) et enregistre les points que vous modifiez comme un programme dans **Programmes**. Un message nomme le programme enregistré. Rien n’est envoyé aux lampes. Un programme enregistré peut servir sur toutes les lampes ATI de l’aquarium.

Pour enregistrer le programme que vous modifiez comme programme nommé :

1. Sur la page de la lampe, touchez **Modifier le programme**.
2. Touchez l’icône de marque-page à côté de **Charger depuis une autre lampe**.
3. Saisissez un nom (il commence par le nom actuel du programme), puis touchez **Terminé**.

![Enregistrer comme programme dans l’éditeur de programme ATI sur Cora Max](img/max-ati-save-as.webp "Enregistrer comme programme demande un nom. Rien n’est envoyé aux lampes.")

**Lumière lunaire.** L’icône de lune (**Lumière lunaire et saisons**) sur la page Lumières ouvre la feuille **Lumière lunaire**. Tant que Cora n’a pas de réglage de lumière lunaire pour l’aquarium, l’interrupteur montre ce que les lampes exécutent : une lumière lunaire activée dans ATI Reef Pilot apparaît donc comme activée. L’afficher n’écrit rien, et un réglage que vous faites dans Cora prévaut dès lors.

Cora n’appaire pas la lampe, ne la réinitialise pas, ne met pas son firmware à jour et ne modifie pas ses réglages Wi-Fi. Si elle ne répond pas, vérifiez que Reef Pilot est fermée sur tous les téléphones, que la lampe est alimentée et que le Cora Max est à portée Bluetooth. Plus de détails dans [Lampes ATI Straton X](/help/mobile-straton).

## Hydor {#hydor}

Les pompes Hydor Koralia Wi-Fi s’ajoutent ici avec **Ajouter un appareil → Hydor** ou sur votre téléphone, et se retirent sur votre téléphone. Le Cora Max principal de l’aquarium envoie chaque commande aux pompes par votre Wi-Fi, il doit donc être sur le même réseau qu’elles. Les pompes reçoivent seulement des commandes et ne renvoient rien, la page montre donc ce que Cora a envoyé en dernier. **À propos de cette pompe** l’explique sur la page.

Un second Cora Max de l’aquarium qui n’est pas sur le Wi-Fi des pompes peut aussi les contrôler : ses commandes passent par Cora Cloud jusqu’au Cora Max sur le Wi-Fi des pompes.

Ouvrez une pompe depuis **Appareils**, où sa ligne indique par exemple *Pompe de brassage · 60%*. Pour en mettre une sur le tableau de bord, ajoutez une tuile **Pompe de brassage** dans l’[éditeur de tableau de bord](/help/max-dashboard-editing) et choisissez la pompe. La tuile affiche le débit et ce que la pompe exécute.

Son état s’affiche dans la ligne de titre, à côté du nom de la pompe, par exemple *En ligne · réglé par Cora à 08:53*.

La page de la pompe est organisée comme la page [Jecod](#jecod) :

- L’interrupteur et le motif en cours. Celle des deux cartes ci-dessous, **Manuel** ou **Programme**, qui fonctionne a un contour et une pastille **En marche**.
- **Nourrissage** : **5 min**, **10 min**, **15 min** ou **30 min**. La pompe s’arrête pendant la pause, puis Cora rétablit ce qu’elle faisait. Seule, une pompe Hydor ne tient un arrêt qu’environ 10 à 20 minutes : Cora Max renvoie donc l’arrêt tant que dure le nourrissage, et la pompe reste arrêtée pendant toute la pause. Pendant la pause, la barre du haut fait le compte à rebours (*Nourrissage · 7:42 restantes*) et affiche **Terminer le nourrissage**, qui y met fin plus tôt.
- **Manuel** : touchez un mode (**Vague**, **Doux**, **Constant**, **Aléatoire** ou **Nuit**) et réglez **Débit**, **Débit bas** et **Période de vague**. Cora l’enregistre sur la pompe comme un programme à un seul créneau, car un réglage en direct seul revient au programme enregistré au bout d’environ 10 à 20 minutes. Si la pompe exécute peut-être un programme de l’application Hydor, Cora demande, la première fois que vous l’éteignez ou la réglez ici : *Remplacer le programme de l’application Hydor ?*
- **Programme** : touchez son en-tête pour le lancer. Il affiche le graphique de la journée et la liste des plans, avec **maintenant** sur le plan en cours. **Créer** ou **Modifier** ouvre l’éditeur de programme, où vous ajoutez jusqu’à 48 plans à l’heure pile ou à la demie, puis touchez **Appliquer**. Rien n’est envoyé avant cela. Les plans ne peuvent pas se chevaucher. Si une partie de la journée n’a aucun plan, Cora vous le dit avant d’enregistrer, et la pompe est alors arrêtée. Si vous fermez l’éditeur avec des modifications non enregistrées, il vous le demande d’abord.
- Le menu du programme : **Copier le programme vers…**, **Enregistrer le programme sous…**, **Programmes enregistrés…** et **Copier depuis…**. Un programme enregistré (**Charger dans l’éditeur**) ou copié s’ouvre dans l’éditeur de programme, et seul **Appliquer** l’envoie. **Copier le programme vers…** et **Copier depuis…** fonctionnent comme décrit dans [Copier un programme](#copying-a-schedule). Enregistrer un programme sur la pompe remplace toute sa journée.

Si une commande échoue, un message en donne la raison, par exemple *La pompe n’a pas répondu. Vérifiez qu’elle est connectée au Wi-Fi.* Plus de détails dans [Pompes Hydor Koralia Wi-Fi](/help/mobile-hydor).

Sous les cartes, une note indique *Cette pompe ne fait que recevoir des commandes et ne renvoie rien. Ainsi, l'application Hydor n'affichera pas un programme réglé ici.* Le bouton **(i)**, *Comment Cora communique avec cette pompe*, l’explique.


Une multiprise Meross fonctionne de la même façon : Cora Max la trouve sur votre réseau domestique et commute chaque prise comme une prise à part entière. Plus dans [Multiprises Meross sur Cora Max](/help/max-meross). Cora n’est pas affiliée à Meross.

## Groupes de lampes et carte de lumière {#light-groups-and-map}

### Groupes de lampes {#max-light-groups}

Un groupe de lampes est un ensemble nommé de lampes de l’aquarium, de toute marque, affiché par une seule tuile du tableau de bord. Pour en créer un, ajoutez ou modifiez une tuile **Éclairage** dans l’[éditeur du tableau de bord](/help/max-dashboard-editing). Dans la liste des lampes, touchez **Nouveau groupe de lampes**, saisissez un **Nom du groupe** (jusqu’à 40 caractères), cochez les **Lampes de ce groupe** (au moins deux, jusqu’à 24) et touchez **Enregistrer le groupe**. Quand un groupe que vous avez créé est sélectionné sur la tuile, **Modifier le groupe** le renomme ou change ses lampes, et **Supprimer le groupe** le supprime. Supprimer un groupe ne touche pas à ses lampes.

Les lampes ATI Straton X que Reef Pilot a regroupées sont listées comme **ATI Straton X, groupe 1**, **ATI Straton X, groupe 2** et ainsi de suite. Cora les lit sur les lampes, vous ne pouvez donc pas les modifier dans Cora. Si un groupe que vous avez créé contient exactement les lampes d’un groupe ATI, seul le vôtre est listé.

Touchez une tuile de groupe pour ouvrir la page Lumières avec seulement les lampes du groupe, de toutes les marques sur une seule page. **Tout l’aquarium** y agit sur les lampes du groupe ensemble. Plus dans [Groupes de lampes](/help/mobile-lights#light-groups).

### La carte de lumière {#max-light-map}

Touchez **Carte de lumière** (un cube) sur la page Lumières. La **Carte de lumière** montre le PAR et le spectre estimés de tout l’aquarium. Elle utilise le programme de chaque lampe à l’heure affichée, l’endroit où les lampes sont suspendues et la taille de l’aquarium.

- L’aquarium en 3D, avec le PAR en nuage de points dans l’eau. **3D**, **Coupe en long**, **Coupe en travers** et **Vue du dessus** règlent la vue. Une coupe passe par le point choisi. Faites glisser pour faire tourner l’aquarium. Pour zoomer, utilisez deux doigts, la molette de la souris ou les boutons + et −. **Réinitialiser la vue**, ou un double toucher, ramène la vue.
- Une mention en haut dit **Estimation · non calibrée**, **Estimation · positions des lampes supposées** ou **Étalonné le** avec une date. **Afficher où le PAR atteint au moins** (**Tout**, **Mous**, **LPS**, **SPS** ou **Élevé**) masque les points sous ce PAR.
- **Point.** Touchez l’aquarium, ou déplacez les curseurs **Depuis la gauche**, **Depuis l’arrière** et **Profondeur** (les boutons − et + déplacent d’un centimètre). Cora affiche le PAR à cet endroit, ce qu’apporte chaque lampe et le spectre.
- **Lire la journée** fait défiler la carte sur la journée selon les programmes de toutes les lampes, avec un curseur pour l’heure.
- Si les positions ne sont qu’une première estimation, la mention en haut le dit. Placez les lampes avec **Positions des lampes**.

La barre du haut propose **Calibrer avec un PAR-mètre** et **Positions des lampes**. Elles fonctionnent comme sur le téléphone : voir [Positions des lampes](/help/mobile-lights#light-layout) et [Étalonner avec un PAR-mètre](/help/mobile-lights#light-calibration). L’espace libre entre les lampes est mesuré entre les bords de leurs faces, pas entre leurs centres. Sous **Lampes au-dessus de cet aquarium**, désactivez une lampe qui n’éclaire pas l’aquarium.

![La carte de lumière sur Cora Max, avec le nuage de PAR et le spectre en un point](img/max-light-map.webp "La carte de lumière à 13:55 (Lire la journée) : le PAR dans l’aquarium et le spectre au point choisi.")

![Disposition des lampes sur Cora Max, avec deux lampes au-dessus de l’aquarium et l’écart entre elles](img/max-light-layout.webp "Placer les lampes : cochez les lampes au-dessus de cet aquarium, puis placez chacune. L’écart entre leurs bords est affiché.")

![Étalonner avec un PAR-mètre sur Cora Max](img/max-light-calibration.webp "Pour chaque mesure, indiquez où vous avez tenu le capteur et ce qu’il affichait, puis touchez Ajouter la mesure.")

### Lire le spectre {#max-reading-the-spectrum}

Le spectre de la page d'une lampe et de la carte de lumière est **estimé à partir des réglages de votre lampe**. Rien n'est mesuré : il ne peut donc pas montrer une LED en panne ni une lampe vieillie. Une lampe pour laquelle Cora n'a pas de modèle n'affiche aucun spectre.

Le graphique montre des bandes de couleur nommées. Touchez une bande pour lire son rôle.

- **Le bleu roi et le cyan** sont les mieux étayés et favorisent la couleur fluorescente, avec une intensité suffisante.
- **Le violet** fait briller certains pigments à vos yeux. Rien de solide ne montre qu'il modifie le corail lui-même.
- **Le vert, l'ambre et le rouge** changent surtout l'aspect du bac à vos yeux.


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
- Vous ne pouvez changer un programme Jecod depuis un autre Cora Max que si le Cora Max de l’aquarium a lu la pompe dans la dernière heure, et jamais pour une pompe qui ne communique qu’en Bluetooth. Un seul **Appliquer** depuis là envoie au plus 12 changements, alors envoyez une grosse modification en plusieurs fois.

## Ce qui a été changé, et par quoi {#what-was-changed-and-by-what}

Chaque action est enregistrée avec ce qui l’a causée. Plus de détails dans [Journal d’activité sur Cora Max](/help/max-activity).
