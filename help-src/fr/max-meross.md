---
title: Multiprises Meross sur Cora Max
description: Ajoutez une multiprise Meross depuis Cora Max, commutez chaque prise depuis sa tuile, programmez avec des automatisations et dépannez une multiprise hors ligne.
section: Cora Max
reviewed: 2026-12-22
order: 8
group: Equipment
twin: mobile-meross
---

Votre Cora Max est le seul appareil qui parle à une multiprise Meross. Il garde le lien avec la multiprise, la trouve sur votre réseau domestique et commute chaque prise. Chaque prise de la multiprise est une prise à part entière dans Cora, les ports USB forment une seule prise. **Tout éteindre** et **Tout allumer** commutent chaque prise l’une après l’autre et demandent d’abord une confirmation. Tout ce qui est dans [Multiprises Meross](/help/mobile-meross) vaut aussi sur Cora Max. Cora n’est pas affiliée à Meross.

## Ajouter une multiprise {#adding}

1. Allez dans **Appareils → Ajouter un appareil → Autres marques → Meross**.
2. Connectez-vous avec votre compte Meross. Cora en a besoin une seule fois, pour obtenir la clé qui permet à Cora Max de parler à la multiprise. Votre mot de passe n’est pas enregistré. Si Meross demande un code, saisissez-le.
3. Choisissez la multiprise que Cora Max trouve sur votre réseau. Il n’y a aucune adresse à saisir. Si elle n’est pas dans la liste, touchez **Rechercher à nouveau**.
4. Indiquez ce qui est branché sur chaque prise (**Pompe de remontée**, **Chauffage**, **Éclairage**, **Écumeur** ou **Autre**) et donnez-lui un nom. Les prises sont **Switch 1** à **Switch 6**, plus **USB**. Choisissez l’aquarium une seule fois pour toute la multiprise.
5. Quand elle indique que la multiprise est prête, chaque prise figure dans la liste des prises de l’aquarium.

Si la multiprise n’est pas trouvée, configurez-la d’abord dans l’app Meross et vérifiez qu’elle est sur le même réseau 2.4 GHz que Cora Max.

## La commuter et la lire {#switching}

Chaque prise est une prise à part entière. Sa vignette sur le tableau de bord affiche **Allumée** ou **Éteinte**, pas des watts, avec son prochain horaire en dessous (ou le nom de la multiprise quand elle n’en a pas). Le bouton d’alimentation la commute, un appui sur la vignette ouvre la page de la prise, et le bouton de programme ouvre ses programmes. Sur une petite vignette, touchez plutôt la ligne sous **Allumée** ou **Éteinte**. Pour ajouter une vignette, voir [Modifier le tableau de bord Cora Max](/help/max-dashboard-editing#meross-tile).

Sur le Cora Max qui gère la multiprise, la commutation passe directement par votre réseau domestique : elle peut donc fonctionner même sans Internet. Votre téléphone, les autres écrans Cora Max, les programmes, les scènes et les automatisations ont besoin d’Internet. **Mettre en pause pour le nourrissage** (pompe de remontée ou écumeur uniquement) éteint la prise 10 minutes, et Cora la rallume. La page de la multiprise affiche **En ligne**, **Modèle**, **Firmware** et **Adresse IP**, avec la liste de ses prises. Dans **Appareils**, une multiprise est une ligne sous **Alimentation et prises**. Sous chaque prise, la page affiche son prochain horaire, par exemple *Allumée à 10:00*.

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
