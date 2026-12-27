---
title: Alertes et seuils
description: Réglez la plage saine de chaque mesure, choisissez à quelle fréquence une alerte peut vous prévenir, et découvrez pourquoi un appareil "ne remonte plus de mesures".
section: Cora Mobile
reviewed: 2026-12-22
order: 24
group: Alerts and automation
twin: max-alerts
---

Vous recevez une alerte quand une mesure sort de la plage que vous avez réglée pour elle. Cette page explique comment régler ces plages, ce qui se passe quand une alerte se déclenche, et combien de temps Cora attend avant de dire qu’un appareil ne remonte plus de mesures.

Pour ouvrir la page **Seuils d’alerte**, touchez **Seuils d’alerte** sur le tableau de bord, sous **Plus pour cet aquarium → Historique**. Les plages d’alerte se trouvent aussi dans Paramètres → votre aquarium → **Seuils d’alerte**.

![L’onglet Actives de la page Seuils d’alerte dans Cora Mobile](img/mobile-alerts.webp "Les alertes actives, chacune avec sa gravité, ce qui l’a déclenchée et quand, plus Voir la règle et Expliquer cette alerte.")

## La page Seuils d’alerte {#alert-center}

Il a deux onglets. **Actives** liste les alertes en cours, avec un badge de comptage. **Règles** contient les règles qui les déclenchent.

Chaque alerte active affiche le paramètre et l’aquarium, la mesure qui l’a déclenchée, une courte explication, une puce de gravité, le type de règle qui s’est déclenchée (**Seuil** ou **Taux de variation**) et le moment du déclenchement. Elle a deux boutons :

- **Voir la règle** ouvre la règle qui est derrière, pour que vous puissiez ajuster la plage. Sur une alerte de doseur, comme une tête DŌS ou ReefDose presque vide ou une dose manquée, ce bouton devient **Ouvrir le doseur**. Il ouvre la page de ce doseur avec ses alertes.
- **Expliquer cette alerte** ouvre Cora Assistant avec une question sur l’alerte prête à envoyer. Vérifiez-la, modifiez-la si vous voulez, puis envoyez-la.

## L’onglet Règles {#rules}

![L’onglet Règles](img/mobile-alert-rules.webp "Les règles regroupées par paramètre, chacune avec son propre interrupteur.")

Les règles sont regroupées par paramètre. Chaque règle a son propre interrupteur sur sa ligne, pour que vous puissiez en désactiver une sans l’ouvrir. Une ligne indique aussi **Se déclenche maintenant** tant que son alerte est en cours, ou quand elle s’est déclenchée pour la dernière fois (ou **Jamais déclenchée**).

