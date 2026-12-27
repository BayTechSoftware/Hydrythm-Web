---
title: Connecter votre équipement
description: Comment connecter à Cora un Neptune Apex, un Red Sea ReefBeat, un Jecod ou un AquaWiz, l’utiliser sans Cora Max et réparer une connexion qui s’arrête.
section: Cora Mobile
reviewed: 2026-12-22
order: 12
group: Equipment
---

Cette page montre comment connecter chaque marque d’équipement à Cora et ce dont chaque connexion a besoin. Toutes commencent de la même façon : **Appareils → Ajouter un appareil**, puis choisissez **Produits Cora** ou **Autres marques**, et ensuite la marque.

![La liste des marques dans Ajouter un appareil](img/mobile-add-device-brands.webp "La liste des marques.")


| Marque | Ouvre | Sans Cora Max |
|---|---|---|
| Cora | Une recherche de nouveau Cora Max, en Wi-Fi ou en Bluetooth | |
| Neptune Apex | Une recherche sur le réseau ou son adresse IP, puis les aquariums qu’il dessert | Local uniquement |
| Red Sea | Une recherche sur votre réseau, puis l’aquarium de chaque appareil | Local uniquement |
| Jecod / Jebao | Une recherche sur votre réseau, ou en Bluetooth | Local uniquement |
| AquaWiz | Vos identifiants AquaWiz | Fonctionne |
| EcoTech | Une recherche Bluetooth de lampes Radion et doseurs Versa. Voir [Lampes et doseurs EcoTech](/help/mobile-ecotech) | **Nécessite Cora Max** |
| GNC | Une recherche Bluetooth de la lampe, puis le choix d’un compte GNC (facultatif). Voir [Lampes GNC](/help/mobile-gnc) | **Nécessite Cora Max** |
| ATI | Une recherche Bluetooth de la lampe, application Reef Pilot fermée. Voir [Lampes ATI Straton X](/help/mobile-straton) | **Nécessite Cora Max** |
| Inkbird | Une recherche Bluetooth de votre moniteur d’air ambiant | **Nécessite Cora Max** |
| Hydor | Votre identifiant Hydor ou l’adresse de la pompe, puis une recherche par le Cora Max sur son Wi-Fi. Voir [Pompes Hydor Koralia Wi-Fi](/help/mobile-hydor) | **Nécessite Cora Max** |
| Caméra | Wyze, Tapo, Sonoff ou une autre caméra RTSP. Voir [Caméras et surveillance de l’écumeur](/help/mobile-cameras) | **Nécessite Cora Max** |

## Sans Cora Max : local uniquement {#local-only}

Les équipements Neptune Apex, Red Sea et Jecod sont sur votre réseau domestique (ou en Bluetooth). Si vous n’avez pas de Cora Max (ou aucun sur l’aquarium auquel vous ajoutez l’équipement), l’écran d’ajout de ces marques indique *Sans Cora Max, cette intégration fonctionne uniquement en local dans l'application Mobile.* Cela veut dire :

- Votre téléphone lit et commande l’équipement tant que Cora Mobile est ouvert sur le même réseau, ou à portée Bluetooth.
- Loin de chez vous, vous voyez les dernières mesures enregistrées par votre téléphone, et vous ne pouvez pas le commander.

Un Cora Max à l’aquarium lit cet équipement jour et nuit et transmet vos commandes quand vous êtes absent. AquaWiz est joint par le service du fabricant, il fonctionne donc de partout sans Cora Max. Les lignes marquées **Nécessite Cora Max** sont grisées tant que l’aquarium n’en a pas. Plus de détails dans [Plus d’un appareil Cora](/help/mobile-multi-device).

## Neptune Apex {#neptune-apex}

Cora lit votre Apex sur votre réseau local, y compris les sondes, les prises et les modules d’extension que vous avez installés.

