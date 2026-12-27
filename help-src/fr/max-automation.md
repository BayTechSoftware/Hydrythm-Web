---
title: Scènes sur Cora Max
description: Créez, lancez, modifiez et supprimez des scènes sur Cora Max, depuis Paramètres, Scènes ou une tuile de scène du tableau de bord, avec tous les types d’étapes.
section: Cora Max
reviewed: 2026-12-23
order: 11
group: Alerts and automation
twin: mobile-automation
---

Une **scène** est un ensemble enregistré d’actions sur l’équipement qui s’exécutent ensemble, soit pendant une durée fixe, soit jusqu’à ce que vous l’arrêtiez. Vous pouvez créer, lancer et modifier des scènes sur Cora Max. Les scènes créées sur votre téléphone et sur Cora Max sont les mêmes scènes.

Une scène n’a pas de déclencheur : vous la lancez vous-même, ou une automatisation la lance. Les règles du type « quand ceci arrive, fais cela » sont des **automatisations**, et vous pouvez aussi les créer sur Cora Max. Elles sont dans [Automatisations sur Cora Max](/help/max-rules). La page du téléphone couvre les deux : [Automatisations et scènes](/help/mobile-automation).

![La liste des scènes sur Cora Max, avec une puce de filtre par aquarium et un bouton Nouvelle scène](img/max-automation.webp "La liste des scènes, filtrée par aquarium. Tant qu’il n’y a aucune scène, elle l’indique et propose Nouvelle scène.")

## Où trouver les scènes {#where-to-find-scenes}

**Paramètres → Scènes** ouvre la liste de toutes les scènes de tous vos aquariums. Si vous avez plusieurs aquariums, il y a une puce de filtre pour chacun, plus **Tous les aquariums**. À côté se trouve la tuile **Automatisations**, qui est la liste des automatisations, pas des scènes.

Touchez une scène pour la modifier, ou touchez **Nouvelle scène** pour en créer une. Si vous avez plusieurs aquariums et qu’aucun filtre n’est choisi, Cora Max demande **Pour quel aquarium est cette scène ?**

## Créer une scène {#building-a-scene}

**Comment lancer Cora Assistant depuis une automatisation ?** Ajoutez l’étape **Lancer Cora Assistant** à la scène ou à l’automatisation : elle démarre une session vocale sur votre Cora Max.

![Un formulaire Nouvelle scène vide sur Cora Max](img/max-scene-builder.webp "Une nouvelle scène : un nom, Permanente ou Minutée, Demander avant d’exécuter, puis Ajouter une étape.")

