---
title: Journal d’activité sur Cora Max
description: Vérifiez sur Cora Max si une commande a vraiment atteint votre équipement, qui ou quoi l’a demandée, et pourquoi une commande a été refusée.
section: Cora Max
reviewed: 2026-12-22
order: 14
group: Records
twin: mobile-activity
---

Le Journal d’activité est le journal des tentatives de changer quelque chose sur votre équipement, comme les prises, les dosages, les réglages des pompes et des éclairages, les programmes, et de ce que chacune est devenue. C’est le même journal que celui de votre téléphone. Regardez ici en premier quand quelque chose que vous avez demandé ne semble pas avoir eu lieu.

Ouvrez-la depuis le **menu de l’aquarium** (touchez le nom de l’aquarium dans la barre du haut), ou allez dans **Paramètres → [votre aquarium] → Journal d’activité**. La tuile **Journal d’activité** de l’écran des réglages affiche le même journal pour tous les aquariums, avec un filtre **Tout**, **Maison** et chaque aquarium.

![Le journal d’activité sur Cora Max](img/max-activity.webp "La légende en haut explique chaque résultat.")

## Ce que dit chaque ligne {#what-each-entry-tells-you}

Chaque ligne indique l’équipement et ce qui a été demandé, par exemple *Retour : Éteint*, ainsi que l’heure. Quand il y a une valeur, une tête ou un port, la ligne l’affiche. Elle vous dit aussi deux autres choses.

Les commandes Hydor apparaissent dans le Journal d’activité, sur le téléphone et sur Cora Max, sous forme de lignes **Pompe de brassage** : par exemple *Éteint*, *Réglé sur Doux 35-45%*, *Programme lancé*, *Programme modifié*, *Mis en pause pour le nourrissage (10 min)*, *Nourrissage terminé*. Chaque ligne indique aussi ce qui l’a demandée.

Les actions sur une lampe GNC apparaissent aussi dans le Journal d’activité, sur le téléphone et sur Cora Max : lancement ou arrêt d’un orage (avec sa durée), début et fin des couleurs manuelles. Chaque ligne indique aussi ce qui l’a demandée, par exemple vous, une automatisation ou Cora à la voix.
Les actions de la lampe ATI Straton X apparaissent aussi dans le Journal d’activité, sous **ATI**, sur votre téléphone et sur le Cora Max. Chaque ligne indique aussi ce qui les a demandées.


Pour voir ce qu’une scène ou une automatisation a fait, touchez **Maison** (ou **Tout**).

**Aquarium, Maison ou Tout.** Trois puces se trouvent en haut : le nom de votre aquarium, **Maison** et **Tout**. **Maison** liste les actions qui n’appartiennent à aucun aquarium . Une scène ou une automatisation qui ne touche aucun aquarium, ou plusieurs, y dépose sa ligne **Scène** (*Scène lancée*). **Tout** affiche l’aquarium et Maison ensemble, du plus récent au plus ancien.

**Qui l’a demandé.** Par exemple **Appui sur ce Cora**, **Voix sur ce Cora**, **Application Cora**, **Voix dans l’application Cora**, **Règle d’automatisation**, **Envoyé depuis Cora Cloud** ou **Modifié sur l’appareil**.


**Le chemin suivi.** **LAN** veut dire que la commande est passée par votre propre réseau. **VIA LE CLOUD** veut dire qu’elle est passée par Cora Cloud. Si vous avez plus d’un Cora Max, la ligne indique aussi lequel l’a exécutée.

## Changements faits en dehors de Cora {#outside-changes}

Une prise Neptune Apex ou une pompe Red Sea ReefRun commutée sur l’appareil ou dans l’application de son fabricant apparaît comme **Modifié sur l’appareil**. Une prise Apex compte quand elle est mise à la main sur On ou Off. Ce que fait le programme Apex en Auto n’est pas noté.
C’est pareil pour les prises Meross.

Seuls les allumages et les extinctions sont notés, pas les vitesses ni les modes. Cora remarque le changement à sa lecture suivante : l’heure de la ligne peut donc avoir quelques minutes de retard. Les pompes Jecod sont notées aussi. Elles sont lues moins souvent, toutes les 30 minutes sauf réglage différent : leur ligne peut donc avoir ce retard. Rien n’est noté pour une commutation faite pendant que Cora ne lisait pas l’appareil, par exemple pendant que ce Cora Max était éteint. Quand Cora ne peut pas dire qui l’a commuté, la ligne n’est pas ajoutée.

## Les quatre résultats

La légende en haut de l’écran les rappelle.

| Résultat | Signification |
|---|---|
| **Confirmé** | L’équipement a répondu qu’il l’avait fait |
| **Non confirmé** | Envoyé, mais rien n’est revenu. On ne sait pas si cela a marché |
| **Refusé** | Non exécuté. Une règle de sécurité, un verrou ou l’équipement lui-même l’a refusé |
| **Aucun changement** | L’équipement était déjà dans l’état demandé |

Sous une ligne **Refusé** ou **Non confirmé**, une phrase explique pourquoi et ce qu’il faut vérifier avant de réessayer. Par exemple : *Aucun appareil n’a répondu à temps, il se peut donc qu’il se soit quand même exécuté. Vérifiez l’équipement avant de répéter ceci.*

Un remplissage minuté d’un ReefATO+ apparaît comme **Remplissage minuté**. Si Cora Max n’a pas pu confirmer qu’une tête DŌS s’est arrêtée après un dosage manuel, l’entrée le dit et vous demande d’ouvrir Apex Fusion et de remettre la tête sur Auto.

## Quand quelque chose n’a pas eu lieu

Sur un écran tactile, une commande envoyée mais jamais confirmée ressemble à une commande qui a marché. Cet écran vous montre la différence.

1. Trouvez la ligne de ce que vous avez demandé.
2. Si elle indique **Refusé**, lisez la raison en dessous. Rien n’a été exécuté.
3. Si elle indique **Non confirmé**, vérifiez l’équipement lui-même avant de réessayer, pour ne pas le faire deux fois.

Si cela ne s’explique toujours pas, voir [Établir pourquoi quelque chose a changé](/help/troubleshooting#establishing-why-something-changed).

## À lire avec le journal

Le Journal d’activité montre ce que le système a fait. Le [journal](/help/max-records#journal) montre ce que vous avez fait à la main. À eux deux, ils expliquent la plupart des surprises.
