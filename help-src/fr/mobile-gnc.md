---
title: Lampes GNC
description: Ajoutez une lampe GNC (BluRay X) à Cora, suivez puissance, températures et programme, lancez un orage ou réglez les couleurs, aussi par automatisation et à la voix.
section: Cora Mobile
reviewed: 2026-12-22
order: 19
group: Equipment
twin: max-device-control
---

Cette page explique comment ajouter une lampe GNC à Cora (le modèle est la **BluRay X**), voir ce qu’elle fait, et lancer un orage ou régler les couleurs à la main. Commencez par **Appareils → Ajouter un appareil → GNC**.

## Ce qu’il vous faut {#what-you-need}

- Un Cora Max à l’aquarium, près de la lampe. Le Cora Max lit la lampe en Bluetooth et lui envoie vos commandes. Sans lui, la ligne **GNC** affiche **Nécessite Cora Max** et reste grisée.
- Votre téléphone près de la lampe pendant l’ajout, avec le Bluetooth activé et l’autorisation Bluetooth pour Cora. Votre téléphone fait la première recherche.
- Pour voir et modifier le programme de la lampe et la liste de ses programmes, votre compte GNC (celui que vous utilisez dans l’application GNC Neeos). Cette partie est facultative.

## Ajouter une lampe {#adding-a-light}

1. Allez dans **Appareils → Ajouter un appareil → GNC**.
2. Votre téléphone recherche les lampes à proximité en Bluetooth, comme pour une Radion. Chaque lampe trouvée affiche son nom et la puissance de son signal. Si rien n’apparaît, vous voyez *Aucune lampe GNC trouvée. Rapprochez-vous et relancez la recherche.* Touchez **Nouvelle recherche**.
3. Choisissez votre lampe et touchez **Lier à…**, puis choisissez l’aquarium dans la feuille qui s’ouvre.
4. Vient ensuite l’étape du compte GNC. Si vous avez déjà associé un compte, vous pouvez toucher **Utiliser** suivi de son e-mail, ou **Se connecter avec un autre compte GNC**. Ou touchez **Continuer sans compte GNC** : vous n’utilisez alors que le Bluetooth, et la lampe fonctionne quand même via Cora Max.
5. Donnez-lui un nom dans **Nommer cette lampe** (le nom est facultatif) et touchez **Ajouter**.

Une lampe appartient à un seul aquarium. L’ajouter à un autre aquarium la retire du premier. L’ajout n’écrit rien sur la lampe.

