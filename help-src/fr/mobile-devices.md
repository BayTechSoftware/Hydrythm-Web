---
title: Ajouter, modifier et retirer des appareils
description: Voyez chaque appareil selon ce qu’il fait, filtrez par bac, marque ou problèmes, vérifiez son état, ajoutez, attribuez, renommez et retirez l’équipement.
section: Cora Mobile
reviewed: 2026-11-29
order: 11
group: Equipment
twin: max-devices
---

L’onglet **Appareils** sert à ajouter, attribuer, renommer, vérifier et retirer chaque équipement. Il est découpé en sections selon ce que fait l’appareil, et chaque section démarre repliée.

![L’onglet Appareils](img/mobile-devices.webp "La ligne de santé, les filtres Bac, Marque et Afficher, puis une carte repliée pour chaque type d’appareil.")

## La page Appareils {#the-devices-page}

### La ligne de santé {#devices-health-line}

Sous le titre, une ligne résume votre équipement : **18 appareils · Tout fonctionne** en vert, ou **18 appareils · 2 à vérifier** en orange. Elle devient rouge quand de l’eau ou une panne est en jeu. Touchez la partie qui parle de vérification et **Afficher** passe sur **À vérifier**. La ligne ne compte que les appareils, et ceux qui sont inactifs depuis un moment n’y figurent pas. Elle reste masquée pendant le chargement et quand vous n’avez aucun appareil.

### Filtres {#devices-filters}

Trois sélecteurs se trouvent sous la ligne de santé. Avec un grand texte, ils passent sur une deuxième ligne.

- **Bac** : **Tous**, ou un aquarium. Il n’apparaît que si vous avez plusieurs aquariums.
- **Marque** : **Toutes les marques**, ou une marque. Tout ce que fabrique Cora compte pour une seule marque, **Cora**, qui figure en premier dans le menu, suivie des autres marques de A à Z. Il n’apparaît que si vous avez plusieurs marques.
- **Afficher** : **Tous** ou **À vérifier**.

Le téléphone garde vos choix tant que Cora Mobile reste ouvert.

### Sections {#devices-sections}

Une section n’apparaît que si vous avez un appareil de ce type. Elles se suivent toujours dans cet ordre :

| Section | Ce qu’elle contient |
|---|---|
| **Hubs et contrôleurs** | Cora Max et Neptune Apex |
| **Alimentation et prises** | Prises commandables |
| **Capteurs** | Sondes et capteurs qui donnent une mesure, comme la température, le pH, la salinité ou le TDS, plus les moniteurs d’air Inkbird |
| **Pompes et brassage** | Pompes de brassage et pompes de remontée, comme Jecod et ReefRun, plus les pompes Hydor |

| **Éclairage** | Chaque éclairage que Cora commande |

| **Dosage** | ReefDose, DŌS et distributeurs Jecod, plus les doseurs Versa |
| **Osmolateur (ATO)** | ReefATO+ |
| **Testeurs** | AquaWiz et Trident |

| **Caméras** | Vos caméras |


Chaque section est une carte avec une icône, son nom, un compteur, une note d’état à droite et une flèche. Touchez la carte pour l’ouvrir. Une carte repliée montre une ligne d’aperçu avec des noms d’appareils, les trois premiers puis **+5** pour le reste, par exemple *Pompe de remontée, Écumeur, Chauffage +5*.

Une section où de l’eau est détectée ou qui a une panne s’ouvre toute seule et reste ouverte jusqu’à ce que vous la refermiez. Avec **À vérifier**, toutes les sections qui ont un problème sont ouvertes.

La note d’état dit **Tout va bien** en vert quand au moins un appareil est connu pour fonctionner. Sinon elle liste les problèmes, le plus grave d’abord, deux au plus puis **+2** : **Eau détectée** ou **2 fuites**, **1 panne**, **3 hors ligne**, **1 batterie faible**. Un **1 inactif** estompé se trouve à côté.

Dans une section, un appareil avec de l’eau ou une panne passe en premier, puis ceux qui demandent votre attention, puis les autres de A à Z. Un appareil hors ligne depuis plus d’une semaine passe en dernier et est estompé.

### Une ligne d’appareil {#device-rows}

Une ligne montre l’icône de l’appareil avec une petite pastille d’état dans le coin, son nom (sur deux lignes au plus), une ligne en mots simples, un badge d’aquarium si besoin et une flèche. Touchez-la pour ouvrir la page de l’appareil.

