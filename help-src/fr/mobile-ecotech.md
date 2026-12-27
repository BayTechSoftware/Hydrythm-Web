---
title: Lampes et doseurs EcoTech
description: Associez des lampes EcoTech Radion et des doseurs Versa à Cora en Bluetooth, et découvrez ce que vous pouvez en faire.
section: Cora Mobile
reviewed: 2026-12-23
order: 18
group: Equipment
---

Cette page explique comment associer des lampes EcoTech Radion et des doseurs Versa à Cora et les commander. Commencez par **Appareils → Ajouter un appareil → Mobius (EcoTech)**. 

## Ce qu’il vous faut {#what-you-need}

- Un Cora Max à l’aquarium. Il fait la lecture et envoie vos commandes à l’équipement en Bluetooth. Sans lui, la ligne **Mobius (EcoTech)** affiche **Nécessite Cora Max** et reste grisée.
- Le Bluetooth de votre téléphone activé, avec l’autorisation Bluetooth pour Cora. Cora la demande quand vous lancez la recherche.
- Un équipement allumé et à portée du Cora Max.

## L’associer {#linking-it}

1. Allez dans **Appareils → Ajouter un appareil → Mobius (EcoTech)**.
2. Cora recherche les lampes, pompes et doseurs à proximité. Les lampes déjà connectées à l’application Mobius d’EcoTech peuvent ne pas apparaître.
3. Les équipements du même réseau Bluetooth sont regroupés en un seul **Aquarium Mobius**. Touchez **Lier à…** et choisissez l’aquarium Cora auquel il appartient.
4. Donnez un nom au groupe quand Cora le demande, et c’est associé.

Un appareil marqué **Lecture seule** affiche ses mesures, mais Cora ne peut pas encore le commander. La commande de ce modèle viendra une fois qu’il aura été testé.

Si le même réseau Bluetooth contient aussi des lampes d’un autre aquarium, et que les deux aquariums sont lus par des Cora Max différents, Cora indique **Lu par un seul Cora Max**. Un seul Cora Max lit alors tout le réseau pour les deux aquariums.


Si rien n’est trouvé, vérifiez que le Bluetooth est activé et que l’équipement est alimenté, puis touchez **Nouvelle recherche**.

### Rechercher maintenant {#look-for-it-now}

Sur la page d’une Radion ou d’une Versa, et sur la carte EcoTech du téléphone, **Rechercher maintenant** demande au Cora Max de chercher l’appareil tout de suite. Cora dit *Cora Max recherche Pompe récif. Cela prend en général environ 30 secondes.* Vous obtenez ensuite l’une de ces trois réponses :

- *Cora Max a trouvé Pompe récif et l’a lu.*
- *Cora Max capte Pompe récif mais n’a pas pu le lire. Elle réessaie dans 5 minutes.*
- *Cora Max ne capte pas Pompe récif pour le moment. L’appareil est peut-être hors de portée, débranché ou connecté à l’app Mobius.* Touchez **Redémarrer le Bluetooth de Cora Max et rechercher à nouveau** pour redémarrer le Bluetooth de ce Cora Max et chercher de nouveau. Cela coupe un instant chaque liaison Bluetooth de ce Cora Max.

La page d’un appareil garde sa liaison Bluetooth tant que l’écran est allumé, la lâche quand il s’assombrit et se reconnecte au toucher. Une automatisation peut aussi faire une étape de recherche immédiate, et Cora Assistant peut redémarrer le Bluetooth d’un Cora Max si vous dites oui. Un simple « cherche-le » ne fait que lire.

## Lampes Radion {#radion}

![Une page Radion dans Cora Mobile](img/mobile-radion.webp "L’état, les lampes de ce réseau (toutes ou une seule), puis l’intensité et chaque canal de couleur.")

La page de la lampe a un éditeur de programme et des scènes rapides (**Programme**, **Orage**, **Nuages**, **Couleurs**, **Nourrissage**, **Éteint**). Vous pouvez aussi régler l’acclimatation, le ventilateur, le cycle lunaire et l’horloge.

