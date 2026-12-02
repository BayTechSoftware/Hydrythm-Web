---
title: Activité sur Cora Max
description: Vérifiez sur Cora Max si une commande a vraiment atteint votre équipement, qui ou quoi l’a demandée, et pourquoi une commande a été refusée.
section: Cora Max
reviewed: 2026-12-02
order: 12
group: Records
twin: mobile-activity
---

L’activité est le journal de chaque tentative de changer quelque chose sur votre équipement, et de ce qu’elle est devenue. C’est le même journal que celui de votre téléphone. Regardez ici en premier quand quelque chose que vous avez demandé ne semble pas avoir eu lieu.

Ouvrez-la depuis le **menu de l’aquarium** (touchez le nom de l’aquarium dans la barre du haut), ou allez dans **Paramètres → [votre aquarium] → Activité**.

![Le journal d’activité sur Cora Max](img/max-activity.webp "La légende en haut explique chaque résultat.")

## Ce que dit chaque ligne {#what-each-entry-tells-you}

Chaque ligne indique l’équipement et ce qui a été demandé, par exemple *Retour : Éteint*, ainsi que l’heure. Elle vous dit aussi deux autres choses.


Pour voir ce qu’une scène ou une automatisation a fait, touchez **Maison** (ou **Tout**).

**Aquarium, Maison ou Tout.** Trois puces se trouvent en haut : le nom de votre aquarium, **Maison** et **Tout**. **Maison** liste les actions qui n’appartiennent à aucun aquarium . Une scène ou une automatisation qui ne touche aucun aquarium, ou plusieurs, y dépose sa ligne **Scène** (*Scène lancée*). **Tout** affiche l’aquarium et Maison ensemble, du plus récent au plus ancien.

**Qui l’a demandé.** Par exemple **Touché sur ce Cora**, **Voix sur ce Cora**, **Application Cora**, **Voix dans l’application Cora**, **Règle d’automatisation** ou **Envoyé depuis le cloud**.


**Le chemin suivi.** **LAN** veut dire que la commande est passée par votre propre réseau. **VIA LE CLOUD** veut dire qu’elle est passée par Cora Cloud. Si vous avez plus d’un Cora Max, la ligne indique aussi lequel l’a exécutée.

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

L’activité montre ce que le système a fait. Le [journal](/help/max-records#journal) montre ce que vous avez fait à la main. À eux deux, ils expliquent la plupart des surprises.