La ligne dit ce que l’appareil mesure ou ce qu’il fait, par exemple *Température 25,1 °C*, *Sec*, *Eau détectée*, *Batterie 15 %* ou *En ligne*. Les mesures sont en mots simples : **Temp. air**, **Température**, **Humidité**, **CO₂**, **TDS**, **pH**, **ORP**, **Salinité**, **Détecteur de fuite**. Les lignes n’affichent ni code de modèle ni numéro de série. Un appareil devenu silencieux indique **Vu il y a 3 h**, et au bout d’une semaine **Hors ligne depuis le 21 juil.**.


La section **Hubs et contrôleurs** liste toujours le Cora Max de l’aquarium sous le nom **Ce Cora Max**. Une ligne Neptune Apex n’apparaît que si vous en avez vraiment un.

### À quel aquarium appartient un appareil {#devices-tank-badge}

Avec **Tous** les aquariums, chaque appareil physique est listé une seule fois, même s’il sert plusieurs aquariums. Son badge les énumère : **RS**, puis **RS · WB100**, puis **RS +2** au-delà de deux. Deux appareils identiques sont numérotés dans tout le foyer, par exemple Cora Max 1 et Cora Max 2.

Un appareil qui n’appartient à aucun aquarium affiche **Aucun bac**. Il reste dans la liste sous chaque filtre d’aquarium, pour que vous puissiez le trouver et l’attribuer.

### Appareils inactifs {#devices-inactive}

Un appareil hors ligne depuis plus de 7 jours est inactif. Il est estompé, passe en dernier dans sa section, indique **Hors ligne depuis le 21 juil.** et ne compte pas comme demandant votre attention. La section affiche à la place un **1 inactif** estompé. Un détecteur de fuite qui a signalé de l’eau ou une panne continue d’être compté.

### Ce qui demande votre attention {#devices-needs-attention}

Un appareil demande votre attention quand il signale une fuite ou une panne, quand il est hors ligne ou quand sa batterie est faible. Un appareil que Cora ne peut pas vérifier n’est jamais compté comme en bon état, ni comme un problème.

### Appareils Bluetooth {#devices-bluetooth}

Un Cora Max lit les appareils EcoTech, GNC, ATI Straton et Inkbird en Bluetooth selon un calendrier, ils ne sont donc pas jugés comme un appareil toujours connecté. Après deux lectures manquées plus 5 minutes (environ 65 minutes avec la lecture habituelle toutes les 30 minutes), la ligne passe à l’orange et indique **Pas de nouvelles depuis 1 h**. Elle n’est pas encore comptée comme demandant votre attention. Au bout de 6 heures, l’appareil est hors ligne : rouge, compté, avec **Hors ligne depuis 14:20** (aujourd’hui) ou **Hors ligne depuis le 21 juil.**. Un doseur Versa est plus strict. Il est en retard après une lecture manquée plus 5 minutes (environ 35 minutes) et hors ligne après 2 heures. Quand tous les Cora Max qui lisent l’appareil sont eux-mêmes hors ligne, la ligne est grise, indique **Inconnu, Cora Max est hors ligne** et n’est pas comptée. La ligne de ce Cora Max dit ce qui ne va pas.

### Commander un appareil à distance {#remote-control}

La page d’un appareil indique si vous pouvez le commander à distance, par le Cora Max de l’aquarium : **Contrôle à distance : prêt**, ou **Contrôle à distance : indisponible** avec une raison. Les raisons sont *aucun appareil Cora de ce bac ne l’exécute en ce moment* et *l’appareil Cora qui l’exécute ne s’est pas manifesté depuis un moment*. Plus de détails dans [Plusieurs appareils Cora](/help/mobile-multi-device).


## Ajouter un équipement {#adding-equipment}

1. Dans l’onglet **Appareils**, touchez **+** (**Ajouter un appareil**) en haut. Tant que rien n’est listé, la page a aussi un bouton **Ajouter un appareil**.
2. Choisissez **Produits Cora** pour les appareils de Cora, ou **Autres marques** pour le reste : **Neptune Apex**, **Red Sea**, **Jecod** ou **AquaWiz**. **Autres marques** propose aussi **Mobius (EcoTech)**, **GNC**, **ATI**, **Inkbird**, **Hydor**, **Meross** et **Caméra**.
3. Suivez les étapes de la marque. Selon la marque, c’est une recherche sur le réseau, une adresse IP, une connexion à un compte ou une clé d’appareil. [Connecter votre équipement](/help/mobile-connections) donne les étapes pour chaque marque.
4. Choisissez l’aquarium auquel il appartient.

![La liste des marques dans Ajouter un appareil](img/mobile-add-device-brands.webp "Choisissez la marque de l’appareil que vous ajoutez.")