1. Tapez un **Nom de la scène**.
2. Touchez **Ajouter une étape** et choisissez ce que fait l’étape. Vous voyez les types d’équipement présents sur n’importe quel aquarium de ce Cora Max. Pour une étape qui concerne un appareil, vous choisissez l’appareil parmi tous ces aquariums, listés sous le nom de chacun : une même scène peut donc utiliser plusieurs aquariums. Si un aquarium ne peut pas être lu, Cora Max indique *Impossible de vérifier <aquarium>.* et affiche **Réessayer**. Les types d’étape sont :
   - **Contrôler un équipement Apex** : mettre une prise Neptune Apex sur **ON**, **OFF** ou **AUTO**.
   - **Contrôler un équipement Red Sea** : choisissez un **Appareil Red Sea** et l’**Action** à faire. Voir la liste ci-dessous.
   - **Contrôler une pompe Jecod ou de brassage** : régler le débit, le mode de vague ou la fréquence d’une pompe Jecod, l’allumer ou l’éteindre, ou **Mettre en pause pour le nourrissage**. Le Cora Max de l’aquarium remet la pompe en marche à la fin du nourrissage. Une pompe qui ne communique qu’en Bluetooth ne peut pas être utilisée dans une scène ou une automatisation.
   - **Lancer ou terminer un cycle de nourrissage Apex** : choisissez le **Cycle** (Feed A, B, etc.) et **Lancer le cycle de nourrissage**, ou **Terminer le cycle de nourrissage maintenant**. L’Apex gère le minuteur de nourrissage et reprend seul.
   - **Lancer un test Trident** : alcalinité, combiné ou nutriments. Chaque test consomme du réactif.
   - **Doser avec une tête DŌS** : choisissez la **Tête DŌS** et l’**Action** : **Doser maintenant** (avec une quantité), **Mettre en pause le programme de la tête**, **Reprendre le programme de la tête**, ou **Définir le volume du réservoir** (le volume actuel du réservoir, et en option sa taille).
   - **Attendre avant l’étape suivante** : faire une pause de 60 secondes au plus. Une scène peut attendre 60 secondes au total.
   - **M’envoyer une notification** : une notification pour vous, avec un **Titre** et un **Message** facultatifs.
   - **Lancer Cora Assistant** : démarre une session vocale sur **Chaque Cora Max de cet aquarium** ou sur **Ce Cora Max**. Proposé uniquement sur un aquarium qui a un Cora Max, et le Cora Max ne la démarre que si la demande a moins de 2 minutes.
   - **Lire l'AquaWiz maintenant** : demande une mesure à jour au contrôleur de KH AquaWiz, comme **Lire maintenant** sur sa page. Il lit au plus une fois toutes les 15 minutes par AquaWiz. Une scène ou une automatisation exécutée plus tôt saute la lecture.
   - **Lancer une scène** : lancer une autre scène depuis celle-ci.
   - **Activer ou désactiver une automatisation ou une scène** : activer ou désactiver une autre automatisation ou scène.
   - **Créer une tâche d’entretien** : ajouter une tâche à la liste d’entretien de l’aquarium. Donnez-lui un **Nom de la tâche**, ou rendez une tâche existante due.
   - **Commander une prise Meross** : choisissez la **Prise** et mettez-la sur **Allumée** ou **Éteinte**. Elle n’a pas de mode automatique.
   - **Contrôler une pompe de brassage Hydor** : régler un mode et un débit, éteindre, lancer le programme enregistré ou mettre en pause pour le nourrissage.
   - **Contrôler un appareil EcoTech** : l’intensité ou la scène d’une Radion, **Radion : clair de lune activé ou désactivé**, une dose Versa, **Versa : réservoir rempli** (remet le niveau restant au réservoir plein sans rien doser, donc utilisez-le le jour où vous le remplissez), **Versa : régler la taille du réservoir**, ou retour au programme.
   - **Contrôler une lampe GNC** : **GNC : lancer un orage** (1 à 60 minutes) ou **GNC : arrêter l’orage**.
   - **Contrôler une lampe ATI Straton X** : choisissez la lampe, puis **ATI : lancer Tamisé, Photo ou Poissons** (1 à 60 minutes), **ATI : retour au programme**, **ATI : utiliser un programme** (un programme intégré ou enregistré), **ATI : régler la luminosité** ou **ATI : régler son horloge** (Cora Max règle la lampe sur sa propre heure et son propre fuseau).
3. Ajoutez d’autres étapes de la même façon. Vous pouvez les réordonner ou les retirer. Une étape que cet écran ne peut pas modifier indique **Non modifiable ici**. Modifiez-la sur votre téléphone.
4. Choisissez combien de temps elle dure. **Minutée** tourne pendant les minutes réglées dans **Durée (minutes)**, de 1 à 1440. **Permanente** tourne jusqu’à ce que vous l’arrêtiez. Quand une scène minutée se termine, Cora remet ses prises comme elles étaient. *Seules les étapes de prise sont restaurées à la fin.*
5. Laissez **Demander avant d’exécuter** activé, sauf si vous êtes sûr que la scène ne touche jamais à quelque chose qui mérite une vérification.
6. Touchez **Enregistrer**.

**Ce que peut faire une étape Red Sea.** Seul ce que possèdent les appareils de votre aquarium est listé :

- **ReefDose :** **doser maintenant**, **définir la dose quotidienne**, **programme activé/désactivé**, **définir le volume du flacon**, **réinitialiser la tête** (une règle le fait au plus une fois toutes les 30 minutes).
- **ReefRun :** **pompe marche/arrêt**, **définir la vitesse de la pompe** (5 à 100 %), **contrôle par capteur**, **anti-débordement et godet plein**, **réinitialiser la pompe après un défaut**, et **lever l’arrêt d’urgence** (cela redémarre la pompe, et une règle le lève au plus une fois toutes les 30 minutes).
- **ReefMat :** **avancer le rouleau**, **avance automatique**, **reprendre après un blocage**, **capteur nettoyé**, **avance programmée**. Une règle relance le ReefMat au plus une fois toutes les 30 minutes.
- **ReefATO+ :** **ATO : démarrer un remplissage manuel**, **arrêter le remplissage**, **remplissage automatique**, **définir le volume du réservoir**, **effacer la panne / reprendre**, et **remplir pendant une durée choisie** (1 à 60 secondes, et Cora Max arrête la pompe à la fin du temps).


:::note Les doses dans une scène
Une tête Neptune DŌS est une étape de scène : utilisez **Doser avec une tête DŌS**. Une étape **ReefDose : doser maintenant** l’est aussi, et elle a son propre **Dose max (mL)**. Laissez-le vide pour 10 mL. Une dose au-dessus de ce plafond est refusée, jamais réduite.