1. Allez dans **Appareils → Ajouter un appareil → Neptune Apex**.
2. Touchez **Rechercher un APEX sur le réseau** et choisissez votre Apex, ou tapez son adresse sous **Ou saisissez l’IP manuellement :**.
3. Remplissez **Connexion Apex (seulement si vous en avez défini une sur l’Apex) :**. Laissez le mot de passe vide si vous n’en avez pas défini.
4. Touchez **Charger les mesures depuis l’APEX** et cochez celles que vous voulez sous **Mesures à suivre**.
5. Réglez la **Fréquence d’interrogation**. Ne la laissez pas désactivée : sans interrogation, rien ne lit l’Apex et ses mesures deviennent périmées.
6. Touchez **Continuer**. Cora teste d’abord les identifiants. Si l’Apex répond et les refuse, un message indique **L’Apex a refusé cet identifiant** : touchez **Annuler** pour corriger le nom d’utilisateur ou le mot de passe, ou **Enregistrer quand même** pour continuer. Si Cora ne peut pas joindre l’Apex (par exemple parce que vous n’êtes pas chez vous), elle saute le test. Cochez ensuite chaque aquarium sous **Quels aquariums cet Apex dessert-il ?**, puis touchez **Enregistrer**. Un Apex peut desservir plusieurs aquariums.

Si la recherche ne trouve rien, vérifiez que votre téléphone est sur le même Wi-Fi que l’Apex, ou saisissez vous-même l’adresse IP.

Si la page web de votre Apex utilise un autre port que 80 (**Network Setup** sur l’Apex, **HTTP Port**), la recherche essaie aussi les ports 81, 8080, 8000, 8081 et 88, et Cora garde le port avec l’adresse. Pour la saisir vous-même, ajoutez le port après deux-points, par exemple `192.168.1.50:81`.