Une ligne qui a besoin d’un Cora Max à l’aquarium (EcoTech, GNC, ATI, Inkbird, Hydor et Caméra) est grisée et indique **Nécessite Cora Max** tant que l’aquarium n’en a pas.

:::note Sans Cora Max, certains équipements sont uniquement locaux
Les équipements Neptune Apex, Red Sea et Jecod sont joints par votre réseau domestique ou en Bluetooth. Sans Cora Max, l’écran d’ajout indique *Sans Cora Max, cette intégration fonctionne uniquement en local dans l'application Mobile.* Votre téléphone ne le lit et ne le commande que tant qu’il est sur le même réseau (ou à portée Bluetooth). Loin de chez vous, vous voyez les dernières mesures enregistrées par votre téléphone et ne pouvez pas le commander. Un Cora Max à l’aquarium le lit jour et nuit et transmet vos commandes. Plus de détails dans [Connecter votre équipement](/help/mobile-connections#local-only).
:::

Quand vous ajoutez un équipement depuis votre réseau, votre téléphone doit être sur le même réseau que l’équipement.

### Capacité Bluetooth {#bluetooth-capacity}

Un Cora Max partage son Bluetooth entre tous les équipements qu’il lit, il ne peut donc suivre qu’un certain nombre d’appareils. Quand vous ajoutez un réseau EcoTech, une lampe GNC, une lampe ATI, un moniteur Inkbird, ou une pompe Jecod qui se connecte en Bluetooth, Cora vérifie d’abord à quel point le Cora Max de l’aquarium est occupé. En général, vous ne voyez rien. Sinon, l’un de ces deux messages apparaît :

- **Le Bluetooth devient chargé** : *Ce Cora Max approche de sa limite Bluetooth. Davantage d'appareils pourraient être mis à jour moins souvent. Ajoutez un second Cora Max si vous prévoyez d'en ajouter d'autres.* Touchez **Continuer** pour ajouter quand même l’appareil, ou **Annuler**.
- **Limite Bluetooth atteinte** : *Ce Cora Max a atteint sa limite Bluetooth. Ajoutez un second Cora Max pour ces appareils.* L’appareil n’est pas ajouté. Touchez **OK**.

