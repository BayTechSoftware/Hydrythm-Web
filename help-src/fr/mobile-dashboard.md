---
title: Lire votre tableau de bord
description: Comment lire le tableau de bord de Cora, des actions rapides et cartes du jour à l’âge des mesures, aux couleurs et à tout le reste de l’aquarium.
section: Cora Mobile
reviewed: 2026-12-22
order: 6
group: Your dashboard
---

Le tableau de bord affiche un aquarium. En haut se trouvent le nom de l’aquarium et quatre boutons, puis vos sections : les cartes du jour, vos **widgets** et tout le reste de l’aquarium. Chaque widget est une tuile. C’est vous qui décidez de ce qu’il contient, comme décrit dans [Modifier votre tableau de bord](/help/mobile-dashboard-editing).

![Un tableau de bord Cora Mobile](img/mobile-dashboard.webp "L’en-tête de l’aquarium et la carte Reef Buddy, puis des jauges, des valeurs, des graphiques et des tuiles d’appareils.")

## L’en-tête de l’aquarium {#the-tank-header}

Le nom de l’aquarium est en haut. Touchez-le pour ouvrir le menu de l’aquarium :

- Vos aquariums, sous **Changer d’aquarium**.
- **Renommer**, pour changer le nom de l’aquarium.
- **Modifier l’aquarium**, qui ouvre [le profil de l’aquarium](/help/mobile-tank-profile).

Si vous avez plusieurs aquariums, vous pouvez aussi balayer sur le côté pour passer de l’un à l’autre. Voir [Gérer vos aquariums](/help/mobile-tanks).

Quatre boutons se trouvent sous le nom :