Chaque tête de dosage a aussi sa propre limite quotidienne pour les scènes, les automatisations et Cora Assistant, appliquée à l’exécution de la scène : **Limite quotidienne pour les automatisations et l’Assistant** sur une tête DŌS (10 mL par jour sauf si vous la changez dans les réglages de la tête) et **Dose quotidienne maximale** sur une tête ReefDose. Une étape qui dépasserait la limite de sa tête est refusée. Gardez **Demander avant d’exécuter** activé pour toute scène qui dose.
:::


### Tout mettre en pause pour nourrir {#pause-for-feeding}

**Comment tout mettre en pause pendant que je nourris ?** Créez deux scènes et liez-les au nourrissage.

1. Créez une scène pour le début du nourrissage. Choisissez **Minutée**, quelques minutes de plus que ce qu’il vous faut d’habitude.
2. Ajoutez les étapes : mettez vos pompes en mode nourrissage, passez l’écumeur et les autres prises qui ne doivent pas tourner sur **Off**, et lancez un cycle de nourrissage Apex si vous avez un Apex.
3. Sous **Afficher dans le menu Nourrissage**, choisissez **Début du repas**.
4. Créez une seconde scène qui remet tout en marche, et choisissez **Fin du repas** pour elle.
5. Balayez vers le haut sur le tableau de bord et touchez votre scène de début. Touchez votre scène de fin quand vous avez terminé.

Une scène peut démarrer et arrêter une pause ReefRun (pompe arrêtée et relancée) et un cycle de nourrissage Apex. Elle peut faire de même pour EcoTech et Hydor. Un nourrissage Jecod se termine tout seul après la durée réglée.

:::warning Rallumez la pompe de remontée et le chauffage
Si **Début du repas** coupe la pompe de remontée ou le chauffage, **Fin du repas** doit les rallumer. Pour une prise Apex, remettez-la sur **Auto**. Gardez la scène **Début du repas** **Minutée** : quand le temps est écoulé, Cora rétablit d’elle-même les prises. Les autres équipements restent comme la scène les a laissés, **Fin du repas** doit donc quand même les relancer.
:::

## Lancer une scène {#running-a-scene}

Les scènes apparaissent comme des tuiles sur le tableau de bord. Touchez **Lancer** pour en démarrer une.

Si la scène demande avant de s’exécuter, Cora Max liste d’abord ce qu’elle va faire, une ligne par étape. Lisez la liste, puis lancez la scène ou annulez.

Pendant qu’une scène minutée tourne, sa tuile compte à rebours jusqu’à la fin et affiche **Arrêter** si vous voulez la terminer plus tôt. La tuile d’une scène permanente l’indique en cours jusqu’à ce que vous touchiez **Arrêter**. Quand une scène se termine ou que vous l’arrêtez, la tuile affiche **Restauration…** pendant que Cora remet l’équipement comme avant.

Lancer ou arrêter une scène passe par Cora Cloud, comme toute autre commande. Vous trouverez le résultat dans le [Journal d’activité](/help/max-activity).

Vous pouvez aussi lancer une scène à la voix : *« Lance la scène changement d’eau. »* Le verrouillage enfant la bloque comme toute autre commande. Sinon, utilisez la tuile, **Paramètres → Scènes**, ou votre téléphone.

Si une scène refuse de se lancer ou de s’arrêter, consultez [Résolution de problèmes](/help/troubleshooting).

:::note Le verrouillage enfant couvre aussi les scènes
Tant que le [verrouillage enfant](/help/max-settings#child-lock) a verrouillé l’écran, vous ne pouvez pas lancer, arrêter ni modifier une scène depuis cet écran, comme pour toutes les autres commandes.
:::

Une étape qui échoue ou doit attendre ne reste pas en attente. Elle expire aussitôt, l’exécution est enregistrée comme échouée, et vous recevez une notification qui nomme l’automatisation, l’étape et la raison. Une étape échoue par exemple quand son appareil est hors ligne, qu’aucun Cora Max ne peut l’exécuter, que l’appareil la refuse ou ne répond pas, ou qu’un chauffage ou un refroidisseur vient d’être commuté. Une étape sur un aquarium retiré ne vous envoie aucune notification.

## Modifier ou supprimer une scène {#editing-or-deleting-a-scene}

Pour changer une scène, ouvrez-la depuis **Paramètres → Scènes** ou faites un appui long sur sa tuile dans le tableau de bord. Changez ce qu’il faut et touchez **Enregistrer**. Pour la retirer, touchez **Supprimer la scène**. C’est irréversible.

:::note Un Cora Max plus ancien peut lancer une scène mais pas la modifier
Les anciennes versions de Cora Max affichent et lancent toujours toutes les scènes, mais ne peuvent pas en changer une. Mettez Cora Max à jour ([Mises à jour et récupération](/help/max-updates)), ou modifiez la scène sur votre téléphone.
:::
