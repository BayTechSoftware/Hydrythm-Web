---
title: Automatisations et scènes
description: Faites agir Cora tout seul selon une mesure, une alerte, un nourrissage, une heure ou un appareil qui se déconnecte, et regroupez des actions en scènes lancées d’un appui.
section: Cora Mobile
reviewed: 2026-12-23
order: 26
group: Alerts and automation
twin: max-automation
---

Une automatisation est une règle que Cora exécute pour vous : *quand ceci arrive, vérifier cela, puis faire ceci.* Une scène regroupe plusieurs actions en une seule chose que vous lancez quand vous le voulez.

Allez dans **Paramètres** et touchez la tuile **Automatisations**. Les scènes ont leur propre page : touchez la tuile **Scènes**. Les deux sont aussi sur le tableau de bord, sous **Plus pour cet aquarium → Contrôle**.

![L’écran Automatisation dans Cora Mobile](img/mobile-automation.webp "Chaque règle a son propre interrupteur.")

**Automatisations** et **Scènes** sont deux pages distinctes, avec un bouton **Nouvelle automatisation** ou **Nouvelle scène**. Chaque règle affiche un résumé d’une ligne, un interrupteur d’activation et un menu pour la **Modifier** ou la **Supprimer**. Une règle qui ne s’est pas encore exécutée l’indique.

:::warning Les règles agissent sur de vrais équipements
Si une règle commande une pompe, la pompe change d’état même quand vous ne regardez pas. Créez une règle à la fois et vérifiez qu’elle fait ce que vous attendez avant d’ajouter la suivante.
:::

## La structure d’une règle {#shape}

Chaque automatisation a trois parties.

- Le déclencheur la réveille.
- Les conditions doivent aussi être vraies.
- Les actions sont ce qu’elle fait ensuite, dans l’ordre.

![Un formulaire Nouvelle automatisation vide dans Cora Mobile](img/mobile-rule-builder.webp "Une nouvelle automatisation : déclencheurs, conditions Si, actions Alors, Sinon-si et Sinon, puis le délai et la plage horaire.")

## Ce qui peut réveiller une règle {#triggers}

Ajoutez un ou plusieurs déclencheurs sous **Quand : n’importe quel déclencheur**. N’importe lequel d’entre eux lance la règle.

| Déclencheur | Se déclenche quand |
|---|---|
| **Quand une valeur change** | Un paramètre franchit une valeur que vous avez réglée. Choisissez la **Direction** : **En hausse**, **En baisse** ou **Tout changement** |
| **Quand une alerte se déclenche** | Une alerte est **Déclenchée**, **Effacée**, ou l’un ou l’autre. Choisissez laquelle dans **Type d’alerte**, comme le montre la liste suivante |
| **À une heure de la journée** | Une heure de la journée, dans votre propre fuseau horaire |
| **Quand un appareil passe hors ligne** | Un appareil Cora (votre Cora Max, par exemple) passe **Hors ligne**, revient **En ligne**, ou l’un ou l’autre |
| **Quand une prise s’allume ou s’éteint** | Une prise est commutée, quelle que soit la cause. Choisissez la **Prise** (les prises de tous vos aquariums sont listées) et **Quand elle** : **s’allume**, **s’éteint** ou **s’allume ou s’éteint** |
| **Quand un nourrissage commence** | Un nourrissage démarre sur l’aquarium. Choisissez **Nourrissage de** : **N'importe quel nourrissage**, **Cycle de nourrissage Neptune Apex**, **Nourrissage pompe Jecod** ou **Un nourrissage lancé par Cora** (depuis Cora Mobile, une automatisation ou Cora Assistant). Utilisez-le pour couper une pompe ou un écumeur à chaque nourrissage |

**Quand une prise s’allume ou s’éteint** se déclenche quand Cora voit la prise changer : il peut donc suivre la commutation avec un peu de retard. Une prise qui passe entre auto et manuel sans être commutée ne compte pas. Une règle qui commute la prise même qu’elle surveille attend au moins 2 minutes avant de pouvoir s’exécuter à nouveau. Quand il n’y a rien à choisir, il est indiqué *Aucune prise trouvée sur tes bacs.*
Cela marche aussi pour les prises Meross. Les prises Apex sont ouvertes à tous.

Avec **Quand une alerte se déclenche**, **Type d’alerte** propose :