Cora vérifie le Cora Max principal de l’aquarium ou, si aucun n’est choisi, le Cora Max qui a le plus de place. Plus de détails dans [Plusieurs appareils Cora](/help/mobile-multi-device#primary-cora-max).

## Associer un Cora Max {#pairing-a-cora-max}

![L’écran Ajoutez votre Cora dans Cora Mobile, en recherche d’appareils](img/mobile-add-device.webp "Ajouter un appareil, puis Cora. Cora Mobile cherche sur votre Wi-Fi et en Bluetooth, avec la saisie manuelle de l’adresse IP en dessous.")

**Cora** est la façon d’associer un nouveau Cora Max. Il trouve les appareils déjà sur votre Wi-Fi, ou ceux à proximité en Bluetooth. S’il ne trouve pas le vôtre, utilisez **Saisir l’adresse IP manuellement** sur le même écran. La procédure complète est dans [Configurer Cora Max](/help/max-setup).

## La page d’un appareil {#a-devices-page}

Touchez n’importe quel appareil de la liste pour ouvrir sa page. Ses commandes sont sur la page. Un menu à trois points en haut à droite propose **Renommer**, **Alertes**, **Paramètres** et **Retirer l’appareil**, et n’affiche que ce que l’appareil prend en charge.

- **État** affiche son état, son **Modèle** et son **Micrologiciel** et, si l’appareil ne fonctionne pas normalement, la dernière fois que Cora a eu de ses nouvelles (**Dernière connexion**). Son numéro de série et ses autres identifiants (ID d’appareil, ID matériel, adresse MAC) restent masqués jusqu’à ce que vous touchiez **Afficher les détails**. Touchez **Masquer les détails** pour les refermer.
- **Aquariums**, sous **Paramètres** dans le menu, indique à quel aquarium (ou à quels aquariums) il est attribué, ou **Aucun aquarium assigné**. Touchez **Modifier** pour le réattribuer.
- **Connexion**, aussi sous **Paramètres**, est l’endroit où vous modifiez son adresse IP, ses identifiants ou sa clé d’appareil.
- **Retirer l’appareil** se trouve dans le menu.

Cora Max et Neptune Apex peuvent servir plusieurs aquariums, leur choix d’aquarium est donc une liste à cocher. Cora Max peut être attribué à quatre aquariums au plus. Voir [Plus d’un appareil Cora](/help/mobile-multi-device). Tout le reste sert un seul aquarium à la fois. En choisir un autre y déplace l’appareil et le retire de l’ancien.

:::warning Attribuez l’aquarium avant de vous fier aux mesures
Un appareil sans aquarium transmet quand même, mais ses chiffres ne vont nulle part. Si un appareil que vous venez d’ajouter n’apparaît sur aucun tableau de bord, vérifiez cela en premier.
:::

Ce que font les commandes de chaque marque est expliqué dans [Contrôler votre équipement](/help/mobile-device-control). Le paramètre qu’alimente chaque mesure d’un appareil se règle dans l’[Association des paramètres](/help/mobile-probes).

## Renommer {#renaming}

Ouvrez l’appareil et touchez **Renommer** dans son menu à trois points. Utilisez le nom que vous lui donnez au quotidien, comme « Remontée », « Gyre gauche » ou « Chauffage décantation ». Le nom apparaît sur les widgets, dans les alertes et dans tout ce que vous demandez à Cora.

Les noms peuvent faire jusqu’à 40 caractères. Laissez le nom vide pour revenir au nom propre de l’appareil. Si deux appareils du même type n’ont pas de nom, Cora les distingue par un code court après le nom. Cora n’utilise jamais un numéro de série comme nom. Partout où un appareil est listé, par exemple dans l’Association des paramètres ou dans l’éditeur de tableau de bord de Cora Max, il apparaît sous le nom que vous lui avez donné ; son numéro de série ou son ID ne se trouvent que derrière **Afficher les détails** sur sa page.

Le nouveau nom ne s’applique que dans Cora. Il ne change pas le nom dans l’application du fabricant.

## Vérifier qu’un appareil va bien {#health}

Commencez en haut de l’onglet Appareils. La ligne de santé dit **Tout fonctionne** ou combien d’appareils demandent votre attention, et la note de chaque section indique où regarder. Chaque ligne porte une petite pastille d’état sur son icône :

| Pastille | Ce qu’elle signifie |
|---|---|
| Grise | Cora ne sait pas encore |
| Verte | Répond normalement |
| Orange | Demande votre attention, par exemple une batterie faible ou un appareil Bluetooth en retard |
| Rouge | Hors ligne, ou alarme comme de l’eau ou une panne |

Pour en savoir plus, ouvrez l’appareil. Sa section **État** indique la dernière fois que Cora a eu de ses nouvelles. Vous voulez une heure récente et aucun avertissement.

| Ce que vous voyez | Signification |
|---|---|
| Une heure de mise à jour récente | Fonctionne normalement |
| « Mis à jour il y a 3 h » sur un appareil qui ne transmet que toutes les quelques heures | Rien d’anormal |
| « Impossible de joindre… » | Un problème de réseau, ou l’appareil est éteint |
| « … a refusé la connexion » | Le compte du fabricant doit être reconnecté. Ouvrez l’appareil et reconnectez-vous |
| « En attente de Cora Max » | Un moniteur Inkbird que vous venez d’ajouter : il apparaît dès qu’un Cora Max l’a lu |
| Des mesures plus anciennes pendant votre absence | Normal pour Apex, Red Sea et Jecod sans Cora Max à l’aquarium (voir plus haut) |
| Rien du tout | Il n’a jamais transmis. Vérifiez l’attribution à l’aquarium et la connexion |

Quand un appareil ne remonte plus de mesures, Cora peut vous alerter. Les délais sont dans [Alertes et seuils](/help/mobile-alerts). Pour tout le reste, voir [Résolution de problèmes](/help/troubleshooting).

## Retirer un appareil {#removing-a-device}

Ouvrez l’appareil et touchez **Retirer l’appareil** dans son menu à trois points, ou balayez sa ligne vers la gauche dans l’onglet Appareils. Cora vous demande de confirmer : *« {name} sera retiré de Cora. L'appareil lui-même n'est ni réinitialisé ni modifié. »*

**Vos mesures sont conservées.** Retirer un appareil arrête la collecte de nouvelles données par Cora. L’historique déjà recueilli reste sur l’aquarium, et tout widget qui l’utilisait garde ses mesures passées.

Vous perdez le lien en direct. Si l’appareil se connectait par un compte de fabricant, vous perdez aussi les identifiants enregistrés : il faudra vous reconnecter si vous l’ajoutez à nouveau.

:::tip Faire taire un appareil bruyant sans le retirer
Si un appareil fonctionne bien mais alerte trop souvent, changez ses seuils ou ses réglages de notification dans [Alertes et seuils](/help/mobile-alerts). Vous gardez la connexion et les données, et le bruit s’arrête.
:::
