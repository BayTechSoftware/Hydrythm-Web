---
title: Caméras et surveillance de l’écumeur
description: Ajoutez une caméra Wyze, Tapo, Sonoff ou RTSP à Cora, regardez votre aquarium en direct et soyez averti avant que le godet de l’écumeur ne déborde.
section: Cora Mobile
reviewed: 2026-11-29
order: 17
group: Equipment
---

Ajoutez une caméra pour voir votre aquarium depuis Cora, sur votre téléphone et sur Cora Max, et pour laisser la surveillance de l’écumeur garder un œil sur le godet de l’écumeur. Commencez par **Appareils → Ajouter un appareil → Caméra**. Une caméra a besoin d’un Cora Max à l’aquarium, donc la ligne **Caméra** affiche **Nécessite Cora Max** tant que l’aquarium n’en a pas. Sur un aquarium dont l’appareil principal n’est pas un Cora Max, le Cora Max actif ayant le numéro le plus bas de l’aquarium fait le travail des caméras (images, la surveillance de l’écumeur et vérification des caméras), il continue donc de fonctionner.

## Ajouter une caméra {#adding-a-camera}

1. Allez dans **Appareils → Ajouter un appareil → Caméra**, puis **Ajouter une caméra**.
2. Choisissez le type : Wyze, Tapo, Sonoff ou **Autre caméra (RTSP)**.
3. Suivez les étapes que Cora affiche pour ce type. Elles vous disent quoi activer d’abord dans l’application de la caméra.
4. Remplissez le nom, l’adresse du flux, le nom d’utilisateur, le mot de passe et l’aquarium, puis touchez **Tester la connexion**. Quand la caméra répond, touchez **Ajouter la caméra**.

Votre téléphone doit être sur le même Wi-Fi que la caméra pendant l’ajout. L’adresse doit être sur votre réseau domestique, et vous saisissez le nom d’utilisateur et le mot de passe dans leurs propres champs, pas dans l’adresse.

Un aquarium peut avoir jusqu’à 4 caméras. Cora Max affiche *1 caméra sur 4 sur cet aquarium* pendant que vous en ajoutez une, et à la limite *4 caméras sur 4. Cet aquarium est complet : retirez une caméra pour en ajouter une autre.* Votre téléphone affiche le même décompte.

Les caméras Wyze, Tapo et Sonoff ont été testées (Wyze Cam v4, Tapo C120 et Sonoff Cam S3W). D’autres caméras qui proposent le RTSP peuvent aussi fonctionner.

| Caméra | Activez d’abord ceci |
|---|---|
| Wyze | Dans l’application Wyze, ouvrez la caméra, puis Settings, Advanced Settings, RTSP. Activez le RTSP, choisissez un nom d’utilisateur et un mot de passe, puis redémarrez la caméra. La caméra doit avoir le micrologiciel 4.52.17 ou plus récent. |
| Tapo | Dans l’application Tapo, ouvrez Paramètres, Paramètres avancés, Compte de la caméra et créez un nom d’utilisateur et un mot de passe. Ce n’est pas votre compte TP-Link. Une caméra Tapo ne peut faire tourner que deux de ces fonctions à la fois : Tapo Care, l’enregistrement sur carte SD et la diffusion vers d’autres applications. |
| Sonoff | Dans eWeLink, activez le RTSP pour la caméra et réglez son compte. Cora remplit pour vous un préréglage **Adresse Sonoff**. |
| Autre caméra (RTSP) | Activez le RTSP ou l’ONVIF dans l’application de la caméra, créez un identifiant pour la caméra, et saisissez l’adresse du flux indiquée dans son manuel. Laissez l’identifiant vide si votre caméra n’en a pas. |

**Gardez une adresse fixe pour la caméra.** Votre routeur peut donner une nouvelle adresse à une caméra, par exemple après une coupure de courant. Cora ne la joint plus et affiche **Vidéo indisponible**, alors que l’application de la caméra fonctionne toujours. La dernière étape de configuration de chaque type explique comment l’éviter : sur une caméra Tapo, Paramètres, Paramètres avancés, Paramètres réseau, Static IP (certains modèles anciens ou sur batterie ne l’ont pas) ; sur une caméra Wyze, qui n’a pas de réglage d’IP fixe, réservez l’adresse dans votre routeur (souvent appelé réservation DHCP) ; sur les autres caméras, réglez une IP fixe dans leur application ou réservez l’adresse dans le routeur. Si l’adresse a déjà changé, l’alerte indiquant que la caméra ne transmet plus ouvre la caméra, et **Modifier les adresses** prend la nouvelle. Quand une caméra manque deux vérifications de suite, Cora Max la cherche sur votre réseau domestique et passe elle-même à sa nouvelle adresse, à condition d’être sûre d’avoir trouvé la même caméra.

