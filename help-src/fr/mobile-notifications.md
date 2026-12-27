---
title: Notifications
description: Choisissez les notifications reçues sur votre téléphone, gardez des nuits calmes, relisez ce que vous avez manqué sous la cloche et réparez celles qui n’arrivent pas.
section: Cora Mobile
reviewed: 2026-11-29
order: 25
group: Alerts and automation
---

**Paramètres → Notifications** décide quelles notifications de Cora arrivent sur votre téléphone. Cette page explique aussi la cloche, les nuits calmes, et ce qu’il faut vérifier quand rien n’arrive.

![Paramètres, Notifications dans Cora Mobile](img/mobile-notifications.webp "Chaque catégorie a son propre interrupteur.")

## Ce qui peut être envoyé {#categories}

La carte en haut indique si ce téléphone autorise les notifications de Cora (**Notifications activées** ou **Notifications désactivées**). Sous **Notifications de l’application**, chaque catégorie a son propre interrupteur :

| Catégorie | Couvre |
|---|---|
| **Alertes de paramètres** | La chimie de l’eau hors d’une plage que vous avez réglée, et la notification de *retour à la normale* quand elle y revient |
| **Rappels d’entretien** | Les tâches que vous avez programmées, comme les changements d’eau, et un rappel unique de noter votre premier test quand un nouvel aquarium n’a toujours aucune mesure après trois jours |
| **Pannes d’équipement** | Un appareil qui signale un problème, par exemple un Trident qui a arrêté de tester. Aussi un appareil qui [ne remonte plus de mesures](/help/mobile-alerts#stopped-reporting), les alertes de la surveillance de l’écumeur (godet plein, écumeur à l’arrêt, production en baisse ou en forte hausse), une dose manquée et une automatisation qui a échoué |
| **Consommables bientôt épuisés** | Réactif, eau d’appoint, réservoirs de dosage, et un flacon de déchets plein |
| **Rapport ICP prêt** | Vos résultats ICP sont analysés et prêts à lire |

Quand vous désactivez une catégorie, elle n’envoie plus de notifications. Cora enregistre quand même l’événement, et vous le retrouvez sous la cloche.

Ces interrupteurs appartiennent à votre compte : ils s’appliquent donc à tous les téléphones sur lesquels vous êtes connecté.

:::warning "Alertes de paramètres" ne concerne que la chimie
Cet interrupteur ne couvre pas tout ce que l’aquarium peut vous dire. Un Trident qui a arrêté de tester est une **Panne d’équipement**. Un réactif qui s’épuise relève de **Consommables bientôt épuisés**. Chacun a son propre interrupteur. Si vous comptez depuis longtemps sur les Alertes de paramètres, vérifiez les deux autres.
:::

Le flacon de déchets compte comme un consommable même s’il se remplit au lieu de se vider. C’est quelque chose à vider avant qu’il n’arrête les tests.


### Notifications sans interrupteur {#other-notifications}

Quelques notifications ne figurent pas dans cette liste :

- Le briefing quotidien de Reef Buddy. Vous choisissez quand il arrive avec **Heure du briefing**, la ligne juste sous Notifications dans les Paramètres. Avec le forfait gratuit, il n’y a pas de notification de briefing. Plus de détails dans [Reef Buddy](/help/mobile-reef-buddy).
- Les notifications de forfait : des rappels d’essai 7 jours et 1 jour avant la fin de l’essai et à sa fin, et un avertissement quand vous avez utilisé 80 % et 100 % de votre quota mensuel de Cora Assistant. Voir [Forfaits](/help/mobile-plans).
- Les alertes de fuite d’un capteur de fuite. Elles arrivent toujours en notification et ne peuvent pas être désactivées ; désactiver **Alertes de paramètres** ne les fait pas taire non plus.

## Garder des nuits calmes {#quiet-at-night}

Cora Mobile n’a pas de réglage d’heures calmes. Une alerte de paramètre est envoyée dès que la mesure sort de votre plage, de jour comme de nuit. Voici comment garder une nuit calme :

- Utilisez le mode Concentration ou Ne pas déranger de votre téléphone. Les notifications de Cora attendent en silence et vous les retrouvez sous la cloche le matin. Si vous voulez que les vraies urgences vous réveillent, laissez passer Cora.
- Désactivez les catégories dont vous n’avez pas besoin la nuit. Les consommables et l’entretien peuvent en général attendre. Un interrupteur reste toutefois désactivé toute la journée.
- Allongez le délai d’une règle. Si une alerte vous réveille sans cesse pour un problème que vous connaissez déjà, augmentez son **Délai entre les alertes**. Voir [Délais entre alertes](/help/mobile-alerts#cooldowns).
- Choisissez quand arrivent les rappels. Chaque tâche d’entretien a une heure **Me le rappeler à**, et Reef Buddy utilise votre **Heure du briefing** (8:00 sauf si vous la changez).

Sur Cora Max, **Atténuation nocturne** baisse la luminosité de l’écran la nuit, et dans la section Son et voix, vous pouvez désactiver **Son d’alerte** et **Alertes vocales**. Ces deux réglages restent désactivés jusqu’à ce que vous les réactiviez. Voir [Paramètres de Cora Max](/help/max-settings).

:::warning Ne coupez pas ce que vous voudriez entendre
Un chauffage bloqué en marche à 3 h du matin, c’est exactement l’alerte que vous voulez recevoir. Si vous mettez votre téléphone en silence la nuit, laissez passer Cora dans Concentration ou Ne pas déranger, pour qu’une alerte comme celle-là puisse encore vous parvenir.
:::

## La cloche {#the-bell}

La cloche se trouve en haut à droite des onglets principaux. Elle contient tout ce que Cora a signalé, du plus récent au plus ancien, que cela ait été envoyé ou non. Le chiffre indique combien vous n’en avez pas encore lu.

À l’intérieur, les notifications sont regroupées par **Aujourd’hui**, **Hier** et dates plus anciennes. Utilisez les puces d’aquarium en haut (**Tous**, ou un aquarium) pour réduire la liste. **Tout marquer comme lu** remet le compteur à zéro. **Tout effacer** vide la boîte de réception après confirmation, et c’est irréversible.

Consultez-la après une journée loin de votre téléphone, ou quand une catégorie que vous avez désactivée a signalé quelque chose.

## Si rien n’arrive {#if-nothing-is-arriving}

Vérifiez ces points dans l’ordre.

1. Regardez la carte en haut de **Paramètres → Notifications**. Si elle indique **Notifications désactivées**, ce téléphone bloque Cora. Touchez **Ouvrir les Paramètres** et autorisez les notifications. Tant qu’elles sont bloquées, rien n’arrive sur ce téléphone, quels que soient les interrupteurs en dessous.
2. Vérifiez l’interrupteur de la catégorie sous **Notifications de l’application**.
3. Vérifiez le mode Concentration ou Ne pas déranger de votre téléphone.
4. Demandez-vous s’il y avait quelque chose à envoyer. Reef Buddy reste silencieux les jours où rien n’a changé, et un compte gratuit ne reçoit pas de briefing. Une alerte déjà active attend la fin de son [délai](/help/mobile-alerts#cooldowns) avant de vous prévenir à nouveau.

Toujours rien ? Voir [Résolution de problèmes](/help/troubleshooting).

## Si trop de notifications arrivent {#if-too-much-is-arriving}

Regardez vos seuils avant de désactiver les notifications. Trop d’alertes veut souvent dire qu’une plage est plus serrée que ce que l’aquarium fait réellement, ou qu’une source a besoin d’être étalonnée. Plus de détails dans [Alertes et seuils](/help/mobile-alerts).

Désactiver une catégorie la fait taire entièrement. Si c’est une seule alerte qui arrive trop souvent, changez plutôt le **Délai entre les alertes** de cette règle. Il va de 15 minutes à 1 semaine. Les options de délai, et ce que fait Reporter sur Cora Max, sont dans [Délais entre alertes](/help/mobile-alerts#cooldowns).
