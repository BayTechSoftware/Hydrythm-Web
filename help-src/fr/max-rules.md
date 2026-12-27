---
title: Automatisations sur Cora Max
description: Créez, activez, modifiez et supprimez des automatisations sur Cora Max : déclencheurs, conditions, branches Si et À tout moment, étapes, heures et historique.
section: Cora Max
reviewed: 2026-12-22
order: 12
group: Alerts and automation
twin: mobile-automation
---

Une **automatisation** est une règle que Cora exécute pour vous : *quand ceci arrive, vérifier cela, puis faire ceci.* Vous pouvez créer et modifier des automatisations sur Cora Max comme sur votre téléphone. Ce sont les mêmes automatisations, partagées sur votre compte : celle que vous créez sur Cora Max apparaît dans Cora Mobile, et inversement.

Les automatisations ne sont pas des scènes. Une scène est un ensemble enregistré d’actions que vous lancez à la demande ou selon un horaire, et elle n’a pas de déclencheur. Une automatisation a des déclencheurs et peut lancer une scène comme l’une de ses étapes. Les scènes sont dans [Scènes sur Cora Max](/help/max-automation). La page du téléphone couvre les deux : [Automatisations et scènes](/help/mobile-automation).

:::warning Les règles agissent sur de vrais équipements
Si une automatisation commande une pompe, la pompe change d’état même quand personne ne regarde l’écran. Créez une automatisation à la fois et vérifiez ce qu’elle a fait dans l’**Historique des exécutions** avant d’ajouter la suivante.
:::

## Où les trouver {#where-to-find-them}

Ouvrez **Paramètres** et touchez la tuile **Automatisations**. La tuile **Scènes**, à côté, est la liste distincte des scènes.

La liste affiche toutes les automatisations de tous les aquariums de votre compte. Si vous avez plusieurs aquariums, il y a une puce de filtre pour chacun, plus **Tous les aquariums**.

Chaque ligne affiche :

- le nom de l’automatisation
- un résumé d’une ligne de son premier déclencheur, avec **+2 autres** (par exemple) quand elle en a d’autres
- **Dernière exécution** avec l’heure, ou **Pas encore exécutée**
- un interrupteur qui l’active ou la désactive sans l’ouvrir

Touchez une ligne pour la modifier. Tant qu’il n’y en a aucune, la liste dit *Aucune automatisation pour l’instant. Une automatisation exécute ses étapes d’elle-même quand un de ses déclencheurs se produit.*

Touchez **Nouvelle automatisation** pour en créer une. Si vous avez plusieurs aquariums et qu’aucun filtre n’est choisi, Cora Max demande d’abord **Pour quel aquarium sont les étapes ?** Une étape qui concerne un appareil suit toujours l’aquarium de cet appareil : vous pouvez donc utiliser des appareils de tous les aquariums de ce Cora Max.

## Créer une automatisation {#building}

L’éditeur s’intitule **Nouvelle automatisation**, ou **Modifier l’automatisation** pour une automatisation existante. De haut en bas, il contient :

1. **Nom.** Touchez le champ du nom (**Nommez cette automatisation**) et tapez un nom. Il est obligatoire.
2. **Activée.** Un interrupteur. Désactivez-le pour garder l’automatisation sans l’exécuter.
3. **Quand.** Un ou plusieurs déclencheurs. *Chacun de ces déclencheurs lance l’automatisation.* Touchez **Ajouter un déclencheur**.
4. **Si.** Le premier bloc de conditions et d’étapes. Touchez **Ajouter un sinon si** pour ajouter un autre bloc en dessous.
5. **Attente entre deux exécutions** et **Heures actives**.

Touchez **Enregistrer** en bas. Cora Max dit **Automatisation enregistrée.** et revient à la liste. **Annuler** quitte sans enregistrer. S’il manque quelque chose, Cora Max vous le dit : *Donnez un nom à l’automatisation.*, *Ajoutez au moins un déclencheur.* ou *Ajoutez au moins une étape.*

## Ce qui peut réveiller une automatisation {#triggers}

Touchez **Ajouter un déclencheur**. Choisissez un **Type**, remplissez ses champs, puis touchez **Ajouter**. Vous pouvez ajouter plusieurs déclencheurs. Si vous avez plusieurs aquariums, un déclencheur qui lit un aquarium demande aussi l’**Aquarium**.