## Modifier une caméra {#changing-a-camera}

Ouvrez la caméra et utilisez son menu : **Renommer**, **Modifier les adresses**, **Changer le mot de passe** ou **Retirer l’appareil**. La retirer supprime aussi son mot de passe enregistré.

## La regarder {#watching-it}

![La page d’une caméra](img/mobile-camera.webp "La page de la caméra, avec l’image en haut et la carte Surveillance de l’écumeur en dessous.")

Une caméra peut être une tuile de votre tableau de bord, jusqu’à 3×2. Voir [Modifier votre tableau de bord](/help/mobile-dashboard-editing). Ouvrez-la pour **Plein écran** et **Pivoter**.

À la maison, avec votre téléphone sur le Wi-Fi de la caméra, Cora lit la **Vidéo en direct** directement depuis la caméra. Loin de chez vous, ou quand vous choisissez **Instantanés**, votre Cora Max prend des images fixes de la caméra et Cora les affiche en quasi-direct, mises à jour toutes les quelques secondes. Si Cora Max n’envoie pas d’images, la tuile l’indique.

## Surveillance de l’écumeur {#skimmer-watch}

:::note
La surveillance de l’écumeur ne sait pas encore où est le godet. Touchez **Marquer le godet** et faites glisser le cadre dessus.
:::

La surveillance de l’écumeur surveille le godet de l’écumeur grâce à une caméra et vous prévient avant qu’il ne déborde. Elle se trouve sur la page de la caméra, dans la carte **Surveillance de l’écumeur**.

![Marquer le godet](img/mobile-camera-mark-cup.webp "Faites glisser le cadre sur le godet : bord inférieur juste au-dessus de l’anneau du pied du godet, bord supérieur juste sous le rebord.")

1. Orientez la caméra vers le godet et activez **Surveiller le godet**.
2. Touchez **Marquer le godet**. Faites glisser le cadre sur le godet et tirez les coins pour l’ajuster : le bord inférieur juste au-dessus de l’anneau du pied du godet, là où se trouve le liquide quand le godet est vide, le bord supérieur juste sous le rebord, là où le godet est plein. Laissez l’anneau du pied hors du cadre : Cora Max pourrait le prendre pour le niveau du liquide. Ensuite, le bouton devient **Déplacer le cadre du godet**.
3. Videz le godet et touchez **Le godet est vide maintenant**. Cora prend une photo du godet vide pour comparer. Cela prend environ 10 secondes. Si vous déplacez la caméra ou le cadre, recommencez.
4. Faites glisser le curseur **Alerte à** jusqu’au niveau de remplissage qui doit vous prévenir. Gardez de la marge, car Cora vérifie toutes les 15 minutes.

![La carte Surveillance de l’écumeur sur la page d’une caméra](img/mobile-skimmer-watch.webp "Le godet est vide maintenant, la dernière mesure, les dernières 24 heures, Vérifier maintenant et les conseils pour la caméra.")

Cora Max vérifie le godet toutes les 15 minutes. La carte affiche la dernière mesure et son ancienneté, et la tuile caméra de votre tableau de bord affiche aussi le niveau du godet. **Vérifier maintenant** vérifie le godet tout de suite, ce qui prend environ 10 secondes. **Dernières 24 heures** montre comment le godet s’est rempli au fil de la journée.

Sous le graphique, la carte indique à quelle vitesse le godet se remplit en ce moment, par exemple **Remplissage +5,2 %/h**. En dessous, **Godets par jour** est un diagramme en barres des 30 derniers jours. Un godet par jour signifie que le godet s’est rempli une fois de vide à plein. Les barres pleines sont des jours complets. Les barres grises sont des jours avec des mesures manquantes ou un godet resté plein, la production y est donc sous-estimée. La barre contournée est aujourd’hui jusqu’à présent. Le graphique reste vide tant qu’il n’y a pas un jour de mesures.