Une fois connecté, chaque sonde que signale votre Apex devient une source que vous pouvez mettre sur un tableau de bord. Les prises apparaissent comme des commandes, et chaque module d’extension installé a sa propre tuile d’appareil. Votre propre programmation Apex continue de tourner exactement comme vous l’avez configurée. Ce que vous pouvez commander est dans [Contrôler votre équipement](/help/mobile-device-control#neptune-apex).

## Red Sea ReefBeat {#red-sea-reefbeat}

Cora communique avec l’équipement ReefBeat sur votre réseau local. Il prend en charge **ReefDose**, **ReefATO+**, **ReefMat** et **ReefRun**.

1. Configurez d’abord l’appareil dans l’application ReefBeat de Red Sea, et vérifiez qu’il est sur le même réseau que votre téléphone.
2. Allez dans **Appareils → Ajouter un appareil → Red Sea**. Cora recherche sur votre réseau.
3. Choisissez l’aquarium auquel appartient chaque appareil.

Un appareil Red Sea dessert un seul aquarium. En choisir un autre l’y déplace.

Chaque appareil a sa propre page, et ses mesures deviennent des sources. ReefDose signale ses têtes et ses réservoirs, ReefATO+ son réservoir et ses remplissages, ReefMat les jours qui lui restent, et ReefRun l’état de ses pompes. Ce que chaque page vous permet de faire est dans [Contrôler votre équipement](/help/mobile-device-control#red-sea).


## Multiprises Meross {#meross}

Cora peut commuter les prises d’une multiprise Meross via votre Cora Max. Configurez d’abord la multiprise dans l’app Meross, puis allez dans **Appareils → Ajouter un appareil → Autres marques → Meross** et connectez-vous avec votre compte Meross. Voir [Multiprises Meross](/help/mobile-meross). Cora n’est pas affiliée à Meross.


## Jecod / Jebao {#jecod}

Cora se connecte aux pompes Jecod et peut les lire et les commander. Ajoutez-en une depuis **Appareils → Ajouter un appareil → Jecod**. Une pompe Jecod rejoint Cora de l’une de deux façons, et cela décide de ce que vous pouvez en faire.

![L’écran d’ajout d’une pompe dans Cora Mobile, sans pompe trouvée pour l’instant](img/mobile-connections.webp "Aucune pompe vue pour l’instant : la recherche explique ce dont elle a besoin et pourquoi une pompe peut manquer un passage.")

**Par votre réseau.** La recherche trouve les pompes qui s’annoncent, vous n’avez donc pas à taper d’adresse. Vous pouvez lire et piloter une pompe réseau tant qu’elle est alimentée et joignable. Cela veut dire que votre téléphone est sur le même réseau, ou qu’un Cora Max sur ce réseau transmet vos commandes. Si vous êtes loin de chez vous et qu’il n’y a pas de Cora Max sur place, vous voyez une pompe réseau mais vous ne pouvez pas la commander.

:::note Une pompe manque souvent la première recherche
Les pompes répondent à une recherche et manquent la suivante. Si la vôtre n’est pas listée, relancez la recherche avant de conclure qu’elle est injoignable.
:::

Si une recherche ne trouve rien, le résultat montre les adresses vérifiées en Wi-Fi. Si l’application Jebao affiche une autre adresse pour votre pompe, votre téléphone est sur un autre réseau. Un réseau invité ou IoT, ou une bande 5 GHz uniquement, ne voit pas ces pompes. Sur iPhone, Cora a aussi besoin de l’accès au réseau local pour voir les pompes sur votre Wi-Fi. Sans lui, la liste reste vide et aucune erreur n’apparaît : le résultat l’explique donc et propose **Ouvrir les Paramètres** pour le réactiver. Vous pouvez aussi y accéder à tout moment depuis **Paramètres → Accès aux appareils**, décrit dans [Paramètres](/help/mobile-settings).

**En Bluetooth.** Certaines pompes ne sont joignables que depuis un téléphone qui se trouve près d’elles. La page de la pompe l’indique, et affiche les derniers réglages lus et leur ancienneté. Cora a besoin de l’autorisation Bluetooth pour cela. Accordez-la avant d’ajouter une pompe Bluetooth, sinon Cora ne peut pas du tout trouver la pompe.

:::warning Vous devez être près d’une pompe Bluetooth
Sa page affiche les derniers réglages lus par Cora et il y a combien de temps. Changer quoi que ce soit, même lancer une pause nourrissage, demande que la pompe soit à portée. Placez-vous près d’elle et rouvrez la page.
:::

Avec l’une ou l’autre connexion, vous avez l’état en direct, le mode et l’intensité, une pause nourrissage et un programme journalier. Une pause nourrissage lancée depuis votre téléphone demande, sur certaines pompes, que la page de la pompe reste ouverte. Les détails sont dans [Contrôler votre équipement](/help/mobile-device-control#jecod), et [Programmer l’équipement](/help/mobile-schedules) explique le programme journalier.

## AquaWiz KH Controller {#aquawiz-kh-controller}

Cora lit l’alcalinité d’un contrôleur KH AquaWiz par le cloud d’AquaWiz : cela fonctionne donc loin de chez vous et ne nécessite pas de Cora Max. Un Cora Max ajoute des mesures toutes les heures : voir [Comment Cora lit votre AquaWiz](#how-cora-reads-aquawiz).

1. Allez dans **Appareils → Ajouter un appareil → AquaWiz**.
2. Connectez-vous avec le compte AquaWiz que vous utilisez dans l’application AquaWiz et touchez **Connecter**.
3. Choisissez l’aquarium, vérifiez **Lire aussi son pH** (il est activé au départ pour un appareil qui signale le pH), et touchez **Lier à Cora**.

Vous vous connectez une seule fois, pour que Cora trouve vos contrôleurs. Ensuite, Cora ne conserve que votre nom d’utilisateur AquaWiz : ni mot de passe, ni jeton de connexion. Il n’y a rien à renouveler, donc Cora ne vous demande jamais de vous reconnecter, et il n’y a plus d’interrupteur **Rester connecté automatiquement**. Si AquaWiz signale plus tard que ce nom d’utilisateur ne possède plus le contrôleur, sa carte passe à l’orange et vous invite à le lier à nouveau : ouvrez **Ajouter AquaWiz** et connectez-vous une fois de plus.

Vous obtenez l’alcalinité comme source, et aussi le pH si votre appareil le signale et que **Lire aussi son pH** est activé. Votre première mesure arrive dès que vous liez l’appareil, avec les 6 dernières heures d’historique. Ensuite, le service Cora d’AquaWiz envoie une mesure toutes les 12 heures, c’est la limite d’AquaWiz : une mesure venue de là peut avoir jusqu’à une demi-journée. Un Cora Max à l’aquarium peut aussi lire lui-même le contrôleur toutes les heures quand il peut l’atteindre. Ouvrez la page de l’appareil pour voir quand chaque mesure a été prise et d’où elle vient, et touchez **Lire maintenant** pour en avoir une fraîche (au plus une fois toutes les 15 minutes). Ce qu’affiche la carte AquaWiz, et ses alertes, sont dans [Contrôler votre équipement](/help/mobile-device-control#aquawiz).

Pour déplacer le contrôleur vers un autre aquarium, ouvrez sa page dans **Appareils** touchez **Paramètres** dans le menu à trois points, puis **Modifier** sous **Aquariums**. Vous n’avez pas à vous reconnecter à AquaWiz.

:::note Cora ne conserve que votre nom d’utilisateur
Cora utilise votre mot de passe une seule fois, pendant la liaison, et ne le stocke pas. Changer votre mot de passe AquaWiz ne déconnecte pas Cora. Dissocier l’appareil arrête la lecture du contrôleur et Cora oublie votre nom d’utilisateur ; cela ne vous déconnecte pas de l’application AquaWiz. Vos mesures existantes sont conservées.
:::

### Comment Cora lit votre AquaWiz {#how-cora-reads-aquawiz}

Cora joint un AquaWiz par jusqu’à trois voies, qui se complètent.

| Voie | Ce qu’elle apporte à Cora | Fréquence |
| --- | --- | --- |
| Votre connexion AquaWiz | Utilisée une seule fois, à la liaison, pour trouver vos contrôleurs. Ensuite, Cora ne garde que votre nom d’utilisateur. | Une fois |
| Le service Cora d’AquaWiz | La dernière mesure de KH et de pH, les 6 dernières heures d’historique et les réglages du contrôleur (KH cible, intensité de dosage, produit restant, état de la pompe et de la sonde pH, firmware). | À l’association, puis toutes les 12 heures (limite d’AquaWiz), et quand vous ouvrez la page de l’appareil ou touchez **Lire maintenant** (au plus toutes les 15 minutes) |
| Un Cora Max à l’aquarium | Lit directement le contrôleur sur son propre Wi-Fi et ajoute les alertes de niveau de la boîte à eau. | Toutes les heures |

Sans Cora Max, les mesures arrivent toutes les 12 heures, c’est la limite d’AquaWiz : une mesure peut donc avoir jusqu’à une demi-journée. **Envie de mesures toutes les heures ? Ajoutez un Cora Max à votre aquarium.** [Découvrir Cora Max](https://coraiq.tech/fr/#max) et [le configurer](/help/max-setup). Elle demande le contrôleur à portée du Wi-Fi de Cora Max et un firmware de contrôleur avec accès local. Les détails sont dans [Lecture toutes les heures par Cora Max](/help/max-device-control#aquawiz-hourly).

La carte de l’appareil indique d’où vient chaque mesure : **Toutes les heures depuis votre Cora Max** ou **Depuis le cloud AquaWiz, toutes les 12 heures**.

Cora conserve tout l’historique horaire de votre contrôleur. À la liaison, elle reconstitue jusqu’à 30 jours en arrière, pour que vos graphiques ne démarrent pas vides.


## Moniteur d’air ambiant Inkbird {#inkbird-room-air-monitor}

Cora lit un moniteur d’air ambiant Inkbird IAM-T1 ou IAM-T2. Un Cora Max à l’aquarium le lit en Bluetooth, et Cora n’écrit jamais rien sur le moniteur. La ligne affiche **Nécessite Cora Max** tant que l’aquarium n’en a pas.

1. Allez dans **Appareils → Ajouter un appareil → Inkbird**. Cora recherche les moniteurs à proximité. Le Bluetooth doit être activé, avec l’autorisation pour Cora.
2. Choisissez le vôtre et touchez **Associer à un aquarium**. S’il n’apparaît pas, rapprochez-vous et touchez **Nouvelle recherche**.

La page du moniteur affiche sa dernière mesure. **Intervalle de mesure** règle la fréquence à laquelle un Cora Max le lit. Tant qu’aucun Cora Max ne l’a lu, la page indique **En attente de Cora Max**. S’il devient silencieux, il affiche **Ne répond pas** et Cora vous prévient. Les mesures de la pièce alimentent aussi [Reef Buddy](/help/mobile-reef-buddy). Pour arrêter, touchez **Retirer l’appareil** dans son menu à trois points. Cora Max arrête de le lire et l’historique reste.

## Saisie manuelle {#logging-by-hand}

Certains paramètres viennent d’un kit de test, pas d’un équipement. Pour saisir un résultat, touchez **Noter un test**, sous le nom de l’aquarium sur le tableau de bord.

Les mesures que vous notez à la main comptent autant que les autres. Elles s’affichent sur les widgets avec leur propre source et leur âge, et elles alimentent Reef Buddy. Cora compare aussi vos sondes avec elles quand il vous dit que deux sources ne sont pas d’accord.

## Si une connexion cesse de fonctionner {#if-a-connection-stops-working}

La ligne de l’appareil vous dit de quel genre de problème il s’agit. Cherchez-le dans le tableau de [Ajouter, modifier et retirer des appareils](/help/mobile-devices#health). Pour tout ce qu’il ne couvre pas, voir [Résolution de problèmes](/help/troubleshooting).