- **Toute alerte**, **Fuite**, **Seuil** et **Taux de variation**
- **Un appareil ne répond plus** : un appareil est devenu muet. Choisissez le type d’appareil, par exemple Neptune Apex, Red Sea ou AquaWiz. Cela utilise la même alerte *appareil muet* que dans [Alertes](/help/mobile-alerts#stopped-reporting), donc le délai avant son déclenchement est votre propre réglage d’alerte
- **N'importe quel problème d'appareil**, ou **Un problème d'appareil précis** puis celui que vous voulez, dans la liste ci-dessous
- **Une alerte sur une mesure**, pour une seule mesure que vous choisissez
- **Godet d’écumeur plein** et **Production de l’écumeur modifiée** (surveillance de l’écumeur). Pour **Un appareil ne répond plus**, vous voyez aussi EcoTech (réseau, éclairage, doseur), Caméra, Inkbird, Hydor, GNC et ATI.

Les problèmes d’appareil que vous pouvez choisir :

- **Panne du Trident** et **Panne du Trident NP**
- **Tête DŌS en attente**, **Dose DŌS manquée**, **Panne de dosage DŌS** et **Changement d’eau DŌS : entrée et sortie écartées**
- Une panne de pompe de brassage Jecod
- **Panne de pompe AquaWiz**, **Niveau d'eau AquaWiz**, **Sonde pH AquaWiz en panne** et **Sonde pH AquaWiz en fin de vie**
- **Défaut ReefATO+**, **Défaut ReefMat**, **Défaut ReefDose** et **Défaut ReefRun**
- **Panne d'un appareil EcoTech**, **Éclairage EcoTech trop chaud** et **L'horloge EcoTech est décalée**
- **Éclairage GNC trop chaud**
- **ATI Straton trop chaud** et **Horloge de l'ATI Straton décalée**
- **Versa toujours en pause après un nourrissage**

:::tip Soyez prévenu quand votre Cora Max décroche
Une règle avec **Quand un appareil passe hors ligne** et **M’envoyer une notification** vous prévient quand le Cora Max qui lit votre équipement perd l’alimentation ou le Wi-Fi. Pour l’équipement d’une autre marque, utilisez **Quand une alerte se déclenche** puis **Un appareil ne répond plus**.
:::

## Conditions {#conditions}

Les conditions décident si les actions s’exécutent. Touchez **Ajouter une condition** et choisissez un type. Pour un appareil ou une prise, vous choisissez l’appareil lui-même, parmi tous vos aquariums, regroupés sous le nom de chacun. Vous ne choisissez pas d’aquarium d’abord. Les mesures, les alertes et l’heure de la journée demandent toujours l’**Aquarium** quand cela compte.

Si Cora ne peut pas lire les appareils d’un aquarium, il est indiqué *Impossible de vérifier <aquarium>.* avec **Réessayer**. Les appareils des autres aquariums restent listés.

Les types sont :

- **Comparaison de valeur**, une mesure au-dessus, en dessous ou égale à une valeur
- **Valeur dans / hors d’une plage**
- **Alerte active**
- **Prise activée / désactivée**, pour une prise Apex
- **Une prise Meross est allumée ou éteinte**
- **L'appareil est en ligne / hors ligne** : choisissez le **Type d'appareil**, **Appareil Cora** ou **Une autre marque sur un aquarium**, puis l’appareil
- **L'appareil tourne, remplit, est en nourrissage, en pause ou dans un mode** : choisissez un **Appareil et état**, puis s’il est dans cet état ou non. Les états sont **En marche**, **Remplit**, **Mode nourrissage actif** et **En pause**, chacun avec son contraire. Un appareil qui n’a pas donné de nouvelles récemment est considéré comme inconnu, et la condition n’est alors pas remplie. Si aucun appareil de l’aquarium n’indique ce qu’il fait, la liste dit *Aucun appareil de cet aquarium n'indique encore ce qu'il fait.*
- **Heure de la journée**, une plage comme 22:00 à 06:00
- **Résultat d’une étape précédente**, qui vérifie si une étape précédente s’est terminée **OK** ou a été **Ignorée**. Utilisez-le pour « essayer ceci, et si cela n’a pas marché, faire plutôt cela »
- **Luminosité du capteur de présence** : **Sombre** ou **Lumineux**. Le capteur ne met à jour sa luminosité que lorsqu’il détecte quelqu’un ; tant qu’il n’en a pas, la condition n’est pas remplie
- **Quelqu'un devant un détecteur de présence** : **En ce moment**, le capteur détecte quelqu’un ou ne détecte personne
- **Appareil activé / désactivé**, pour un appareil IR, avec un **Mode**. Cora vérifie la dernière commande qu’elle a envoyée, pas l’appareil lui-même
- La liste des états d’appareil contient aussi un ATI Straton dans un mode temporisé (**Dans un mode temporisé**, ou **En mode Dim**, **En mode Photo**, etc.)

Avec plusieurs conditions, réglez **Correspondance** sur **Toutes (ET)** ou **Au moins une (OU)**.

## Branches et vérifications par étape {#branches}

Une automatisation peut faire des choses différentes selon les cas. Son premier bloc est **Si**. Touchez **Sinon-si** pour ajouter un autre cas, ou ajoutez un bloc **Sinon** pour tout le reste. Cora exécute le premier bloc dont les conditions sont remplies.

Quand un bloc doit toujours s’exécuter, choisissez **À tout moment** : *Aucune condition : les actions s'exécutent à chaque déclenchement.* Ajouter un **Sinon-si** après lui le transforme de nouveau en **Si**.

Vous pouvez aussi conditionner une seule action. Touchez **Seulement si…** sur cette étape et donnez-lui sa propre condition. Sans condition, l’étape s’exécute toujours.

## Quand elle peut s’exécuter {#when-it-may-run}

- **Délai entre les exécutions** empêche une règle de se redéclencher trop vite. Il démarre à 10 min.
- **N’exécuter qu’entre** limite la règle à une plage horaire, par exemple uniquement en journée.
- **Tester avec les valeurs en direct** vérifie la règle par rapport aux mesures actuelles de votre aquarium, sans rien faire. Il vous dit ce qui *s’exécuterait*, ou pourquoi rien ne s’exécuterait.

## Ce qu’une règle peut faire {#actions}

**Comment lancer Cora Assistant depuis une automatisation ?** Ajoutez l’action **Lancer Cora Assistant** à la règle ou à la scène : elle démarre une session vocale sur votre Cora Max.

Une action qui nécessite un équipement apparaît quand l’un de vos aquariums l’a. Vous choisissez l’appareil, et Cora en déduit l’aquarium. Une même scène ou automatisation peut utiliser des appareils de plusieurs aquariums. S’il y a un seul élément à choisir qui n’est pas un appareil, comme un cycle de nourrissage ou une tâche d’entretien, Cora demande l’**Aquarium** quand plusieurs conviennent.

| Action | Ce qu’elle fait |
|---|---|
| **Contrôler un équipement Apex** | Commander une prise |
| **Lancer ou terminer un cycle de nourrissage Apex** | **Lancer le cycle de nourrissage**, ou **Terminer le cycle de nourrissage maintenant**. L’Apex gère le minuteur de nourrissage et reprend seul |
| **Lancer un test Trident** | Lancer un test. Chaque exécution consomme du réactif |
| **Doser avec une tête DŌS** | Faire une dose mesurée avec une tête DŌS, mettre en pause ou reprendre son programme, ou définir le volume de son réservoir |
| **Contrôler un équipement Red Sea** | Piloter un appareil ReefBeat. Voir la liste ci-dessous |
| **Contrôler une pompe Jecod ou de brassage** | Régler le débit, le mode de vague ou l’alimentation d’une pompe Jecod, ou **Mettre en pause pour le nourrissage**. Le Cora Max de l’aquarium remet la pompe en marche à la fin du nourrissage. Une pompe qui ne communique qu’en Bluetooth ne peut pas être utilisée : *Bluetooth uniquement : Cora ne peut pas l’atteindre depuis les automatisations* |
| **Lire l'AquaWiz maintenant** | Demander une mesure à jour au contrôleur de KH AquaWiz. Au plus une fois toutes les 15 minutes par AquaWiz. Une règle exécutée plus tôt saute la lecture |
| **Lancer Cora Assistant** | Démarrer une session vocale sur chaque Cora Max de cet aquarium, ou sur un seul. Proposé uniquement sur un aquarium qui a un Cora Max. Le Cora Max ne la démarre que si la demande a moins de 2 minutes |
| **Commander une prise Meross** | Mettre une prise de multiprise Meross sur **Allumée** ou **Éteinte**. Elle n’a pas de mode automatique |
| **Contrôler une pompe de brassage Hydor** | Régler le mode et le débit d’une pompe Hydor, l’éteindre, lancer son programme enregistré ou la mettre en pause pour le nourrissage. Voir [Hydor](/help/mobile-hydor#automations) |
| **Contrôler un appareil EcoTech, GNC ou ATI** | Régler l’intensité ou la scène d’une Radion, ou **Clair de lune activé ou désactivé**. Doser avec un Versa, marquer son **réservoir rempli** (cela remet le niveau restant au réservoir plein sans rien doser, donc utilisez-le le jour où vous le remplissez), ou **régler la taille du réservoir**. Remettre n’importe lequel sur son programme. Pour une lampe GNC : **Lancer un orage** (1 à 60 minutes) ou **Arrêter l’orage**. Pour une lampe ATI Straton X, choisissez la lampe dans l’étape : passer à un programme intégré ou enregistré, lancer **Tamisé**, **Photo** ou **Poissons** pendant 1 à 60 minutes ou l’arrêter, régler la luminosité en % du programme, ou **Régler son horloge**. Voir [Lampes ATI Straton X](/help/mobile-straton#automations-voice-activity) |
| **M’envoyer une notification** | Vous envoyer une notification avec votre propre **Titre** et votre **Message** |
| **Attendre avant l’étape suivante** | Faire une pause avant de continuer |
| **Lancer une scène** | Lancer une scène depuis cette règle |
| **Activer ou désactiver une automatisation ou une scène** | Activer ou désactiver une autre règle ou une scène |
| **Créer une tâche d’entretien** | Ajouter une tâche à la liste d’[entretien](/help/mobile-maintenance) de l’aquarium, par exemple changer le média du filtre à CO2 quand le pH passe sous une valeur |

**Ce que peut faire une étape Red Sea.** Seul ce que possèdent les appareils de votre aquarium est listé :

- **ReefDose :** **doser maintenant**, **définir la dose quotidienne**, **programme activé/désactivé**, **définir le volume du flacon**, **réinitialiser la tête** (une règle le fait au plus une fois toutes les 30 minutes).
- **ReefRun :** **pompe marche/arrêt**, **définir la vitesse de la pompe** (5 à 100 %), **contrôle par capteur**, **anti-débordement et godet plein**, **réinitialiser la pompe après un défaut**, et **lever l’arrêt d’urgence** (cela redémarre la pompe, et une règle le lève au plus une fois toutes les 30 minutes).
- **ReefMat :** **avancer le rouleau**, **avance automatique**, **reprendre après un blocage**, **capteur nettoyé**, **avance programmée**. Une règle relance le ReefMat au plus une fois toutes les 30 minutes.
- **ReefATO+ :** **ATO : démarrer un remplissage manuel**, **arrêter le remplissage**, **remplissage automatique**, **définir le volume du réservoir**, **effacer la panne / reprendre**, et **remplir pendant une durée choisie** (1 à 60 secondes, et Cora Max arrête la pompe à la fin du temps).




:::warning Une dose ne s’annule pas, et elle est plafonnée
On ne peut pas retirer une dose de l’aquarium. Une règle ne peut doser qu’avec une tête mesurée avec **Mesurer pour doser** sur un Cora Max. La dose s’exécute sur un Cora Max à l’aquarium. Chaque tête a sa propre limite quotidienne pour les règles, les scènes et Cora Assistant : la **Limite quotidienne pour les automatisations et l’Assistant** sur une tête Neptune DŌS (10 mL par jour sauf si vous la changez dans les réglages de la tête) et la **Dose quotidienne maximale** sur une tête ReefDose. Le constructeur affiche la limite quand vous ajoutez l’étape, et une étape qui dépasserait cette limite est refusée à l’exécution. Personne n’est là pour confirmer.
:::

:::note Ce que fait Créer une tâche d’entretien
Choisissez l’aquarium, puis **Tâche existante** (une tâche existante devient due maintenant) ou **Nouvelle tâche** (donnez-lui un **Nom de la tâche**). Une nouvelle tâche est ponctuelle, due tout de suite, et la règle ne la recrée pas tant qu’elle est encore ouverte. Vous recevez une seule notification, et la tâche ponctuelle quitte la liste quand vous la terminez.
:::

:::note Attendre est court
**Attendre avant l’étape suivante** fait une pause de 60 secondes au plus, et une branche peut attendre 60 secondes au total. Après la pause, l’étape suivante voit des mesures fraîches. Pour un arrêt plus long, comme une pompe de remontée coupée 30 minutes pendant un changement d’eau, utilisez une scène avec **Durée** (voir plus bas).
:::


## Scènes {#scenes}

Une scène est un groupe d’actions qui porte un nom, comme « Changement d’eau », « Mode photo » ou « Nuit ». Ouvrez la page **Scènes** et touchez **Nouvelle scène**. Une scène n’a pas de déclencheur. Vous la lancez avec **Lancer maintenant** dans la liste, depuis une règle avec **Lancer une scène**, ou selon un horaire par une règle avec **À une heure de la journée**.

**Durée** définit combien de temps dure une scène : un nombre de minutes ou d’heures, ou **Jusqu’à ce que je la change**. À la fin du temps, Cora remet les prises de la scène comme elles étaient. Les autres équipements restent tels que la scène les a laissés. Pendant qu’une scène minutée tourne, la liste affiche un compte à rebours et un bouton **Arrêter** qui la termine plus tôt.

Si une scène commande une prise importante, comme un chauffage, un groupe froid, une pompe de remontée ou l’osmolateur, Cora demande avant de la lancer et liste ces étapes. Vous pouvez désactiver cela avec **Demander avant d’exécuter** sur la scène.

Une scène peut en appeler une autre, jusqu’à 3 niveaux. Cora ne lance pas une scène qui s’appelle elle-même, car elle pourrait tourner en boucle et continuer d’agir sur l’aquarium.

Après l’exécution d’une scène, vous voyez ce qui s’est passé étape par étape, y compris ce qui a échoué ou ne s’est pas exécuté.

### Tout mettre en pause pour nourrir {#pause-for-feeding}

**Comment tout mettre en pause pendant que je nourris ?** Créez deux scènes et liez-les au nourrissage.

1. Créez une scène pour le début du nourrissage. Réglez **Durée** sur quelques minutes de plus que ce qu’il vous faut d’habitude.
2. Ajoutez les étapes : mettez vos pompes en mode nourrissage, passez l’écumeur et les autres prises qui ne doivent pas tourner sur **Off**, et lancez un cycle de nourrissage Apex si vous avez un Apex.
3. Sous **Afficher dans le menu Nourrir**, choisissez **Début du repas**.
4. Créez une seconde scène qui remet tout en marche, et choisissez **Fin du repas** pour elle.
5. Touchez **Nourrir** sur le tableau de bord, puis votre scène de début. Touchez votre scène de fin quand vous avez terminé.

Une scène peut démarrer et arrêter une pause ReefRun (pompe arrêtée et relancée) et un cycle de nourrissage Apex. Elle peut faire de même pour EcoTech et Hydor. Un nourrissage Jecod se termine tout seul après la durée réglée.

:::warning Rallumez la pompe de remontée et le chauffage
Si **Début du repas** coupe la pompe de remontée ou le chauffage, **Fin du repas** doit les rallumer. Pour une prise Apex, remettez-la sur **Auto**. Réglez aussi **Durée** sur la scène **Début du repas** : quand elle est écoulée, Cora rétablit d’elle-même les prises. Les autres équipements restent comme la scène les a laissés, **Fin du repas** doit donc quand même les relancer.
:::

## Scènes et automatisations créées sur Cora Max {#scenes-on-cora-max}

Vous pouvez aussi créer et modifier des scènes et des automatisations sur un Cora Max. Sur Cora Max, **Paramètres → Scènes** est la liste des scènes et **Paramètres → Automatisations** est la liste des automatisations, chacune avec un interrupteur, un éditeur et un **Historique des exécutions**. Ce sont les mêmes scènes et automatisations que sur votre téléphone, partagées sur le compte. Un Cora Max plus ancien peut toujours lancer une scène créée sur le téléphone. La modification sur l’appareil est plus récente, en revanche : un Cora Max plus ancien peut donc afficher une scène sans vous laisser la changer. Modifiez-la plutôt depuis le téléphone. Plus de détails dans [Scènes sur Cora Max](/help/max-automation) et [Automatisations sur Cora Max](/help/max-rules).

## Désactiver une règle {#turning-a-rule-off}

Chaque règle a un interrupteur d’activation. Désactiver une règle garde ses réglages, ce qui est pratique quand vous voulez la retrouver la saison suivante.

## Voir ce qu’une règle a fait {#seeing-what-a-rule-did}

Chaque action d’une règle est enregistrée avec **Règle d’automatisation** comme cause. Vous la trouverez dans le [Journal d’activité](/help/mobile-activity). Sur Cora Max, l’**Historique des exécutions** de chaque automatisation liste ses exécutions et combien d’étapes ont réussi, échoué ou ont été ignorées. Voir [Automatisations sur Cora Max](/help/max-rules#run-history).

Une étape qui échoue ou doit attendre ne reste pas en attente. Elle expire aussitôt, l’exécution est enregistrée comme échouée, et vous recevez une notification qui nomme l’automatisation, l’étape et la raison. Une étape échoue par exemple quand son appareil est hors ligne, qu’aucun Cora Max ne peut l’exécuter, que l’appareil la refuse ou ne répond pas, ou qu’un chauffage ou un groupe froid vient d’être commuté. Une étape sur un aquarium retiré ne vous envoie aucune notification.
