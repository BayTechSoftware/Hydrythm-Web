---
title: Pompes Hydor Koralia Wi-Fi
description: Ajoutez une pompe Hydor Koralia Wi-Fi à Cora, réglez son débit ou un programme, mettez-la en pause pour le nourrissage et pilotez-la par automatisation ou à la voix.
section: Cora Mobile
reviewed: 2026-12-23
order: 21
group: Equipment
twin: max-device-control
---

Cette page explique comment ajouter une pompe de brassage Hydor Koralia Wi-Fi à Cora et la faire fonctionner : un débit pour toute la journée, un programme journalier ou une pause nourrissage. Commencez par **Appareils → Ajouter un appareil → Hydor**.

## Ce qu’il vous faut {#what-you-need}

- Un Cora Max à l’aquarium, sur le même réseau Wi-Fi que la pompe. Votre téléphone ne parle jamais directement à la pompe. Chaque commande va à ce Cora Max, qui l’envoie à la pompe par votre Wi-Fi domestique. Sans Cora Max, la ligne **Hydor** affiche **Nécessite Cora Max** et reste grisée.
- La pompe déjà configurée dans l’application Hydor et sur votre Wi-Fi.
- L’e-mail et le mot de passe de votre compte Hydor, ou le nom ou l’adresse MAC de la pompe tels que l’application Hydor les affiche.

## Comment Cora parle à la pompe {#how-cora-talks-to-the-pump}

Les pompes Koralia Wi-Fi reçoivent seulement des commandes. Elles ne transmettent ni leurs réglages ni leur programme. La page de la pompe montre donc ce que Cora lui a envoyé en dernier, pas ce que la pompe dit faire. Le bouton **(i)** de la page explique la même chose.

Un programme réglé dans Cora n’apparaît pas non plus dans l’application Hydor. Si vous enregistrez un programme dans l’application Hydor, il remplace celui de Cora sur la pompe, et Cora ne voit pas ce changement.

Le Cora Max sur le Wi-Fi de la pompe envoie les commandes. Sur un aquarium dont l’appareil principal n’est pas un Cora Max, le Cora Max actif ayant le numéro le plus bas de l’aquarium fait le travail Hydor, il continue donc de fonctionner. Un second Cora Max de l’aquarium qui n’est pas sur ce Wi-Fi peut quand même la contrôler : depuis un autre Cora Max ou l’application, les commandes passent par Cora Cloud jusqu’au Cora Max sur le Wi-Fi de la pompe. La voix et les automatisations suivent le même chemin.

Sous les cartes, une note indique *Cette pompe reçoit seulement des commandes et ne renvoie rien. L'application Hydor n'affichera donc pas un programme réglé ici.* Le bouton **(i)**, *Comment Cora communique avec cette pompe*, l’explique.

## Ajouter une pompe {#adding-a-pump}

1. Allez dans **Appareils → Ajouter un appareil → Hydor**. L’écran **Ajouter une pompe Hydor** s’ouvre.
2. Connectez-vous avec l’e-mail et le mot de passe que vous utilisez dans l’application Hydor, puis touchez **Se connecter**. Cora utilise votre mot de passe Hydor une seule fois pour lire vos pompes et ne l’enregistre jamais. Si vous avez créé votre compte Hydor autrement et n’avez pas de mot de passe, définissez-en un avec **Mot de passe oublié** dans l’application Hydor, ou touchez **Saisir l’adresse manuellement**.
3. Le Cora Max cherche des pompes Hydor sur son réseau Wi-Fi. Cela prend quelques secondes. Une pompe que le Cora Max ne voit pas pour le moment est marquée **Non vu sur le Wi-Fi**. Vous pouvez quand même l’ajouter, mais vérifiez qu’elle est allumée et sur le même Wi-Fi.
4. Touchez **Ajouter** sur votre pompe. Dans **Ajouter cette pompe**, donnez-lui un **Nom**, choisissez l’**Aquarium** et touchez **Ajouter la pompe**.