| Déclencheur | Se déclenche quand |
|---|---|
| **Quand une mesure change** | Une **Mesure** franchit une valeur que vous avez réglée. Choisissez le **Sens** : **En hausse**, **En baisse** ou **Tout changement** |
| **Quand une alerte se déclenche** | Une alerte est **Déclenchée**, **Levée**, ou l’un ou l’autre, réglé dans **Quand elle est**. Choisissez laquelle dans **Alerte**, comme le montre le tableau suivant |
| **À une heure précise** | Une **Heure** de la journée, les **Jours** que vous choisissez (aucun choisi signifie tous les jours). Elle s’exécute dans votre propre fuseau horaire |
| **Quand un appareil Cora se déconnecte ou se reconnecte** | Un appareil Cora (choisissez-le dans **Appareil**) passe **Hors ligne**, revient **En ligne**, ou l’un ou l’autre, réglé dans **Quand il passe** |
| **Quand une prise s’allume ou s’éteint** | Une prise est commutée, quelle que soit la cause. Choisissez la **Prise** (parmi tous les aquariums de ce Cora Max) et le **Changement** : **S’allume**, **S’éteint** ou **S’allume ou s’éteint** |
| **Quand un nourrissage commence** | Un nourrissage démarre sur l’aquarium. Choisissez **Nourrissage de** : **N'importe quel nourrissage**, **Cycle de nourrissage Neptune Apex**, **Nourrissage pompe Jecod** ou **Un nourrissage lancé par Cora** (depuis Cora Mobile, une automatisation ou Cora Assistant). Utilisez-le pour couper une pompe ou un écumeur à chaque nourrissage |

**Quand une prise s’allume ou s’éteint** se déclenche quand Cora voit la prise changer : il peut donc suivre la commutation avec un peu de retard. Une prise qui passe entre auto et manuel sans être commutée ne compte pas. Une automatisation qui commute la prise même qu’elle surveille attend au moins 2 minutes avant de pouvoir s’exécuter à nouveau. Quand il n’y a rien à choisir, il est indiqué *Aucune prise à surveiller pour l’instant.*
Cela marche aussi pour les prises Meross. Les prises Apex sont ouvertes à tous.

:::tip Soyez prévenu quand un appareil Cora décroche
Une automatisation avec **Quand un appareil Cora se déconnecte ou se reconnecte** et l’étape **M’envoyer une notification** vous prévient quand le Cora Max qui lit votre équipement perd l’alimentation ou le Wi-Fi. Pour l’équipement d’une autre marque (Neptune Apex, Red Sea, etc.), choisissez **Quand une alerte se déclenche** puis **Un appareil ne répond plus**.
:::

### Quelle alerte {#which-alert}

Avec **Quand une alerte se déclenche**, la liste **Alerte** propose :