- **Noter un test**, pour saisir à la main les mesures de vos kits de test.
- **Nourrir** ouvre le menu Nourrir, sur tous les aquariums. Il affiche vos scènes liées comme **Début du repas** et **Fin du repas**, puis, sur un aquarium équipé d’un Neptune Apex, les cycles de nourrissage **A** à **D** de votre Apex, puis le **Journal de nourrissage**. Quand aucune scène n’est liée, **Créer une scène** en crée une. **Modifier** ouvre une scène liée, et une scène minutée en cours affiche son temps restant et **Arrêter**. Pour les cycles Apex, votre Apex décide de ce qui se met en pause et du moment où cela repart, selon votre configuration sur l’Apex. Pendant qu’un cycle tourne, le bouton indique lequel, par exemple **Nourrissage A**. Touchez-le et choisissez **Annuler le nourrissage** pour l’arrêter avant la fin. Loin de chez vous, un Cora Max de l’aquarium envoie la commande Apex pour vous. Le **Journal de nourrissage** note un repas qui sort de votre routine. Voir [Le journal](/help/mobile-journal) et [Tout mettre en pause pour nourrir](/help/mobile-automation#pause-for-feeding).
- **Entretien**, pour les tâches de l’aquarium.
- **Demander à Cora**, qui ouvre l’[Assistant](/help/mobile-assistant).

Pendant qu’un mode nourrissage, une scène ou un dosage tourne, un bandeau avec son nom et un bouton **Arrêter** s’affiche au-dessus des boutons. Touchez le bandeau pour voir **En cours**, avec une ligne par élément en cours et son chrono. **Arrêter** est là quand Cora peut arrêter ce type d’élément. Ensuite la ligne indique **Arrêté**, ou **Non confirmé** si l’appareil ne l’a pas confirmé. Un nourrissage lancé en dehors de Cora n’affiche pas de bandeau.

## Aujourd’hui {#today}

**Aujourd’hui** contient jusqu’à trois cartes. Le titre ne s’affiche que s’il y a une carte.

- **Alertes.** La carte indique combien d’alertes sont actives et les nomme. Touchez-la pour ouvrir **Seuils d’alerte**. Quand rien n’est actif, une ligne indique **Aucune alerte**.
- **À faire aujourd’hui.** La tâche d’entretien la plus ancienne, due ou en retard, avec le nombre des autres. Touchez **Terminé** pour la valider. Vous pouvez annuler juste après.
- **Reef Buddy.** Le briefing du jour, décrit ci-dessous.

Touchez **×** pour ranger une carte. Les cartes des alertes et **À faire aujourd’hui** reviennent après minuit, ou plus tôt si une nouvelle alerte ou tâche apparaît. Ranger une carte n’efface pas l’alerte et ne termine pas la tâche. Vous pouvez masquer toute la section **Aujourd’hui** dans **Modifier le tableau de bord**.

## La carte Reef Buddy {#the-reef-buddy-card}

Cette ligne dans **Aujourd’hui** affiche le titre du dernier briefing. Elle indique aussi s’il y a des mesures à revoir, et donne la date quand le briefing n’est pas d’aujourd’hui. Touchez-la pour ouvrir le briefing complet, ou fermez-la avec **×** pour ce jour. Vous pouvez toujours l’ouvrir depuis **Reef Buddy** sous **Plus pour cet aquarium**. Plus de détails dans [Reef Buddy](/help/mobile-reef-buddy).

## Comment lire un widget de paramètre {#how-to-read-a-parameter-widget}

Un widget de **paramètre mesuré** affiche la mesure sous le nom du paramètre. Les tuiles d’appareils et de commandes, comme une prise, un doseur ou une pompe, affichent plutôt leur propre état.

L’âge, comme `1 h` ou `2 j`, apparaît dès qu’une mesure a plus de 15 minutes. C’est le temps écoulé depuis que la source a confirmé cette valeur pour la dernière fois, et non depuis le dernier rafraîchissement de l’écran. Pour une sonde, c’est le dernier contact de son appareil : une mesure stable d’une sonde qui fonctionne reste donc fraîche même si le chiffre ne change pas. Pour un résultat de kit de test ou d’ICP, c’est le moment où vous avez fait le test. Un âge qui ne cesse d’augmenter sur une sonde veut dire que son appareil a cessé de transmettre.

Sur les tuiles **Jauge**, **Graphique** et **État**, une petite marque de source se trouve à côté de l’âge. Touchez n’importe quel widget de paramètre pour voir d’où vient le chiffre : une sonde, un contrôleur, un résultat de laboratoire, ou vous avec un kit de test.

Sous le titre **Paramètres**, une ligne indique quand les mesures ont été mises à jour pour la dernière fois. Si elle se termine par **via Cora + Cora Cloud**, touchez-la pour voir comment elles sont arrivées sur votre téléphone.

:::note Pourquoi l’âge compte
Une mesure d’alcalinité parfaite d’il y a quatre jours n’est pas votre alcalinité d’aujourd’hui. Vérifiez l’âge avant d’agir sur un chiffre.
:::

## Couleurs {#colours}

Une tuile dont la mesure est dans la plage ne porte aucun avertissement. Quand quelque chose demande un coup d’œil, toute la tuile change de couleur, affiche un petit signe d’avertissement et, s’il y a la place, dit pourquoi.

| Ce que vous voyez | Signification |
|---|---|
| Une tuile simple | Dans la plage de ce paramètre, ou pas de plage pour juger |
| Tuile orange : **Proche limite** | **Encore dans la plage**, dans son dernier dixième |
| Tuile orange : **Au-dessus de la cible** ou **Sous la cible** | Juste au-delà d’une plage **fournie par Cora** |
| Tuile rouge : **Au-dessus de la cible**, **Sous la cible** ou **Hors plage** | Au-delà de votre plage, ou bien au-delà de celle de Cora, et il faut agir |

Les mots exacts dépendent de la tuile. Le repère d’une jauge est aussi vert tant que la mesure est dans la plage.

:::note Orange veut en général dire "ça va pour l’instant, mais ça dérive"
Il y a deux nuances.

**Une plage que vous avez réglée vous-même est une limite stricte.** Franchissez-la et la tuile passe directement au rouge. Une plage **fournie par Cora** est plus souple. La franchir affiche de l’orange pour les premiers 10 % au-delà de la limite, puis du rouge au-delà.

**Une limite d’un seul côté**, comme un plafond pour un contaminant ou un plancher pour un nutriment, n’est évaluée que de ce côté.
:::

Pour changer une plage, faites un appui long sur le widget. Plus de détails dans [Alertes et seuils](/help/mobile-alerts).

## Les cartes qui vont et viennent {#cards-that-come-and-go}

Certaines cartes n’apparaissent que quand il y a quelque chose à dire. La plupart se trouvent sous les quatre boutons, au-dessus de vos sections.

| Carte | Quand elle apparaît | Que toucher |
|---|---|---|
| **Nouvelle version** | Une version plus récente de Cora est disponible dans l’App Store ou sur Google Play. La ligne se trouve sous le logo, pour chaque aquarium | **Mettre à jour**. Sur iPhone, l’App Store s’ouvre. Sur Android, la mise à jour se télécharge en arrière-plan, puis touchez **Redémarrer**. Le **X** masque la ligne pendant une semaine |
| **Enregistrez votre premier test d’eau** | Aucune mesure et aucun équipement associé | La carte. Voir [Configurer Cora Mobile](/help/mobile-setup#the-first-test-card) |
| **Vous démarrez un nouvel aquarium ?** | Sur un aquarium sans aucune mesure. Une fois lancé, elle devient **Continuer le cyclage** | La carte, pour lancer le cyclage guidé. Voir [Parcours guidés](/help/mobile-journeys) |
| **Un résultat de laboratoire de {lab} vous attend.** | Un laboratoire a envoyé un résultat et Cora doit savoir à quel aquarium il correspond | **Choisir l'aquarium**. Voir [Rapports ICP et de santé](/help/mobile-icp-health) |
| Invitation du profil (**Débloquez des analyses plus fines**) | Le profil de l’aquarium est complet à moins de 80 % | La carte, pour continuer le profil |
| **Essai Cora Advanced : 9 jours restants** | Les derniers jours de votre essai | La carte, ou **Garder Advanced**. Voir [Forfaits et abonnements](/help/mobile-plans) |
| **Comment nourrissez-vous d’habitude ?** | Vous n’avez pas réglé de routine de nourrissage | **Configurer la routine** |
| *Les relevés Red Sea ne se mettent plus à jour.* | Rien ne lit les appareils Red Sea de cet aquarium | Voir [Alertes et seuils](/help/mobile-alerts) |
| *Pas encore de mesures* (sous **Paramètres**) | L’aquarium n’a encore aucune mesure | **Configurer l’aquarium** |
| *Impossible de joindre vos mesures : affichage des données en cache.* (sous **Paramètres**) | Cora ne peut pas charger les dernières mesures, souvent faute de connexion | **Réessayer** |

Un aquarium avec une caméra a aussi une section **Caméras**. Touchez **Voir en direct** pour voir l’image.

## Plus pour cet aquarium {#below-the-widgets}

![Le bas du tableau de bord dans Cora Mobile](img/mobile-dashboard-foot.webp)

Cette section mène aux autres écrans de l’aquarium, en quatre groupes :

- **Contrôle** : **Scènes**, **Automatisations** et **Journal d’activité**.
- **Soins** : **Entretien**, **Journal de nourrissage** et **Population**.
- **Historique** : **Journal**, **Historique**, **Seuils d’alerte** et **Reef Buddy**. **Historique** ouvre l’historique de n’importe quel paramètre qui a des données, même sans widget. Voir [Examiner un paramètre](/help/mobile-metric-detail).
- **Aquarium** : **Appareils** (les appareils de cet aquarium), **Modifier l’aquarium**, **Unités** et **Partager un aperçu**. Voir [Partager votre aquarium](/help/mobile-sharing).

Vous pouvez déplacer **Plus pour cet aquarium** dans **Modifier le tableau de bord**, mais pas le désactiver.

## Toucher et appui long {#tapping-through}

Touchez n’importe quel widget de paramètre pour ouvrir son détail. Vous voyez tout l’historique sous forme de graphique, chaque source qui l’a signalé et votre plage d’alerte. De là, vous pouvez comparer les sources, exclure une mesure erronée ou noter l’entretien d’une sonde. Voir [Examiner un paramètre](/help/mobile-metric-detail).

Faites un **appui long** sur un widget d’un seul paramètre pour régler sa plage d’alerte directement depuis le tableau de bord.

## Si un widget n’a pas de valeur {#if-a-widget-has-no-value}

Un widget affiche une valeur dès qu’il en reçoit une. S’il est vide, c’est en général pour l’une de ces raisons :

- L’appareil est hors ligne. Vérifiez l’onglet **Appareils**.
- Le paramètre n’a pas encore de source. Notez-le à la main, ou connectez un équipement qui le mesure.
- Rien n’a jamais été signalé ni noté pour ce paramètre.

Une ancienne mesure ne disparaît pas simplement parce qu’elle est plus ancienne que la période du graphique. Elle reste sur le widget avec son âge : une valeur périmée a donc l’air périmée, pas manquante.

Pour tout le reste, voir [Résolution de problèmes](/help/troubleshooting#a-widget-shows-no-value).