Hydor garde les noms de pompes dans son propre cloud, le nom que vous donnez ici ne vaut donc que dans Cora. Une pompe appartient à un seul aquarium à la fois.

Si votre pompe n’est pas dans la liste, ouvrez l’application Hydor, touchez **Sync** dans son menu, puis touchez **Réessayer**.

**Saisir l’adresse manuellement.** Tapez le nom de pompe affiché par l’application Hydor (il ressemble à *Aqamai_KPM_a6:e5:7c:37:40:4d*) ou l’adresse MAC de la pompe dans **Adresse de la pompe**. Si Cora ne peut pas en déduire le modèle, choisissez **Hydor Koralia Wi-Fi S** ou **M** sous **Modèle**, puis touchez **Ajouter**.

## La page de la pompe {#the-pumps-page}

Ouvrez la pompe depuis l’onglet **Appareils**. En haut, vous voyez si elle est **En ligne** ou **Hors ligne**, et ce que Cora a fait en dernier, par exemple **Réglé par Cora à 08:53**, **Exécute son programme enregistré** ou **Nourrissage jusqu’à 12:30**. Une pompe neuve indique **Pas encore réglé par Cora**.

La page est organisée comme toutes les pages de pompe de brassage de Cora Mobile. La carte du haut contient l’interrupteur, le réglage actuel, comme *Vague · 20-80%*, et **Nourrissage**. Si la dernière commande n’a pas atteint la pompe, la raison s’affiche ici.

En dessous, choisissez entre **Manuel** et **Programme**, et chacun a sa propre carte. Le côté qui fonctionne indique **en cours**. Choisir **Programme** lance le programme enregistré de la pompe. Choisir **Manuel** revient au dernier réglage pour toute la journée.

### Manuel {#same-all-day}

Touchez un mode pour l’exécuter toute la journée : **Vague**, **Doux**, **Constant**, **Aléatoire** ou **Nuit**. Réglez ensuite :

- **Débit**, de 0 à 100 %.
- **Débit bas**, le débit plus faible vers lequel descend un motif **Vague**, **Doux** ou **Aléatoire**.
- **Période de vague**, de 0,25 à 2,5 secondes, pour **Vague** uniquement.

Un curseur envoie sa nouvelle valeur quand vous le relâchez.

Cora enregistre **Manuel** sur la pompe comme un programme à un seul créneau, et fait de même quand vous éteignez la pompe. Une commande en direct seule ne tient qu’environ 10 à 20 minutes avant que la pompe ne reprenne son programme enregistré ; c’est donc l’enregistrement qui la fait durer. Votre propre programme reste enregistré dans Cora, et **Programme** le remet en place.

Si la pompe exécute peut-être un programme réglé dans l’application Hydor, que Cora ne peut pas lire, Cora demande, la première fois que vous l’éteignez ou réglez **Manuel** ici : *Remplacer le programme de l’application Hydor ?* Touchez **Continuer** pour le remplacer ou **Annuler** pour le garder. La voix et les automatisations ne demandent pas : elles passent outre.

### Pause de nourrissage {#feeding}

Sous **Nourrissage**, touchez **5**, **10**, **15** ou **30** minutes. La pompe s’arrête pendant la pause, et la page fait le compte à rebours (*Nourrissage · 4:32 restantes*). Touchez **Terminer le nourrissage** pour finir plus tôt. Seule, une pompe Hydor ne tient un arrêt qu’environ 10 à 20 minutes : le Cora Max renvoie donc l’arrêt tant que dure le nourrissage, et la pompe reste arrêtée pendant toute la pause. À la fin de la pause, le Cora Max rétablit ce que la pompe faisait, vous n’avez donc pas besoin de garder la page ouverte.

### Programme {#schedule}

Un programme est un ensemble de plans qui se répète chaque jour. Chaque plan a une heure de début et de fin, un mode et son débit. Les plans commencent et finissent à l’heure pile ou à la demie, jusqu’à 48 par jour. Un plan peut courir pendant la nuit.