| Choix | Ce qu’il couvre |
|---|---|
| **Toute alerte** | Toutes les alertes de l’aquarium |
| **Fuite** | Une alerte de fuite |
| **Seuil** | Une mesure hors de sa plage saine |
| **Vitesse de variation** | Une mesure qui évolue plus vite que ce que vous autorisez |
| **Un appareil ne répond plus** | Un appareil est devenu muet. Choisissez le type d’appareil, par exemple Neptune Apex, Red Sea ou AquaWiz. Cora utilise la même alerte *appareil muet* que dans [Alertes](/help/mobile-alerts#stopped-reporting), donc le délai avant son déclenchement est votre propre réglage d’alerte |
| **N'importe quel problème d'appareil** | N’importe lequel des problèmes de la liste suivante |
| **Un problème d'appareil précis** | Un problème que vous choisissez dans la liste suivante |
| **Une alerte sur une mesure** | Une alerte sur une seule mesure que vous choisissez |

La surveillance de l’écumeur ajoute deux choix : **Godet de l’écumeur plein** et **Production de l’écumeur modifiée**. Pour **Un appareil ne répond plus**, vous voyez aussi EcoTech (réseau, éclairage, doseur), Caméra, Inkbird, Hydor, GNC et ATI.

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

## Conditions {#conditions}

Les conditions décident si les étapes d’un bloc s’exécutent. Sous **Si** (ou **Sinon si**), touchez **Ajouter une condition**, choisissez un **Type** et remplissez-le. Pour un appareil ou une prise, vous choisissez l’appareil lui-même, parmi tous les aquariums de ce Cora Max, listés sous le nom de chacun. Si un aquarium ne peut pas être lu, Cora Max indique *Impossible de vérifier <aquarium>.* et affiche **Réessayer**.

| Condition | Vérifie |
|---|---|
| **Mesure au-dessus ou en dessous d’une valeur** | Une **Mesure**, avec **Comparaison** et une **Valeur** |
| **Mesure dans ou hors d’une plage** | Une **Mesure** par rapport à un **Min** et un **Max**. Activez **Dans la plage** pour « entre », désactivez pour « hors de ». Le min doit être inférieur au max |
| **Alerte active ou levée** | Si une **Alerte** est active en ce moment (**Est active**) ou non |
| **Prise Apex allumée ou éteinte** | Une **Prise** Apex, **Est allumé** ou éteinte |
| **Une prise Meross est allumée ou éteinte** | Cette prise, allumée ou éteinte |
| **Appareil Cora en ligne ou hors ligne** | Un **Appareil**, **Est en ligne** ou hors ligne |
| **L'appareil tourne, remplit, est en nourrissage, en pause ou dans un mode** | Choisissez un **Appareil et état**, puis s’il est dans cet état ou non. Les états sont **En marche**, **Remplit**, **Mode nourrissage actif** et **En pause**, chacun avec son contraire. Un appareil qui n’a pas donné de nouvelles récemment est considéré comme inconnu, et la condition n’est alors pas remplie. Si aucun appareil de l’aquarium n’indique ce qu’il fait, la liste dit *Aucun appareil de cet aquarium n'indique encore ce qu'il fait.* |
| **Heure de la journée** | Une plage, **De** et **À**. Les deux heures doivent être différentes |

Quand un bloc a plusieurs conditions, choisissez comment elles se combinent : **Toutes ces conditions** ou **Une de ces conditions**.

Une condition d’état d’appareil couvre aussi un ATI Straton dans un mode temporisé (**Dans un mode temporisé**, ou **En mode Dim**, **En mode Photo**, etc.).

## Si, Sinon si et À tout moment {#branches}

Une automatisation peut faire des choses différentes selon les cas. Son premier bloc est **Si**. Touchez **Ajouter un sinon si** pour ajouter un autre bloc en dessous. Cora exécute le premier bloc dont les conditions sont remplies, et aucun autre.

- **Ajouter un sinon si** est grisé tant que **Si** n’a pas de condition : *Ajoutez une condition à Si avant d'ajouter une autre branche.*
- Le dernier bloc peut être sans condition. Il s’appelle **Sinon**, et il s’exécute quand aucun bloc au-dessus n’a correspondu. Seul le dernier bloc peut être sans condition : *Seule la dernière branche peut être sans condition. Ajoutez-lui une condition ou supprimez les branches qui suivent.*
- Touchez la corbeille d’un bloc pour le retirer (**Supprimer cette branche**). Le bloc **Si** ne peut pas être retiré.
- Chaque bloc qui a des conditions a besoin d’au moins une étape : *Chaque branche avec des conditions a besoin d’une étape. Ajoutez-en une ou supprimez la branche.*

### À tout moment {#anytime}

Quand une automatisation n’a qu’un seul bloc, **Si** affiche une puce **À tout moment**. Choisissez-la et le bloc n’a plus de condition : *Les étapes s’exécutent à chaque déclenchement.* Si le bloc avait déjà des conditions, Cora Max demande d’abord **Supprimer les conditions de cette branche ?**, et le bouton **Supprimer les conditions** confirme. Touchez **Ajouter une condition** pour revenir à un **Si** normal.

## Étapes {#steps}

Sous **Alors**, touchez **Ajouter une étape** pour choisir ce que fait l’automatisation. Une étape fait une seule chose, et elles s’exécutent dans l’ordre. Les étapes sont les mêmes que dans une scène, et seuls les types d’équipement présents sur vos aquariums de ce Cora Max sont proposés. Elles sont toutes listées dans [Scènes sur Cora Max](/help/max-automation#building-a-scene).

Sur chaque étape :

- Les flèches la déplacent vers le haut ou le bas, et la croix la retire.
- L’icône de filtre est **Seulement si**. Touchez-la pour donner à cette étape sa propre condition. L’étape affiche alors **Seulement si** et la condition. Sans condition, elle indique **S’exécute toujours**. Dans le **Seulement si** d’une étape, vous pouvez aussi vérifier comment une étape précédente s’est passée (**Résultat d’une étape précédente**, avec **A réussi**, **A échoué** ou **Ignorée**) : « essayer ceci, et si cela n’a pas marché, faire plutôt cela ».

Une étape créée sur votre téléphone que Cora Max ne peut pas modifier indique **Non modifiable ici**. Elle s’exécute quand même. Modifiez-la sur votre téléphone.

:::warning Une dose ne s’annule pas, et elle est plafonnée
On ne peut pas retirer une dose de l’aquarium. Chaque tête de dosage a sa propre limite quotidienne pour les automatisations, les scènes et Cora Assistant : **Limite quotidienne pour les automatisations et l’Assistant** sur une tête Neptune DŌS (10 mL par jour sauf si vous la changez dans les réglages de la tête) et **Dose quotidienne maximale** sur une tête ReefDose. Une étape qui dépasserait la limite de sa tête est refusée à l’exécution. Personne n’est là pour confirmer, donc vérifiez la limite avant de créer une automatisation de dosage.
:::

## Quand elle peut s’exécuter {#when-it-may-run}

- **Attente entre deux exécutions** empêche une automatisation de se redéclencher trop vite. Touchez-la et saisissez les minutes entre deux exécutions, de 0 à 1440. Elle démarre à 10 minutes.
- **Heures actives** la limite à une plage, par exemple uniquement en journée. Touchez-la, puis choisissez le début et la fin (**De** et **À**). Ils doivent être différents. Le réglage par défaut est **Toute la journée**. La croix à côté la remet sur **Toute la journée**.

Un déclencheur qui se produit pendant l’attente, ou en dehors des heures actives, n’exécute pas les étapes. L’historique l’enregistre comme *Non exécutée : Cora l’a retenue*.

## Historique des exécutions {#run-history}

Ouvrez une automatisation et touchez l’icône d’horloge dans la barre du haut (**Historique des exécutions**) pour voir ce qu’elle a fait. Chaque exécution affiche :

- l’heure de son début
- le résultat : **3 réussies, 0 échouées, 1 ignorées**, ou **En cours** tant qu’elle tourne
- **Branche 2**, etc., quand l’automatisation a plus d’un bloc, pour vous dire quel bloc s’est exécuté
- pour une étape ignorée, quelle étape et pourquoi (par exemple *sa condition n’était pas remplie*)

Une exécution retenue affiche **Non exécutée : Cora l’a retenue**. Tant qu’il n’y en a aucune, il est écrit **Aucune exécution pour l’instant.** Si le chargement échoue, vous voyez **Impossible de charger l’historique.** et **Réessayer**.

Une étape qui échoue ou doit attendre ne reste pas en attente. Elle expire aussitôt, l’exécution est enregistrée comme échouée, et vous recevez une notification qui nomme l’automatisation, l’étape et la raison. Une étape échoue par exemple quand son appareil est hors ligne, qu’aucun Cora Max ne peut l’exécuter, que l’appareil la refuse ou ne répond pas, ou qu’un chauffage ou un groupe froid vient d’être commuté. Chaque action d’une automatisation est enregistrée dans le [Journal d’activité](/help/max-activity) avec **Règle d’automatisation** comme cause.

## Désactiver ou supprimer une automatisation {#turning-off-or-deleting}

Pour la mettre en pause, désactivez son interrupteur dans la liste, ou **Activée** dans l’éditeur. Ses réglages sont conservés. Pour la retirer, ouvrez-la et touchez la corbeille (**Supprimer l’automatisation**). Cora Max demande **Supprimer cette automatisation ?** et précise *Elle ne s’exécutera plus nulle part. Cette action est irréversible.*

## Automatisations, scènes et verrouillage enfant {#scenes-and-child-lock}

- Une automatisation peut lancer une scène avec l’étape **Lancer une scène**, et activer ou désactiver une autre automatisation ou scène avec **Activer ou désactiver une automatisation ou une scène**. Une scène peut aussi contenir ces deux étapes. Cora ne lance pas une scène qui s’appelle elle-même.
- Tant que le [verrouillage enfant](/help/max-settings#child-lock) a verrouillé l’écran, chaque toucher est ignoré, donc vous ne pouvez pas ouvrir, modifier ni activer une automatisation depuis cet écran, comme pour toutes les autres commandes. Déverrouillez-le d’abord. Les automatisations continuent de s’exécuter pendant que l’écran est verrouillé.
