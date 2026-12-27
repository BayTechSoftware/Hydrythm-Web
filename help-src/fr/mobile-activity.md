---
title: Journal d’activité et chronologie
description: Voyez chaque changement envoyé à votre équipement, qui ou quoi l’a demandé et s’il a marché, et lisez la chronologie de l’aquarium autour d’une date.
section: Cora Mobile
reviewed: 2026-12-22
order: 32
group: Records
twin: max-activity
---

Le Journal d’activité liste les tentatives de changer quelque chose sur votre équipement : prises allumées ou éteintes, cycles de nourrissage, dosages, réglages des pompes et des éclairages, programmes, et tout ce qu’une scène ou une automatisation a fait. Chaque ligne indique ce qui l’a demandé et ce qui s’est passé ensuite, y compris pour les demandes qui n’ont pas marché. Quand il y a une valeur, une tête ou un port, la ligne l’affiche.

Les commandes Hydor apparaissent dans le Journal d’activité, sur le téléphone et sur Cora Max, sous forme de lignes **Pompe de brassage** : par exemple *Éteint*, *Réglé sur Doux 35-45%*, *Programme lancé*, *Programme modifié*, *Mis en pause pour le nourrissage (10 min)*, *Nourrissage terminé*. Chaque ligne indique aussi ce qui l’a demandée.

Les actions sur une lampe GNC apparaissent aussi dans le Journal d’activité, sur le téléphone et sur Cora Max : lancement ou arrêt d’un orage (avec sa durée), début et fin des couleurs manuelles. Chaque ligne indique aussi ce qui l’a demandée, par exemple vous, une automatisation ou Cora à la voix.
Les actions de la lampe ATI Straton X apparaissent aussi dans le Journal d’activité, sous **ATI**, sur votre téléphone et sur le Cora Max. Chaque ligne indique aussi ce qui les a demandées.