Avant d’enregistrer la lampe, Cora peut vérifier à quel point le Bluetooth du Cora Max est occupé. Voir [Capacité Bluetooth](/help/mobile-devices#bluetooth-capacity).

## Associer votre compte GNC {#linking-your-gnc-account}

Associer votre compte GNC permet à Cora d’afficher le programme de la lampe et son nom, même sans Cora Max à proximité. Vous le faites à l’étape du compte lors de l’ajout d’une lampe, ou plus tard avec **Associer le compte GNC** sur la page de la lampe.

1. Connectez-vous avec l’e-mail et le mot de passe que vous utilisez dans l’application GNC Neeos, puis touchez **Connecter**.
2. Sous *Choisissez l’aquarium de chaque lampe.*, choisissez un **Aquarium** pour chaque lampe du compte.
3. Décidez pour **Rester connecté**. C’est activé au départ. Activé, Cora conserve votre mot de passe GNC, chiffré, et se reconnecte toute seule. Désactivé, Cora ne conserve qu’une connexion temporaire et vous envoie une notification quand vous devez vous reconnecter.
4. Touchez **Associer à Cora**.

Cora vérifie votre compte GNC toutes les 15 minutes. Si GNC n’accepte plus la connexion, vous recevez une notification **Reconnecter GNC**, et la section **Compte GNC** de la lampe indique **Connexion requise**. Touchez **Reconnecter** pour vous reconnecter.

**Dissocier le compte** sur la page de la lampe arrête la lecture du programme de cette lampe chez GNC et oublie la connexion enregistrée pour elle.

## La page de la lampe {#the-lights-page}

Ouvrez la lampe depuis l’onglet **Appareils**, ou touchez sa tuile sur le tableau de bord (voir [Sur le tableau de bord](#on-the-dashboard)). De haut en bas, la page affiche :

- **État** : le modèle, le micrologiciel et le moment où Cora a eu des nouvelles de la lampe pour la dernière fois.
- **Commandes** : **Orage** et **Couleurs** (ci-dessous). Elles n’apparaissent que lorsqu’un Cora Max lit la lampe.
- **Programme** : le programme que la lampe exécute et un graphique de sa journée, avec **Modifier le programme** et **Programmes** à côté (voir [Programmes](#programs)). Sans compte GNC associé, il indique *Associez votre compte GNC pour modifier les programmes.* et affiche **Associer le compte GNC**.
- **Puissance lumineuse actuelle** : ce que fait chacun des sept canaux en ce moment, et la puissance estimée de la lampe en watts, calculée à partir de ses 140 W nominaux. GNC n’affiche pas de valeur PAR.
- **Température** : **LED 1**, **LED 2** et **Contrôleur**, avec un avertissement quand la lampe chauffe.
- **Effets** : **Probabilité de nuages**, **La lune suit la phase lunaire**, la **Lune** du jour et, quand il est actif, le **Mode manuel**.
- **Connexion** : l’état du **Wi-Fi** et du **Cloud GNC** de la lampe et sa **Dernière activité**.
- **Compte GNC** : **Associé**, **Connexion requise**, **Mise à jour requise** ou **Non associé**.
- **Retirer l’appareil**, dans le menu à trois points de la page. C’est le seul endroit où retirer une lampe, pour le téléphone comme pour Cora Max : le Cora Max cesse de la lire, l’historique est conservé.

## Sur le tableau de bord {#on-the-dashboard}

Une lampe GNC peut figurer sur le tableau de bord du téléphone sous forme de tuile. Dans l’éditeur de tableau de bord, touchez **Ajouter une tuile**, choisissez **Éclairage** (*Toute lampe de cet aquarium*), puis la lampe par son nom. Toucher la tuile ouvre la page de la lampe GNC. Plus de détails dans [Référence des widgets](/help/mobile-widgets). Avec au moins deux lampes GNC dans l’aquarium, l’éditeur propose aussi une tuile **Toutes les lampes GNC** qui ouvre la page **Toutes les lampes GNC** (voir [Toutes les lampes GNC](#all-gnc-lights)).

## Toutes les lampes GNC {#all-gnc-lights}

Quand l’aquarium compte plusieurs lampes GNC, touchez la ligne de groupe **GNC** dans **Appareils**, ou la tuile **Toutes les lampes GNC** du tableau de bord, pour ouvrir la page **Toutes les lampes GNC**. Elle propose les mêmes actions que la page d’une seule lampe. En haut, la puce **Tout l’aquarium** et une puce par lampe permettent d’agir sur toutes les lampes ensemble ou sur une seule. Avec **Tout l’aquarium** sélectionné, l’anneau **Luminosité**, **Modifier le programme** et **Utiliser ce programme** s’appliquent à chaque lampe sélectionnée, car les lampes d’un même aquarium GNC partagent un programme.

## Luminosité et modes {#brightness-and-modes}

**Luminosité** est un anneau sur la page de la lampe, comme l’anneau d’intensité d’une Radion. Il correspond au canal le plus lumineux du programme, comme sur une lampe ATI : l’anneau met tout le programme à l’échelle pour que son canal le plus lumineux atteigne la valeur choisie. **100 %** correspond à votre programme tel quel. Faites-le glisser et la lampe suit tout de suite, par le Cora Max à côté. Un instant après que vous avez lâché, Cora écrit le programme mis à l’échelle dans votre compte GNC, et la lampe l’exécute ensuite. Cora affiche *Luminosité réglée à 60 %* et propose **Annuler**. Votre compte GNC doit être lié. Sans lui, l’anneau vous le dit. Avec **Tout l’aquarium** sélectionné, il s’applique à chaque lampe sélectionnée.

L’**Historique de luminosité** des **Paramètres de la lampe** (**Paramètres** dans le menu à trois points) liste chaque changement. **Restaurer** remet la lampe comme elle était à ce moment-là. Avant chaque changement de programme, Cora garde aussi une copie du programme précédent. Vous la trouvez sous **Avant chaque modification** dans **Programmes** ; touchez **Restaurer** pour y revenir.

**Tamisé**, **Photo** et **Poissons** sont des modes. Choisissez-en un et sa durée (1, 5, 15, 30 ou 60 minutes). La lampe reprend ensuite son programme, environ 5 secondes après **Arrêter Tamisé** (ou Photo, ou Poissons) si vous l’arrêtez plus tôt. Dans **Paramètres de la lampe → Modes**, **Niveau Tamisé** règle de combien la lampe baisse. Photo et Poissons règlent chacun une part de chaque couleur. **Enregistrer** garde vos valeurs et **Valeurs par défaut** remet les valeurs standard. Les réglages de **Tamisé**, **Photo** et **Poissons** sont partagés par toutes les lampes GNC de l’aquarium.

La luminosité et les modes attendent pendant qu’un orage ou un autre mode tourne : *Attendez la fin de l'orage ou du mode*.

## Orage et Couleurs {#storm-and-colours}

Ces commandes sont sur Cora Max et sur votre téléphone. Depuis votre téléphone, elles vont au Cora Max placé à côté de la lampe, elles fonctionnent donc aussi loin de chez vous, tant que ce Cora Max est allumé et en ligne.

**Orage** demande *Combien de temps doit durer l’orage ?* Choisissez 1, 5, 15, 30 ou 60 minutes. Pendant qu’il dure, la page indique quand il se termine. Juste après le lancement, le bouton compte à rebours **Arrêt dans 10 s**, puis devient **Arrêter l’orage**. Après un arrêt, la lampe reprend son programme en une dizaine de secondes.

**Couleurs** ouvre sept barres : UV 405, UV 420, Blue, White, Red, Moon W et Moon B. Faites glisser une barre et la lampe suit. Les couleurs manuelles durent jusqu’à 30 minutes, avec un compte à rebours (*Retour au programme dans 29:41*). Touchez **Retour au programme** pour arrêter plus tôt. Fermer la feuille ou quitter Cora Mobile y met aussi fin. Vous ne pouvez pas régler les couleurs pendant un orage : Couleurs se rouvre quand l’orage se termine.

Si une commande ne peut pas passer, Cora dit pourquoi, par exemple *Un Cora Max proche de cette lampe GNC doit être en ligne pour envoyer ceci.* ou *Cora Max n’a pas pu joindre la lampe GNC en Bluetooth. Réessayez.*

## Programmes {#programs}

Avec votre compte GNC associé, vous lisez et modifiez les programmes de la lampe depuis la partie **Programme** de sa page. Sans compte associé, touchez d’abord **Associer le compte GNC** (*Associez votre compte GNC pour modifier les programmes.*). La lampe prend une modification en compte d’ici quelques minutes (*Enregistré. La lampe le prendra en compte d’ici quelques minutes.*).

- **Modifier le programme** ouvre l’éditeur du programme que la lampe exécute en ce moment. Modifiez les points sur le graphique, puis touchez **Enregistrer le programme**. Un modèle GNC n’est jamais modifié : l’enregistrement crée votre propre copie (« (Cora) » est ajouté à son nom) et la donne à la lampe.
- **Programmes** ouvre la liste des programmes de votre compte GNC. Celui que la lampe exécute est marqué **En cours**, les modèles propres à GNC sont marqués **Modèle GNC**, et chaque ligne montre sa description et son nombre de points. Touchez une ligne pour **Utiliser ce programme**, **Modifier le programme**, **Dupliquer** ou **Supprimer le programme**. Un modèle ne peut qu’être dupliqué (*Dupliquez-le, puis modifiez la copie.*), et le programme en cours ne peut pas être supprimé tant que vous n’en utilisez pas un autre. **Supprimer le programme** demande une confirmation, et **Dupliquer** demande un nom et une description facultative pour la copie.
- **Nouveau programme**, le bouton en bas de la liste, démarre un nouveau programme dans l’éditeur.
- Le menu en haut à droite contient **Rétablir le programme GNC par défaut**, qui remet le programme de la lampe aux paramètres d’usine de GNC après votre confirmation.

En bas de l’éditeur, **Paramètres du programme** contient : **Nom du programme** (1 à 60 caractères), **Description (facultative)** (jusqu’à 1000 caractères), **Probabilité de nuages**, **Lumière lunaire** (avec **Lune bleue** et **Lune blanche**) et **La lune suit la phase lunaire**, qui demande que la lumière lunaire soit allumée. Un programme compte de 3 à 48 points. L’éditeur a le même anneau **Luminosité** que celui de la Radion (voir [EcoTech](/help/mobile-ecotech#radion)). Si GNC n’accepte pas une modification, Cora vous le dit et rien n’est changé. L’éditeur propose aussi **Décaler**, **Fin** et **Charger depuis une autre lampe** (voir [Outils de l’éditeur de programme](/help/mobile-straton#editor-tools)).

## Carte de lumière et groupes de lampes {#light-map-and-groups}

**Carte de lumière** (un cube) sur la page de la lampe ouvre la carte de tout l’aquarium. Sur la carte, le PAR est une estimation à partir du programme de la lampe, comme pour les autres marques. Une lampe GNC peut aussi faire partie d’un groupe de lampes, avec d’autres lampes GNC ou avec des lampes d’autres marques. Voir [Groupes de lampes, carte de lumière et disposition](/help/mobile-lights).

## Alertes {#alerts}

- L’**Alerte de surchauffe**, un interrupteur sur la page de la lampe, est activée au départ. Elle vous prévient quand la lampe signale une surchauffe ou atteint 60 °C, puis de nouveau quand tout va bien. La page elle-même affiche un avertissement à partir de 57 °C et un avertissement critique à partir de 60 °C.
- Une lampe apparaît en ligne tant que Cora a eu de ses nouvelles dans le délai le plus long entre 60 minutes et trois intervalles de lecture (environ 90 minutes à l’intervalle habituel de 30 minutes). Si elle reste silencieuse plus longtemps, vous recevez une alerte *ne remonte plus de mesures*. Une lampe compte comme joignable si le Cora Max ou votre compte GNC associé a eu de ses nouvelles. Vérifiez son alimentation, la portée Bluetooth et que le Cora Max est allumé. Plus de détails dans [Alertes et seuils](/help/mobile-alerts#stopped-reporting).

L’interrupteur **La lampe ne répond plus** sur la page de la lampe est activé au départ. Désactivez-le et Cora n’envoie plus l’alerte *ne remonte plus de mesures* pour cette lampe, et efface celle qui est ouverte. **Modifier les effets** sous **Effets** ouvre les réglages du programme, comme la lumière lunaire et le suivi de la phase lunaire.

## Automatisations, voix et Journal d’activité {#automations-voice-activity}

- **Automatisations.** Sur votre téléphone, l’action **Contrôler un appareil EcoTech, GNC ou ATI** liste vos lampes GNC. Une lampe GNC a deux étapes : **Lancer un orage** (avec **Durée de l’orage**, de 1 à 60 minutes) et **Arrêter l’orage**. Les scènes Cora Max ont les deux mêmes étapes sous **Contrôler une lampe GNC**. Voir [Automatisations](/help/mobile-automation).
- **Voix.** Demandez à Cora Assistant ou à Cora Max : *« Lance un orage sur la lampe du récif pendant 10 minutes. »* ou *« Arrête l’orage. »* Cora demande votre accord avant de le faire. Cela demande Cora Max 0.28.192 ou plus récent, ou un Cora Mobile récent. Les couleurs et les programmes ne se règlent pas à la voix.
- **Journal d’activité.** Les lancements et arrêts d’orage et les couleurs manuelles apparaissent dans le [Journal d’activité](/help/mobile-activity), sur le téléphone et sur Cora Max.
- **Autres règles.** Le problème d’appareil **Éclairage GNC trop chaud** peut déclencher une règle. La façon dont l’onglet Appareils juge une lampe devenue silencieuse est décrite dans [Appareils Bluetooth](/help/mobile-devices#devices-bluetooth).

## Ce qui fonctionne loin de chez vous {#away-from-home}

- Avec votre compte GNC associé : le programme, son nom, si GNC voit la lampe, les alertes de température et la modification des programmes.
- Avec un Cora Max en ligne à côté de la lampe : **Orage**, **Couleurs**, et les orages lancés par une automatisation ou à la voix.
- En lecture seule, toujours : la puissance actuelle, les effets et l’état du Wi-Fi.

Changer le Wi-Fi de la lampe depuis Cora Mobile n’est pas possible, il n’y a donc pas de bouton pour cela. Utilisez l’application GNC Neeos. Cora Max affiche **Changer de Wi-Fi** dans les paramètres de la lampe, mais c’est désactivé tant que ce n’a pas été testé.

## Dépannage {#troubleshooting}

- **Aucune lampe trouvée.** Rapprochez-vous de la lampe, vérifiez que le Bluetooth est activé et que Cora a l’autorisation, puis touchez **Nouvelle recherche**.
- **Pas d’Orage ni de Couleurs sur la page.** Aucun Cora Max ne lit encore la lampe. Rapprochez un Cora Max de la lampe et vérifiez qu’il est allumé.
- *Aucun Cora Max ne lit encore cette lampe GNC. Placez un Cora Max à proximité, puis réessayez. Rien n’a été envoyé.* Même solution.
- *Trop de changements en peu de temps, celui-ci n’a donc pas été envoyé. Réessayez dans un instant.* Attendez un moment et réessayez.
- *GNC n’a pas accepté cet e-mail et ce mot de passe.* Utilisez l’identifiant de l’application GNC Neeos. Si la page indique *Activez votre compte GNC dans l’application Neeos, puis reconnectez-vous.*, faites-le d’abord.

La même lampe sur l’écran mural est décrite dans [Contrôler l’équipement depuis Cora Max](/help/max-device-control#gnc).