Les règles d’une tête de dosage portent le nom de la tête et de ce qu’elles surveillent, par exemple *Iode · jours restants* ou *Iode · restant*. Une dose manquée apparaît comme *Iode · dose manquée*. Chaque DŌS et chaque ReefDose a ici une seule ligne, et les alertes de ses têtes ne sont pas listées une par une. Touchez la ligne pour ouvrir la page de ce doseur. Voir [Alertes des doseurs](/help/mobile-device-control#doser-alerts).

En bas :

- **Ajouter les règles recommandées** ajoute celles des règles recommandées par Cora qui manquent. Il ignore un paramètre qui a déjà une règle. Sur un aquarium sans aucune règle, ce bouton indique **Ajouter les règles par défaut**.
- **Ajouter une règle personnalisée** crée une règle à vous. Choisissez le paramètre et le **Type de règle**, **Seuil** ou **Taux de variation**. Le bouton **Ajouter une règle** en bas à droite fait la même chose.

### Modifier une règle {#editing-a-rule}

Touchez la ligne d’une règle pour l’ouvrir. Vous y trouvez :

- **Minimum d’alerte** et **Maximum d’alerte**, la plage elle-même. Laissez-en un vide pour un plafond ou un plancher.
- **Recommandé**, qui remet la plage suggérée par Cora.
- **Plage de la jauge (affichage Cora)**, avec **Min. de la jauge** et **Max. de la jauge**. Ils ne règlent que l’échelle de la jauge sur Cora Max. Ils ne déclenchent jamais d’alerte.
- **Délai entre les alertes**, expliqué [plus bas](#cooldowns).
- **Activée**, et un bouton de suppression.

Une règle de panne d’appareil, comme un Trident à court de réactif, n’a pas de plage. Vous choisissez seulement son délai.

## Régler une plage {#setting-a-range}

Les paramètres que Cora peut évaluer ont une plage cible. Les valeurs par défaut viennent du type et de l’âge de votre aquarium lors de sa configuration, et c’est un bon point de départ. Si un paramètre n’a pas de plage utilisable, Cora ne l’évalue pas, et son widget reste gris neutre.

Le plus rapide pour changer une plage est de faire un appui long sur le widget du paramètre dans le tableau de bord. Cela ouvre ses seuils. Un appui normal ouvre plutôt la page du paramètre.

![La feuille de modification du seuil de pH dans Cora Mobile](img/mobile-threshold-sheet.webp "Minimum et maximum d’alerte, la plage de la jauge pour Cora Max, et le délai entre les alertes.")

Si le paramètre n’a pas encore de règle, les champs démarrent sur la valeur par défaut de Cora et une note en dessous l’indique. Changez n’importe quelle valeur pour régler la vôtre.

Vous pouvez régler :

- une plage, avec un bas et un haut, pour des choses comme l’alcalinité ou la température
- un plafond, avec seulement un haut, pour ce qui peut être bas sans problème, comme les nitrates ou les phosphates
- un plancher, avec seulement un bas

:::tip Réglez la plage où votre aquarium tourne vraiment
Les valeurs par défaut ne sont qu’un point de départ. Un aquarium pauvre en nutriments à 6 dKH n’est pas « dans l’erreur » parce qu’un tableau dit 8–9. Réglez la plage où vous tournez, et Cora vous prévient quand *vous* dérivez.
:::

## Ce qui déclenche une alerte {#what-triggers-an-alert}

Une alerte se déclenche quand une mesure franchit un seuil. Cora vérifie chaque mesure à son arrivée. Pour un appareil qui remonte des mesures en continu, comme un contrôleur ou une sonde, une nouvelle alerte demande deux mesures de suite hors de votre plage, du même côté : une mesure isolée n’en déclenche donc pas. Un test que vous saisissez, un résultat ICP ou une mesure AquaWiz compte tout de suite, car chacun est un test à part.

Une règle de taux de variation surveille la vitesse à laquelle un paramètre bouge plutôt que sa position. Utilisez-la quand la vitesse d’un changement compte plus que le chiffre.

Une fois qu’une alerte est en cours, elle ne vous prévient pas sans cesse de la même chose. Le [délai](#cooldowns) de la règle décide quand elle peut vous prévenir à nouveau.

## Où apparaissent les alertes

- La cloche, en haut à droite des onglets principaux, garde votre historique. Le chiffre indique combien vous n’en avez pas lu. Plus de détails dans [Notifications](/help/mobile-notifications).
- Une notification push arrive sur votre téléphone si cette catégorie est activée.
- Le widget du tableau de bord passe à l’orange ou au rouge.
- Cora Max affiche les mêmes alertes à l’écran.

## Quand un équipement demande de l’attention {#equipment-faults}

Certaines alertes concernent l’équipement, pas une mesure. Quand un appareil comme un Trident ou une pompe Jecod signale une panne, Cora envoie une notification qui nomme l’aquarium et l’appareil, par exemple *« Aquarium principal : Pompe de remontée demande de l’attention »*. Elle dit aussi ce qui ne va pas, comme un rotor bloqué. Quand la panne disparaît, vous en recevez une deuxième : *« Aquarium principal : Pompe de remontée fonctionne de nouveau »*. Les deux relèvent de **Pannes d’équipement** dans **Paramètres → Notifications**.

Un AquaWiz KH Controller déclenche le même type d’alerte, pour tout AquaWiz et sans Cora Max, quand :

- sa pompe doseuse signale une panne ;
- sa sonde pH est défaillante ou proche de la fin de sa vie.

Quand le supplément d’alcalinité s’épuise, l’alerte utilise le seuil réglé sur le contrôleur. Vous pouvez toujours le changer sur la page **Seuils d’alerte**. Un niveau de boîte à eau qui reste bas ou haut pendant plus d’une heure déclenche aussi une alerte, mais cela demande la lecture horaire par le Cora Max (voir [Contrôler l’équipement depuis Cora Max](/help/max-device-control#aquawiz-hourly)) : la lecture cloud d’AquaWiz toutes les 12 heures ne le transmet pas.

Si Cora Max ne peut pas confirmer qu’une tête DŌS s’est arrêtée après un dosage manuel, vous recevez une fois une notification critique, *« [Tête] : dose peut-être encore »*. Une bannière rouge sur la page de cette tête, sur le téléphone et sur Cora Max, vous dit d’ouvrir Apex Fusion et de remettre la tête sur Auto, et Cora continue d’essayer de l’arrêter. Une fois la tête vérifiée dans Apex Fusion, touchez **J’ai vérifié la tête dans Fusion** sur la bannière et confirmez. Sur le téléphone, la demande passe par le Cora Max de l’aquarium, et le téléphone indique *« Cora Max a été invité à effacer l’avertissement. Il disparaît ici dès que Cora Max l’a fait. »*


Une lampe EcoTech Radion peut déclencher le même genre d’alerte : un défaut (chaleur, ventilateur ou LED), une horloge décalée de plus de 5 minutes, ou une LED trop chaude. Choisissez lesquelles sous **Alertes** dans les **Paramètres Radion** (voir [EcoTech](/help/mobile-ecotech#radion)). Les alertes de recharge d’un doseur Versa sont dans [Consommables](/help/mobile-consumables).


## Votre appareil répondant n’écoute plus {#not-listening}

Un Cora Max de votre maison, l’**Appareil répondant**, écoute « Hey Cora ». S’il est en ligne mais n’écoute plus depuis plus de 15 minutes, vous recevez *« [Nom] : n’écoute plus « Hey Cora » »*. Redémarrez ce Cora Max, ou choisissez-en un autre dans **Paramètres → Cora Assistant**. Quand il écoute de nouveau, vous recevez *« [Nom] : écoute de nouveau »*. Vous ne recevez pas cette alerte si l’interrupteur **Mot d’activation** est désactivé. Elle relève de **Pannes d’équipement** dans **Paramètres → Notifications**. Un Cora Max hors ligne a sa propre alerte.

## Un appareil ne remonte plus de mesures {#stopped-reporting}

Quand un appareil connecté devient silencieux, Cora envoie *« [Appareil] : ne remonte plus de mesures »*. Cela ne veut pas dire que l’appareil est en panne, seulement que Cora n’en a pas eu de nouvelles depuis un moment. Vous recevez une deuxième notification, *« [Appareil] : remonte de nouveau des mesures »*, quand il revient.

Le temps d’attente de Cora dépend de l’appareil :

| Appareil | Cora attend |
|---|---|
| Neptune Apex | Environ 30 minutes sans mise à jour |
| Red Sea ReefBeat | Environ 30 minutes |
| AquaWiz | Environ 25 heures, car AquaWiz ne laisse Cora lire son cloud que toutes les 12 heures |
| Pompes Jecod | Trois lectures manquées d’affilée, à l’intervalle de lecture de la pompe (90 minutes avec les 30 par défaut) |
| Hydor | Trois vérifications manquées d’affilée, à l’intervalle de vérification de la pompe (90 minutes avec les 30 par défaut) |
| EcoTech Radion et Versa | Trois lectures manquées d’affilée, à l’intervalle de lecture du réseau (90 minutes avec les 30 par défaut). Si vous réglez un délai plus long sous **La lampe ne répond plus**, Cora attend ce délai |
| GNC | Trois lectures manquées d’affilée, à l’intervalle de lecture de la lampe, et jamais moins d’une heure (90 minutes avec les 30 par défaut). Que le Cora Max ou votre compte GNC associé ait des nouvelles de la lampe compte dans les deux cas |
| ATI Straton X | **La lampe ne répond plus** : trois lectures manquées d’affilée, selon l’intervalle de lecture de la lampe, et jamais moins d’une heure. Les réglages de la lampe ont aussi l’**Alerte de surchauffe** (LED 1, LED 2 ou le contrôleur à 60 °C ; elle se lève quand tous sont sous 57 °C) et l’alerte d’horloge (**Horloge décalée de plus de 5 min** ; vous réglez les minutes). Les trois sont activées par défaut |
| Caméra | Cora Max vérifie chaque caméra de votre réseau toutes les 5 minutes. Sans réponse pendant 15 minutes, l’alerte se déclenche, avec le nom de la caméra, et elle s’efface toute seule quand la caméra répond de nouveau. Une caméra n’est surveillée qu’une fois que Cora Max l’a jointe au moins une fois |
| Moniteur d’air ambiant Inkbird | Trois lectures manquées d’affilée, à l’intervalle propre du moniteur (15 minutes avec les 5 par défaut) |

Ce qu’il faut vérifier dépend de la façon dont Cora lit l’appareil.

- Apex, ReefBeat, Hydor et Jecod sont lus par un Cora Max en Wi-Fi. Vérifiez l’alimentation et le Wi-Fi de l’appareil, et que le Cora Max qui le lit est allumé et en ligne.

- EcoTech, GNC, ATI et Inkbird sont lus par un Cora Max en Bluetooth. Vérifiez l’alimentation, que l’appareil est à portée Bluetooth du Cora Max, et que le Cora Max est allumé.

- AquaWiz est lu par votre compte chez le fabricant. Vérifiez la connexion du compte sur la page de l’appareil dans Cora Mobile.


Ces notifications relèvent de **Pannes d’équipement** dans **Paramètres → Notifications**.


Un aquarium Red Sea peut aussi afficher un bandeau, *« Les relevés Red Sea ne se mettent plus à jour »*, quand aucun téléphone ni aucun Cora Max ne lit son équipement ReefBeat. Touchez-le pour choisir un **Cora Max principal**. La solution complète est dans [Résolution de problèmes](/help/troubleshooting#red-sea-readings-have-stopped-updating).

## Choisir ce qui vous parvient {#choosing-what-reaches-you}

Dans **Paramètres → Notifications**, vous choisissez quelles catégories peuvent vous envoyer une notification. Voir [Notifications](/help/mobile-notifications), qui explique aussi comment [garder des nuits calmes](/help/mobile-notifications#quiet-at-night).

Reef Buddy n’a pas d’interrupteur à lui. Son horaire est la ligne **Heure du briefing**, juste sous Notifications dans les Paramètres. Avec le forfait gratuit, il n’y a pas de notification de briefing.

:::note Cora reste silencieux sauf si quelque chose a changé
Le briefing quotidien est une seule notification par aquarium et par jour. Un jour où rien ne demande votre attention, il reste en général silencieux au lieu de vous dire que tout va bien. Si Cora vous envoie une notification, quelque chose a changé.
:::

## Délais : à quelle fréquence la même alerte peut vous prévenir {#cooldowns}

Chaque règle a son propre **Délai entre les alertes**. Vous le réglez quand vous ajoutez ou modifiez la règle. Une règle qui n’en a jamais eu utilise 1 h.

Le délai ne masque pas l’alerte. Il limite seulement la fréquence des notifications. La mesure est toujours évaluée, et l’alerte reste sur le widget et sous la cloche pendant tout ce temps.

Vous pouvez choisir 15 min, 30 min, 1 h, 2 h, 4 h, 8 h, 1 jour, 3 jours ou 1 semaine.

Un délai court convient à une mesure qui bouge vite, comme la température. Un délai long, jusqu’à une semaine, convient à quelque chose qui reste anormal pendant des jours en attendant une pièce, comme un Trident à court de réactif ou un réservoir de dosage vide.

:::note Reporter se trouve sur Cora Max
Cora Mobile n’a pas de bouton Reporter sur une alerte active. Reporter se trouve sur l’écran Cora Max à l’aquarium, et coupe l’alerte pendant le délai que vous avez choisi ici. Sur votre téléphone, le délai de chaque règle est le moyen de changer la fréquence à laquelle vous entendez parler de quelque chose.
:::

## Effacer une alerte {#clearing-an-alert}

Une alerte s’efface toute seule quand la mesure est revenue dans la plage avec une petite marge, par exemple 0,05 pour le pH ou 0,2 °C (0,36 °F) pour la température. Une mesure posée juste sur la limite ne déclenche ainsi pas l’alerte puis ne l’efface pas en boucle. Il n’y a rien à fermer. Vous recevez alors une notification, par exemple *« Aquarium principal : Alcalinité revenue à la normale »*. Si le problème revient plus tard, vous recevez une nouvelle alerte.

:::note Un pic isolé reste silencieux
Un appareil qui remonte des mesures en continu a besoin de deux mesures de suite hors plage avant qu’une nouvelle alerte se déclenche : un pic isolé est donc ignoré. Une sonde qui continue à faire des pics en déclenchera une quand même. Si une source n’est pas fiable, réétalonnez-la ou faites suivre au widget une autre source. N’élargissez pas le seuil.
:::

Parfois la mesure est fausse et l’aquarium va bien, par exemple quand une sonde a besoin d’être étalonnée. Dans ce cas, corrigez la source. Si vous élargissez un seuil pour faire taire une mauvaise sonde, vous manquerez aussi le prochain vrai problème.

## Désactiver une alerte {#turning-an-alert-off}

Désactivez l’interrupteur sur la ligne de la règle dans l’onglet **Règles**. Cora garde la règle et sa plage, pour que vous puissiez la réactiver sans tout reconfigurer.

Tant qu’une règle est désactivée, Cora n’évalue pas cette mesure. Son widget reste gris neutre et ne déclenche jamais d’alerte.

:::warning Désactivez un paramètre sans supprimer sa plage
Supprimer une règle n’empêche pas toujours Cora d’évaluer cette mesure. Les plages de référence par défaut colorent toujours la valeur et peuvent toujours alimenter le briefing. Utilisez l’interrupteur de la règle.
:::