Toute modification passe par l’éditeur de programme. **Modifier**, toucher un plan et **Ajouter au programme** ouvrent tous l’éditeur, avec ce plan ou un nouveau prêt à être modifié. Rien n’est envoyé à la pompe avant que vous touchiez **Appliquer**, qui envoie toute la journée d’un coup (*Programme enregistré et lancé.*). Si la pompe exécute peut-être un programme réglé dans l’application Hydor, Cora demande à ce moment-là *Remplacer le programme de l’application Hydor ?* Si vous fermez l’éditeur avant d’enregistrer, Cora vous le demande d’abord. Les moments de la journée sans plan s’affichent sous le graphique, et la pompe est alors au repos. Un nouveau plan qui en chevauche un existant remplace ces demi-heures.

Le menu du programme propose :

- **Copier le programme vers…** : cochez d’autres pompes de l’aquarium (Hydor, Jecod) et touchez **Vérifier**. Chaque pompe s’ouvre dans son propre éditeur avec la journée copiée et s’enregistre séparément. Voir [Programmer l’équipement](/help/mobile-schedules#copying-a-program-between-pumps).
- **Copier depuis…** : reprenez le programme d’une autre pompe de brassage, sur n’importe lequel de vos aquariums. Chaque plan reçoit le mode Hydor le plus proche, les horaires passent à la demi-heure, et la copie s’ouvre dans l’éditeur avec la liste de ce qui a changé.
- **Enregistrer le programme sous…** : gardez cette journée sous un nom, jusqu’à 60 caractères.
- **Programmes enregistrés…** : choisissez un programme enregistré et touchez **Charger dans l’éditeur**. Il remplace toute la journée de la pompe une fois que vous l’enregistrez. Les programmes enregistrés appartiennent à l’aquarium, toute pompe Hydor qui s’y trouve peut les utiliser.
- **Partager ce programme** et **Coller un code de programme…** : un code collé s’ouvre aussi dans l’éditeur, et rien n’est envoyé avant que vous touchiez **Appliquer**.

### Renommer et retirer {#renaming-and-removing}

Le menu à trois points en haut à droite propose **Renommer**, **Paramètres** et **Retirer l’appareil**. Retirer une pompe arrête sa commande par Cora. La pompe continue ce qu’elle fait à ce moment-là, et rien n’est réinitialisé sur la pompe.

## Sur le tableau de bord {#on-the-dashboard}

Vous pouvez ajouter une tuile Hydor sur votre téléphone et sur Cora Max. Sur le téléphone, touchez **Ajouter une tuile** dans l’éditeur de tableau de bord, choisissez **Pompe de brassage** (*Toute pompe de brassage ou gyre de cet aquarium*) puis la pompe. Sur Cora Max, ajoutez une tuile **Pompe de brassage** dans son éditeur et choisissez la pompe. La tuile affiche le débit et ce que la pompe exécute, et la toucher ouvre la page de la pompe. Plus de détails dans [Contrôler l’équipement depuis Cora Max](/help/max-device-control#hydor).

## Automatisations {#automations}

Dans **Paramètres → Automatisations**, ajoutez l’action **Contrôler une pompe de brassage Hydor**. Elle apparaît sur les aquariums qui ont une pompe Hydor, et fonctionne avec n’importe quel déclencheur.

Choisissez la **Pompe**, puis l’**Action** :

- **Régler un mode** : choisissez le **Mode**, puis le **Débit**, et pour Vague, Doux ou Aléatoire le **Débit bas**. Vague a aussi la **Période de vague**.
- **Éteindre**.
- **Lancer le programme enregistré**.
- **Terminer la pause de nourrissage**.
- **Mettre en pause pour le nourrissage** : 5, 10, 15 ou 30 minutes.

Dans la liste des pompes, chaque pompe porte le nom que vous lui avez donné dans Cora, sinon son modèle et les quatre derniers caractères de son adresse MAC, par exemple *Hydor Koralia Wi-Fi M 404d*. L’adresse MAC se trouve dans la section **Connexion**, sous **Paramètres** dans le menu à trois points de la page de la pompe. Dans la liste des automatisations, une étape Hydor est décrite en toutes lettres, par exemple *Éteindre la pompe Hydor* ou *Mettre la pompe Hydor en pause 10 min*. Plus de détails sur les règles dans [Automatisations et scènes](/help/mobile-automation).

## La voix et Cora Assistant {#voice}

Vous pouvez demander à Cora de régler un mode et un débit, d’éteindre la pompe, de lancer son programme enregistré, ou de démarrer ou terminer une pause nourrissage, par exemple *« Mets la Hydor en vague à 70 pour cent. »* Cora vous dit ce qu’elle va changer et attend votre oui. Si l’aquarium a plusieurs pompes Hydor, elle demande laquelle. Cora dit que la commande a été envoyée, car la pompe ne peut pas confirmer qu’elle fonctionne. La voix et les automatisations ne peuvent pas modifier un programme. Plus de détails dans [Interroger Cora](/help/mobile-assistant). Cora peut aussi éteindre la pompe pendant 1 à 120 minutes et la rallumer toute seule.

## Ce qui fonctionne loin de chez vous {#away-from-home}

Tout ce qui est sur la page fonctionne de partout, car chaque commande passe par le Cora Max chez vous. Ce Cora Max doit être allumé, en ligne et sur le même Wi-Fi que la pompe. Une commande que le Cora Max n’a pas prise en charge dans les 45 secondes est abandonnée. Rien n’est envoyé en retard, réessayez donc.

## Alertes {#alerts}

Le Cora Max vérifie chaque pompe toutes les 30 minutes par défaut, comme une pompe Jecod ; vous pouvez le changer pour chaque pompe dans **Vérification de la connexion** (5 ou 15 minutes, 30 minutes, 1, 3 ou 6 heures, ou Désactivé). Le Cora Max vérifie aussi la pompe une fois quand vous ouvrez sa page, et le bouton d’actualisation la vérifie tout de suite. Une pompe qui manque une vérification est simplement revérifiée à son intervalle suivant. Après trois vérifications manquées (90 minutes par défaut), la page affiche la pompe comme **Hors ligne** et vous recevez *ne remonte plus de mesures*, puis *remonte de nouveau des mesures* quand elle revient. Une pompe qui n’a jamais répondu ne déclenche rien. Plus de détails dans [Alertes et seuils](/help/mobile-alerts#stopped-reporting).

## Dans le Journal d’activité {#activity}

Les commandes Hydor apparaissent dans le Journal d’activité, sur le téléphone et sur Cora Max, sous forme de lignes **Pompe de brassage** : par exemple *Éteint*, *Réglé sur Doux 35-45%*, *Programme lancé*, *Programme modifié*, *Mis en pause pour le nourrissage (10 min)*, *Nourrissage terminé*. Chaque ligne indique aussi ce qui l’a demandée.

## Dépannage {#troubleshooting}

- *Cora Max n’a pas répondu. Vérifiez qu’il est allumé et en ligne.* Le Cora Max de l’aquarium n’a pas pris la commande en charge. Vérifiez qu’il est allumé et connecté.
- *La pompe n’a pas répondu. Vérifiez qu’elle est connectée au Wi-Fi.* La commande a atteint le Cora Max, mais la pompe n’a pas réagi. Vérifiez que la pompe est alimentée et sur le même Wi-Fi que le Cora Max.
- *Cora n’a pas pu envoyer ceci à la pompe.* Réessayez. Si cela continue, vérifiez la pompe dans l’application Hydor.
- *Hydor n’a pas accepté cet e-mail et ce mot de passe.* Utilisez l’identifiant de l’application Hydor, ou saisissez l’adresse manuellement.
- *Cette pompe est déjà associée à un aquarium.* Retirez-la d’abord de l’autre aquarium.
- La pompe ne fait pas ce que Cora affiche. Quelqu’un a peut-être enregistré un programme dans l’application Hydor, ce qui remplace celui de Cora. Choisissez de nouveau **Programme** ou un réglage dans Cora pour l’envoyer.

La même pompe sur l’écran mural est décrite dans [Contrôler l’équipement depuis Cora Max](/help/max-device-control#hydor).