Là où Cora écrit le programme, la page affiche **Programme géré par Cora**. Voir [Programmes gérés par Cora](/help/mobile-ecotech#managed-by-cora).

Dans l’éditeur de programme, **Aperçu de la journée** déroule la journée en accéléré pour que vous la voyiez sans attendre. **Arrêter l'aperçu** remet les lampes comme avant. **Annuler** et **Rétablir** parcourent vos modifications. L’anneau **Luminosité** monte ou baisse ensemble toutes les couleurs allumées de tout le programme et laisse la lumière lunaire telle quelle. **100 %** est le programme tel qu’il était quand vous avez fait glisser l’anneau pour la première fois, et après toute autre modification, le programme tel qu’il est alors devient le nouveau 100 %. Rien n’arrive à la lampe tant que vous n’enregistrez pas, et un glissement de l’anneau compte pour une étape d’**Annuler**.

Cora lit les lampes de temps en temps. Dans **Paramètres Radion** (**Paramètres** dans le menu à trois points de la page de la lampe), sous **Lecture**, **Lire les lampes toutes les** règle la fréquence. Moins souvent est plus doux pour les lampes. L’ouverture de la page et chaque commande déclenchent quand même une lecture immédiate.

**Paramètres Radion** propose aussi :

- **Régler l'horloge**, pour régler l’horloge de la lampe.
- **Acclimatation**, pour les nouveaux coraux : tout le programme monte progressivement sur le nombre de jours que vous choisissez. L’activer le relance depuis le niveau le plus bas.
- **Alertes** : **La lampe ne répond plus**, **Défaut : chaleur, ventilateur ou LED**, **Horloge décalée de 5 min** et **Température des LED**. Activez celles que vous voulez.

**Tamisé** règle depuis votre téléphone un tamisage minuté de tout le réseau. Choisissez 1, 5, 15, 30 ou 60 minutes. Le Cora Max à côté des lampes les tamise et rétablit la luminosité quand le temps est écoulé. **Arrêter Tamisé** y met fin plus tôt.

Une règle ou une scène peut allumer ou éteindre le clair de lune d’une Radion avec l’étape **Radion : clair de lune activé ou désactivé**, et Cora Assistant peut le faire après votre oui.

Sur Cora Max, l’éditeur de programme Radion a **Rétablir** à côté d’**Annuler**, et le même anneau **Luminosité**.

**Carte de lumière** (un cube) sur une page Radion ouvre la carte de tout l’aquarium. Un réseau Radion peut aussi être une entrée d’un groupe de lampes. Voir [Groupes de lampes, carte de lumière et disposition](/help/mobile-lights).


## Doseurs Versa {#versa}

La page d’un Versa affiche son réservoir, ses doses et ses limites. Vous pouvez régler la taille du réservoir, toucher **Marquer comme rempli**, lancer **Doser maintenant**, mettre le dosage en **Pause** jusqu’à minuit et modifier le programme. Cora garde un historique des doses pour chaque tête. **Alertes** dans le menu à trois points de la page règle des alertes de réapprovisionnement en jours restants ou en niveau de remplissage du réservoir, comme décrit dans [Consommables](/help/mobile-consumables).

La carte **Consommation** de l'onglet **Appareil** d'un Versa fonctionne comme celle d'un ReefDose : **Utiliser ce doseur pour le suivi de consommation** est un seul interrupteur pour toute l'unité, un VX-4 compris, et chaque tête a son propre produit **Compte comme**. Reef Buddy compte le volume quotidien du programme que la tête exécute, et non ce qu'elle a déjà dosé aujourd'hui. Voir [Consommation](/help/mobile-dosing#consumption).

Sur le tableau de bord, une base Versa avec plus d'une tête, comme une VX-4, peut être une seule tuile qui affiche chaque tête, comme une tuile ReefDose. Voir [Tuiles de doseur](/help/mobile-widgets#doser-tiles).

Deux étapes dans les règles, les scènes et l’assistant s’occupent du réservoir. **Versa : réservoir rempli** met la quantité restante au réservoir plein et ne dose rien, utilisez-la donc le jour où vous remplissez. **Versa : régler la taille du réservoir** (**Taille du réservoir (mL)**) met la taille et la quantité restante au même nombre. Une Versa a aussi une **Dose quotidienne maximale**, de 500 mL par jour au départ, comme décrit dans [Commander votre équipement](/help/mobile-device-control#reefdose).

Dans l'éditeur de programme Versa, chaque bloc a **Rattrapage**. Il termine la dose du bloc si elle est interrompue. Un bloc où il est activé affiche une étiquette **Rattrapage** dans la liste, et **Rattrapage sur chaque bloc**, au-dessus de la liste, l'active ou le désactive pour tous les blocs à la fois.

**Copier le programme vers…**, dans le menu de la barre du haut de l'éditeur de programme : choisissez une ou plusieurs autres têtes de la même base, confirmez, et Cora écrit ce programme sur elles. Chaque tête garde son propre additif. Rien n'est envoyé avant votre confirmation.

Une tête Versa a aussi :

- **Couleur** : dans l'onglet **Appareil** de la tête, **Modifier** ouvre une liste de couleurs ; **Couleur de l'additif** revient à la couleur propre de l'additif. Cette couleur est celle de la tête dans Cora et dans l'app EcoTech.
- **Pause pendant le nourrissage** : quand un nourrissage tourne sur le bac, la Cora Max du bac met cette tête en pause et la relance à la fin du nourrissage.
- **Rappel du tuyau** : **Me rappeler tous les** 30, 60, 90 (par défaut), 120 ou 180 jours ; **Tuyau changé aujourd'hui** enregistre le changement. La page indique quand le tuyau a été changé pour la dernière fois et quand le prochain changement est dû. Le rappel est aussi une tâche dans **Entretien**, vous recevez donc sa notification comme tout rappel d'entretien.

:::warning Pas encore prouvé sur du matériel
Les commandes vers les doseurs Versa n’ont pas encore été prouvées sur du vrai matériel. La lecture fonctionne. Vérifiez l’équipement lui-même les premières fois que vous changez quelque chose, et dites-nous ce que vous voyez depuis [Signaler un problème](/help/mobile-support).
:::

### Programmes gérés par Cora {#managed-by-cora}

Les pages Radion et Versa affichent **Programme géré par Cora** là où Cora écrit le programme ; touchez-le pour ouvrir les détails. L'app EcoTech garde sa propre copie plus ancienne du programme et affiche celle-ci, pas ce que l'appareil exécute. Dans l'app EcoTech :

- N'appuyez pas sur **Save** sur l'écran du programme.
- N'utilisez pas **Settings → Troubleshoot → Verify Settings → Resolve**. Les deux réécrivent l'ancienne copie par-dessus le programme de Cora.
- **Verify Settings** suivi de **Cancel** est sans risque.
- N'utilisez jamais **Remove from tank** : il remet l'appareil aux réglages d'usine.

## Alertes {#alerts}

Cora considère un appareil EcoTech comme silencieux après trois lectures manquées à son propre intervalle de lecture. Un réseau composé uniquement de lampes est lu toutes les 30 minutes par défaut, cela prend donc au moins 90 minutes. Voir [Alertes et seuils](/help/mobile-alerts). Les lampes Radion ont aussi leurs propres alertes dans **Paramètres Radion**, décrites plus haut.

La façon dont l’onglet Appareils juge un appareil Bluetooth devenu silencieux est décrite dans [Appareils Bluetooth](/help/mobile-devices#devices-bluetooth).

## Sur Cora Max {#on-cora-max}

Le même équipement a ses propres pages sur l’écran mural. Plus de détails dans [Contrôler l’équipement depuis Cora Max](/help/max-device-control).