Allez dans **Paramètres** et touchez la tuile **Journal d’activité**, ou ouvrez le tableau de bord et touchez **Journal d’activité** sous **Plus pour cet aquarium → Contrôle**. Depuis le tableau de bord, il s’ouvre sur cet aquarium. Choisissez ce qu’il faut afficher avec les puces en haut : **Tout**, **Maison** ou l’un de vos aquariums (voir [Tout, Maison et aquariums](#scopes)).

Un remplissage minuté d’un ReefATO+ apparaît comme **Remplissage minuté**. Si Cora Max n’a pas pu confirmer qu’une tête DŌS s’est arrêtée après un dosage manuel, le détail de la ligne le dit et vous demande d’ouvrir Apex Fusion et de remettre la tête sur Auto.

![Le Journal d’activité dans Cora Mobile](img/mobile-activity.webp "La légende des résultats en haut, puis chaque action avec son résultat, sa cause et son trajet.")

## Tout, Maison et aquariums {#scopes}

Pour voir ce qu’une scène ou une automatisation a fait, ouvrez le **Journal d’activité** et touchez **Maison** (ou **Tout**).

- **Une puce d’aquarium** liste ce qui s’est passé sur cet aquarium.
- **Maison** liste les actions qui n’appartiennent à aucun aquarium. Une scène ou une automatisation qui ne touche aucun aquarium, ou plusieurs, y dépose sa ligne **Scène**.
- **Tout** affiche tous les aquariums et Maison ensemble, du plus récent au plus ancien. La légende de chaque ligne commence par le nom de l’aquarium, ou **Maison**.

Sans aucun aquarium, Maison est la seule liste et les puces ne sont pas affichées.


## Changements faits en dehors de Cora {#outside-changes}

Certains équipements peuvent aussi être commutés sur l’appareil lui-même ou dans l’application de leur fabricant. Pour les prises Neptune Apex et les pompes Red Sea ReefRun, Cora le note aussi, comme **Modifié sur l’appareil**. Une prise Apex compte quand elle est mise à la main sur On ou Off. Ce que fait le programme Apex en Auto n’est pas noté.
C’est pareil pour les prises Meross.

Seuls les allumages et les extinctions sont notés, pas les vitesses ni les modes. Cora remarque le changement à sa lecture suivante : l’heure de la ligne peut donc avoir quelques minutes de retard. Les pompes Jecod sont notées aussi. Elles sont lues moins souvent, toutes les 30 minutes sauf réglage différent : leur ligne peut donc avoir ce retard. Rien n’est noté pour une commutation faite pendant que Cora ne lisait pas l’appareil, par exemple pendant que le Cora Max était éteint. Quand Cora ne peut pas dire qui l’a commuté, la ligne n’est pas ajoutée.

## Ce que signifient les résultats {#outcomes}

Chaque ligne porte un résultat. La même légende figure en haut de l’écran sous **CE QUE SIGNIFIENT LES RÉSULTATS**.

| Résultat | Signification |
|---|---|
| **Confirmé** | L’appareil a dit qu’il l’avait fait |
| **Non confirmé** | La demande est partie, mais rien n’est revenu. Elle a pu atteindre l’appareil, ou pas |
| **Refusé** | La demande a été refusée et ne s’est pas exécutée. Lisez la ligne pour savoir pourquoi |
| **Aucun changement** | L’équipement était déjà dans cet état, donc rien n’a été envoyé |

Un refus est différent des autres. *Aucun appareil n’a répondu à temps* signifie que la demande a peut-être quand même été exécutée. Vérifiez l’équipement avant de réessayer.

Une commande qui n’a rien fait sans le dire, c’est justement ce que vous cherchez ici. Les demandes échouées ou sans effet sont donc gardées avec celles qui ont marché.

## Ce qui l’a déclenchée {#causes}

Chaque ligne indique sa cause :

| Cause | Signification |
|---|---|
| **Cette application** | Vous l’avez touchée dans Cora Mobile |
| **Voix dans cette application** | Vous l’avez demandée à voix haute, sur ce téléphone |
| **Appui sur un Cora** | Quelqu’un a utilisé un écran Cora Max. La ligne indique lequel |
| **Voix sur un Cora Max** | Quelqu’un a parlé à un Cora Max |
| **Cora Assistant** | Vous avez demandé à Cora Assistant de le faire dans une conversation |
| **Règle d’automatisation** | Une [automatisation ou une scène](/help/mobile-automation) l’a fait. Une exécution de scène ou d’automatisation s’affiche comme une seule ligne **Scène**, *Scène lancée*, avec son nom |
| **Envoyé depuis Cora Cloud** | La demande est venue de votre compte par Cora Cloud |
| **Modifié sur l’appareil** | Commuté en dehors de Cora. Voir [Changements faits en dehors de Cora](#outside-changes) |
| **Source inconnue** | Enregistré avant que Cora sache d’où venaient les demandes |

## Par quel chemin {#route}

Chaque ligne a aussi une puce de trajet. Quand quelque chose tourne mal, la façon dont la demande a atteint votre équipement explique souvent pourquoi.

| Puce | Signification |
|---|---|
| **LAN** | Envoyé par votre propre réseau, directement à l’équipement |
| **VIA LE CLOUD** | Envoyé par votre compte, pour un équipement que Cora ne peut pas joindre directement |
| **ROUTE ?** | Enregistré avant le suivi des trajets, donc le trajet est inconnu |

Si vous avez plus d’un Cora Max, la ligne indique aussi lequel a exécuté la demande.

## La chronologie de l’aquarium {#tank-timeline}

Le Journal d’activité concerne l’équipement. La chronologie de l’aquarium, appelée **Histoire de l’aquarium** à l’écran, concerne l’aquarium. Elle présente les entrées du journal, l’entretien, les changements de population, les tests d’eau et les alertes par ordre de date, avec des étapes marquantes en chemin.

Pour l’ouvrir, allez dans le [journal](/help/mobile-journal) et touchez l’icône **Chronologie de l’aquarium** en haut. Utilisez les puces en haut pour n’afficher que **Journal**, **Entretien**, **Population**, **Tests d’eau** ou **Alertes**, ou **Tous**. **Charger l’histoire plus ancienne** remonte plus loin. Vous pouvez aussi ajouter une **Nouvelle entrée** ou en dicter une d’ici.

Utilisez le Journal d’activité quand vous voulez savoir *« qu’a fait cet équipement ? »*. Utilisez la chronologie quand vous voulez savoir *« que se passait-il autour de cette date ? »*.

:::note Utilisez la chronologie avec le journal
La chronologie rassemble ce que Cora a enregistré. Le journal contient ce que vous avez fait et pourquoi. Lisez-les côte à côte pour voir les causes et les effets autour d’une date.
:::

### Ce qui s'est passé dans [votre bac] {#tank-story}

Cette carte est en haut de la chronologie. Elle couvre les 32 derniers jours : la courbe d’une valeur de l’eau, comme l’alcalinité ou le calcium, et ce qui a été enregistré pendant ces jours, comme les entrées du journal, les commandes d’appareils, les animaux, le dosage et l’entretien. La proximité dans le temps ne prouve pas la cause.

Sur Cora Max, ouvrez le **Journal** et touchez **Ce qui s'est passé dans [votre bac]** en haut.