Chaque contrôle donne une mesure, et le niveau affiché par Cora est la valeur du milieu des cinq derniers contrôles : une image étrange ne le fait donc pas bouger. Un vrai changement apparaît après environ trois contrôles (30 à 45 minutes). **Vérifier maintenant** ajoute une mesure tout de suite. Après avoir repéré le godet ou touché **Le godet est vide maintenant**, le décompte repart de zéro. Un vidage n’est compté que si le godet était plein à au moins 40 %. Un godet remis en place après une lecture « godet absent » ne compte comme vidé que s’il lit au moins 10 points sous le pic du jour et sous 30 %. Une seule image « pas de godet » entre des images normales ne relance pas le comptage, deux de suite le relancent. Une image vidéo cassée ne compte pas comme une image.

Quand le godet atteint votre niveau **Alerte à**, vous recevez une seule notification. Elle ne part que si le godet est vraiment à ce niveau, un godet que vous venez de vider ne peut donc pas la déclencher. Elle est envoyée sous **Pannes d’équipement**, alors gardez cette catégorie activée dans [Notifications](/help/mobile-notifications). Une fois le godet vidé, l’alerte peut se déclencher à nouveau.

### Autres alertes de la surveillance de l’écumeur {#skimmer-watch-output}

La surveillance de l’écumeur vous prévient aussi quand l’écumeur lui-même change. Ces alertes utilisent le même réglage **Pannes d’équipement** que l’alerte du godet.

| Notification | Arrive quand |
|---|---|
| **L'écumeur ne produit plus** | Le godet n’a pas monté depuis 12 heures alors qu’il n’est pas plein (24 heures quand le godet est lu vide, car la caméra ne voit pas la première fine couche). Demande 3 jours d’historique |
| **Production de l'écumeur en baisse** | Deux jours complets de suite sous la moitié des godets par jour habituels. Demande 7 jours d’historique |
| **Production de l'écumeur en forte hausse** | Un jour à plus de 2,5 fois les godets par jour habituels. Demande 7 jours d’historique |

Le titre commence par le nom de l’aquarium, et le message dit quoi vérifier, par exemple la pompe de l’écumeur, le niveau d’eau et l’arrivée d’air. Pour éteindre quelque chose quand le godet est plein, utilisez le déclencheur **Godet d'écumeur plein** dans les [Automatisations](/help/mobile-automation).

### Apprendre le niveau à Cora {#skimmer-watch-teach}

Si le niveau affiché par Cora est faux, montrez-lui où se trouve vraiment le liquide. Cora Max garde ce que vous lui apprenez et s’en sert lors des vérifications suivantes de ce godet.

- **Définir le niveau** ouvre l’image mesurée la plus récente du godet avec une échelle en pourcentage (100 % en haut du cadre, 0 % en bas). Faites glisser la ligne jusqu’à la surface du liquide dans le godet : pas sur la mousse au-dessus, ni sur les taches de la paroi. **Ligne 1 % plus haut** et **Ligne 1 % plus bas** la déplacent par petits pas. Touchez **Enregistrer**. Cora Max vérifie ensuite à nouveau le godet tout de suite (*Enregistré. Cora Max vérifie à nouveau le godet maintenant.*). S’il n’y a pas encore d’image mesurée, la carte indique *Il n’y a pas encore d’image mesurée du godet. Attendez la prochaine vérification du godet, puis réessayez.* Un niveau réglé ainsi est une correction : il fixe le pic à votre niveau et ne compte ni montée, ni vidange, ni durée.
- **N %, c’est juste ?** La carte pose cette question sur la mesure qu’elle vient de faire, avec **Oui** et **Ajuster**, jusqu’à ce que vous lui ayez appris 3 niveaux, puis chaque fois que Cora Max n’est pas sûr. **Oui** apprend ce niveau (*Merci, Cora Max en tient compte pour apprendre.*), et **Ajuster** ouvre **Définir le niveau**.
- **N niveaux appris**, sous les boutons, compte les niveaux que vous avez appris.
- **Pas sûr (N %)** signifie que Cora Max voit un second niveau presque aussi probable que le premier ; il peut donc continuer d’afficher le niveau précédent (N %) au lieu de changer. Apprenez-lui le bon niveau avec **Définir le niveau**.

L’apprentissage est facultatif : la surveillance de l’écumeur fonctionne sans.

