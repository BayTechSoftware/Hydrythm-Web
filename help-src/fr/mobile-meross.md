---
title: Multiprises Meross
description: Ajoutez une multiprise Meross, nommez chaque prise, commutez-la depuis Cora, programmez avec des automatisations et voyez ce qu’une multiprise Meross n’offre pas.
section: Cora Mobile
reviewed: 2026-12-22
order: 22
group: Equipment
twin: max-meross
---

Une multiprise Meross est une multiprise Wi-Fi qui fonctionne avec votre Cora Max sur votre réseau domestique. Chaque prise devient une prise à part entière dans Cora. Les ports USB comptent comme une seule prise, car la multiprise les commute ensemble. **Tout éteindre** et **Tout allumer** commutent chaque prise l’une après l’autre et demandent d’abord une confirmation, pour qu’un seul appui n’éteigne pas tout par erreur. Votre téléphone ne parle jamais à la multiprise : chaque commande de votre téléphone passe par Cora Cloud jusqu’au Cora Max qui la gère et la commute sur votre réseau. Cora n’est pas affiliée à Meross.

## Ce qu’il vous faut {#what-you-need}

- Un Cora Max à l’aquarium, allumé et en ligne.
- La multiprise d’abord configurée dans l’app Meross, en Wi-Fi 2.4 GHz, le même réseau que celui de votre Cora Max. Un modèle compatible Apple Home peut aussi être dans Apple Home. Ce n’est pas un problème.
- L’e-mail et le mot de passe de votre compte Meross.

## Ajouter une multiprise {#adding}

1. Allez dans **Appareils → Ajouter un appareil → Autres marques → Meross**.
2. Connectez-vous avec votre compte Meross. Cora en a besoin une seule fois, pour obtenir la clé qui permet à votre Cora Max de parler à la multiprise. Votre mot de passe n’est pas enregistré. Si Meross demande un code, saisissez-le.
3. Choisissez la multiprise que Cora trouve. Votre Cora Max la cherche tout seul sur votre réseau, il n’y a aucune adresse à saisir. Si elle n’est pas dans la liste, touchez **Rechercher à nouveau**.
4. Indiquez ce qui est branché sur chaque prise (**Pompe de remontée**, **Chauffage**, **Éclairage**, **Écumeur** ou **Autre**) et donnez-lui un nom. Les prises sont **Switch 1** à **Switch 6**, plus **USB**. Choisissez l’aquarium une seule fois pour toute la multiprise.
5. Quand elle indique que la multiprise est prête, chaque prise figure dans la liste des prises de l’aquarium.

## La commuter et la lire {#switching}

La page de la multiprise affiche son **Statut** : **En ligne**, **Modèle**, **Firmware** et **Adresse IP**, avec la liste de ses prises et un interrupteur marche et arrêt pour chacune. Touchez une prise pour ouvrir sa page : **Allumer** ou **Éteindre**, **Pause pour le nourrissage** (pompe de remontée ou écumeur uniquement, la prise s’éteint 10 minutes et Cora la rallume) et **Qu’est-ce qui est branché ?**. Le menu à trois points propose **Renommer**, **Paramètres** (où vous la déplacez vers un autre aquarium) et **Retirer l’appareil** (toute la multiprise). Sur le tableau de bord, chaque prise a sa propre vignette **Prise** qui affiche **Allumée** ou **Éteinte**, pas des watts. Dans **Appareils**, une multiprise est une ligne sous **Alimentation et prises**. Sous chaque prise, la page affiche son prochain horaire, par exemple *Allumée à 10:00*.

## Programmations {#schedules}

La page d’une prise a une carte **Programmations**. Une programmation y est une automatisation Cora avec un déclencheur horaire qui **allume** ou **éteint** cette prise à l’heure et aux jours choisis. Elle apparaît aussi dans **Automatisations**, et vous pouvez la modifier aux deux endroits. Elle s’exécute depuis Cora Cloud, donc Internet doit fonctionner à l’heure prévue. La multiprise ne garde aucune programmation propre que Cora utilise.

## Ce que cette multiprise n’offre pas {#not-available}

- Aucune mesure de puissance : ni watts, ni tension, ni courant, ni énergie.
- Aucune protection contre la surintensité, ni de la multiprise ni de Cora. Si un chauffage est branché sur une prise, donnez-lui son propre thermostat.
- Aucun réglage **Après une coupure de courant**. Ce que fait une prise au retour du courant dépend de la multiprise.
- Aucun réglage pour le bouton ou le voyant de la multiprise, et aucune programmation enregistrée sur la multiprise.

## Quand la multiprise est hors ligne {#offline}

Votre Cora Max demande régulièrement son état à la multiprise. Si elle ne transmet plus rien pendant 15 minutes, Cora l’affiche hors ligne et déclenche *ne transmet plus*. Tant qu’elle est hors ligne, ses commandes sont grisées et une commande est refusée sans rien envoyer. Si votre routeur donne une nouvelle adresse à la multiprise, Cora Max la retrouve tout seul et garde la nouvelle adresse. Vous n’avez rien à faire.

## Automatisations et scènes {#automations}

Chaque prise est une prise à part entière, vous pouvez donc l’utiliser dans les règles, les scènes et Cora Assistant, sur **Allumée** ou **Éteinte**. Il n’y a pas de mode automatique. Vous pouvez utiliser [l’allumage ou l’extinction d’une prise](/help/mobile-automation#triggers) comme déclencheur, et une multiprise qui ne transmet plus déclenche une alerte. Voir [Automatisations et scènes](/help/mobile-automation). Chaque commande apparaît dans le Journal d’activité.

## Dépannage {#troubleshooting}

- *La multiprise n’est pas trouvée.* Vérifiez qu’elle est allumée, qu’elle a d’abord été configurée dans l’app Meross et qu’elle est sur le même réseau 2.4 GHz que votre Cora Max. Touchez ensuite **Rechercher à nouveau**.
- *La connexion échoue.* Vérifiez l’e-mail et le mot de passe en vous connectant à l’app Meross. Si Meross demande un code, saisissez-le. Cora ne garde pas votre mot de passe, vous pouvez donc vous reconnecter à tout moment.
- *Une commande est refusée alors que la multiprise est hors ligne.* Rien n’a été envoyé. Vérifiez que la multiprise a du courant et du Wi-Fi, et que votre Cora Max est allumé et en ligne. La multiprise revient toute seule quand elle transmet de nouveau.
- *La multiprise a changé d’adresse.* Vous n’avez rien à faire. Cora Max la retrouve.