### Si la mesure semble fausse {#skimmer-watch-problems}

| La carte indique | Que faire |
|---|---|
| **Lumière trop forte derrière le godet** | Éteignez ou déplacez la lumière derrière le godet. Voir les conseils pour la caméra plus bas |
| **Pas sûr (faible confiance)** | L’image était difficile à lire. Vérifiez les conseils pour la caméra, puis touchez **Vérifier maintenant** |
| **Pas sûr (N %)** | Cora Max voit un second niveau presque aussi probable. Touchez **Définir le niveau** et faites glisser la ligne jusqu’à la surface du liquide. Voir [Apprendre le niveau à Cora](#skimmer-watch-teach) |
| **Marquez d'abord le godet** | Touchez **Marquer le godet** et dessinez le cadre |
| **Non étalonné : videz le godet et touchez Le godet est vide maintenant** | Videz le godet, puis touchez **Le godet est vide maintenant** |
| **Cadre déplacé : étalonnez à nouveau** | Vous avez déplacé le cadre. Videz le godet et touchez à nouveau **Le godet est vide maintenant** |
| **Cora Max n'a pas pu obtenir d'image de la caméra.** | Vérifiez que la caméra est allumée et que le Cora Max de l’aquarium est en ligne |
| **La dernière vérification a échoué.** | Touchez **Vérifier maintenant**. Si cela échoue encore, voir [Résolution de problèmes](/help/troubleshooting) |
| **Pas encore de mesure. Cora Max vérifie toutes les 15 minutes.** | Attendez la première vérification, ou touchez **Vérifier maintenant** |

### Conseils pour la caméra {#camera-tips}

**Conseils pour la caméra** sur la carte vous donne les mêmes conseils qu’ici.

- Réglez la vision nocturne de la caméra sur Activée (infrarouge en permanence), pas sur Auto, pour que chaque image soit la même de jour comme de nuit.
- Réglez le projecteur de la caméra sur Manuel et laissez-le éteint. Les bulles et l’eau de la décantation comptent comme du mouvement et le rallument sans cesse.
- Évitez que des lumières fortes n’éclairent la caméra de face depuis l’arrière du godet.

### Sur Cora Max {#skimmer-watch-on-cora-max}

![Des tuiles caméra sur Cora Max, l’une affichant le niveau du godet de l’écumeur](img/max-skimmer-watch.webp "Sur Cora Max, la tuile caméra affiche le niveau du godet et l’âge de la mesure.")

Sur Cora Max, la tuile caméra et la caméra en plein écran affichent **Godet** avec le niveau de remplissage et l’âge de la mesure. La puce passe à l’orange quand le godet est à moins de 10 points de votre niveau d’alerte et au rouge quand il l’atteint. Sur la caméra en plein écran, le bouton **Alerte à** ouvre **Alerte du godet de l'écumeur**, où vous pouvez aussi changer le niveau. Pendant une vérification, l’image en direct peut se figer quelques secondes. Plus de détails dans [Contrôler l’équipement depuis Cora Max](/help/max-device-control).

La puce indique aussi dans combien de temps le godet devrait être plein, par exemple *Godet 36 % · il y a 5 min · Plein dans ~6 h*. C’est le nombre d’heures, arrondi, avant que le godet n’atteigne 100 %, et jamais moins de 1 h. Il est recalculé à chaque mesure d’après les 2 dernières heures de remplissage, et masqué tant que le godet ne se remplit pas, près du haut (95 % ou plus) ou quand la mesure est ancienne. Sur la petite tuile caméra, c’est une troisième ligne, **Plein dans ~6 h**. Cora Mobile affiche la même puce sur l’image de la caméra et sur la tuile du tableau de bord, et n’ajoute les heures que là où toute la ligne tient.

## Ce que deviennent les images {#pictures}

À la maison, la vidéo est lue directement depuis la caméra et n’est pas enregistrée. Loin de chez vous, une seule image fixe par caméra est gardée, et chaque nouvelle remplace la précédente. La surveillance de l’écumeur garde la dernière image du godet marqué, les 24 dernières heures de mesures de remplissage (des nombres uniquement) et une petite image du godet vide. Elles sont supprimées quand vous retirez la caméra ou supprimez votre compte. La [politique de confidentialité](/privacy-policy.html) donne tous les détails.
