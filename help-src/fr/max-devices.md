---
title: Appareils et état des appareils
description: Lisez la page Appareils, de la ligne de santé et des filtres aux sections et aux lignes, renommez un appareil, ajoutez de l’équipement et réparez un aquarium muet.
section: Cora Max
reviewed: 2026-12-22
order: 7
group: Equipment
twin: mobile-devices
---

**Paramètres → Appareils** sur Cora Max liste l’équipement qu’il voit et l’état de chaque appareil. L’icône des appareils dans la barre du haut ouvre la même liste, filtrée sur l’aquarium affiché.

## La liste des appareils {#the-device-list}

![La liste des appareils sur Cora Max, découpée en sections](img/max-devices.webp "La ligne de santé, les filtres Bac, Marque et Afficher, puis une carte repliée pour chaque type d’appareil.")

Cora Max voit le même équipement que votre téléphone, car tous deux lisent le même compte. La liste est découpée en sections selon ce que fait l’appareil, et chaque section démarre repliée.

### La ligne de santé {#devices-health-line}

Sous le titre, une ligne résume votre équipement : **18 appareils · Tout fonctionne** en vert, ou **18 appareils · 2 à vérifier** en orange. Elle devient rouge quand de l’eau ou une panne est en jeu. Touchez la partie qui parle de vérification et **Afficher** passe sur **À vérifier**. La ligne ne compte que les appareils, et ceux qui sont inactifs depuis un moment n’y figurent pas. Elle reste masquée pendant le chargement et quand vous n’avez aucun appareil.

### Filtres {#devices-filters}

Trois sélecteurs se trouvent sous la ligne de santé. Cora Max ne retient pas vos choix.

- **Bac** : **Tous les aquariums**, ou un aquarium. Il n’apparaît que si vous avez plusieurs aquariums.
- **Marque** : **Toutes les marques**, ou une marque. Tout ce que fabrique Cora compte pour une seule marque, **Cora**, qui figure en premier dans le menu, suivie des autres marques de A à Z. Il n’apparaît que si vous avez plusieurs marques.
- **Afficher** : **Tous** ou **À vérifier**.

### Sections {#devices-sections}

Une section n’apparaît que si vous avez un appareil de ce type. Elles se suivent toujours dans cet ordre :

| Section | Ce qu’elle contient |
|---|---|
| **Hubs et contrôleurs** | Cora Max et Neptune Apex |
| **Alimentation et prises** | Prises commandables |
| **Capteurs** | Sondes et capteurs qui donnent une mesure, comme la température, le pH, la salinité ou le TDS, plus les moniteurs d’air Inkbird |
| **Pompes et brassage** | Pompes de brassage et pompes de remontée, comme Jecod et ReefRun, plus les pompes Hydor |
| **Éclairage** | Chaque éclairage que Cora commande |
| **Dosage** | ReefDose, DŌS et distributeurs Jecod, plus les doseurs Versa |
| **Osmolateur (ATO)** | ReefATO+ |
| **Testeurs** | AquaWiz et Trident |
| **Caméras** | Vos caméras |

Chaque section est une carte avec une icône, son nom, un compteur, une note d’état à droite et une flèche. Touchez la carte pour l’ouvrir. Une carte repliée montre une ligne d’aperçu avec des noms d’appareils, les trois premiers puis **+5** pour le reste, par exemple *Pompe de remontée, Écumeur, Chauffage +5*.

Une section où de l’eau est détectée ou qui a une panne s’ouvre toute seule et reste ouverte jusqu’à ce que vous la refermiez. Avec **À vérifier**, toutes les sections qui ont un problème sont ouvertes.

La note d’état dit **Tout va bien** en vert quand au moins un appareil est connu pour fonctionner. Sinon elle liste les problèmes, le plus grave d’abord, deux au plus puis **+2** : **Eau détectée** ou **2 fuites**, **1 panne**, **3 hors ligne**, **1 batterie faible**. Un **1 inactif** estompé se trouve à côté.

Dans une section, un appareil avec de l’eau ou une panne passe en premier, puis ceux qui demandent votre attention, puis les autres de A à Z. Un appareil hors ligne depuis plus d’une semaine passe en dernier et est estompé.

### Une ligne d’appareil {#device-rows}

Une ligne montre l’icône de l’appareil avec une petite pastille d’état dans le coin : verte quand il répond, orange quand il demande votre attention, rouge quand il est hors ligne ou en alarme, grise quand Cora ne peut pas encore le savoir. Viennent ensuite son nom (sur deux lignes au plus), une ligne en mots simples, un badge d’aquarium si besoin et une flèche. Les lignes n’ont ni crayon ni interrupteur.

La ligne dit ce que l’appareil mesure ou ce qu’il fait, par exemple *Température 25,1 °C*, *Sec*, *Eau détectée*, *Batterie 15 %* ou *En ligne*. Les mesures sont en mots simples : **Temp. air**, **Température**, **Humidité**, **CO₂**, **TDS**, **pH**, **ORP**, **Salinité**, **Détecteur de fuite**. Les lignes n’affichent ni code de modèle ni numéro de série. Un appareil devenu silencieux indique **Vu il y a 3 h**, et au bout d’une semaine **Hors ligne depuis le 21 juil.**.


La section **Hubs et contrôleurs** liste toujours ce Cora Max sous le nom **Ce Cora Max**. Une ligne Neptune Apex n’apparaît que si vous en avez vraiment un.

### À quel aquarium appartient un appareil {#devices-tank-badge}

Avec **Tous les aquariums**, chaque appareil physique est listé une seule fois, même s’il sert plusieurs aquariums. Son badge les énumère : **RS**, puis **RS · WB100**, puis **RS +2** au-delà de deux. Deux appareils identiques sont numérotés dans tout le foyer, par exemple Cora Max 1 et Cora Max 2.

Un appareil qui n’appartient à aucun aquarium affiche **Aucun bac**. Il reste dans la liste sous chaque filtre d’aquarium, pour que vous puissiez le trouver et le lier.

### Appareils inactifs {#devices-inactive}

Un appareil hors ligne depuis plus de 7 jours est inactif. Il est estompé, passe en dernier dans sa section, indique **Hors ligne depuis le 21 juil.** et ne compte pas comme demandant votre attention. La section affiche à la place un **1 inactif** estompé. Un détecteur de fuite qui a signalé de l’eau ou une panne continue d’être compté.

### Ce qui demande votre attention {#devices-needs-attention}

Un appareil demande votre attention quand il signale une fuite ou une panne, quand il est hors ligne ou quand sa batterie est faible. Un appareil que Cora ne peut pas vérifier n’est jamais compté comme en bon état, ni comme un problème.

### Appareils Bluetooth {#devices-bluetooth}

Un Cora Max lit les appareils EcoTech, GNC, ATI Straton et Inkbird en Bluetooth selon un calendrier, ils ne sont donc pas jugés comme un appareil toujours connecté. Après deux lectures manquées plus 5 minutes (environ 65 minutes avec la lecture habituelle toutes les 30 minutes), la ligne passe à l’orange et indique **Pas de nouvelles depuis 1 h**. Elle n’est pas encore comptée comme demandant votre attention. Au bout de 6 heures, l’appareil est hors ligne : rouge, compté, avec **Hors ligne depuis 14:20** (aujourd’hui) ou **Hors ligne depuis le 21 juil.**. Un doseur Versa est plus strict. Il est en retard après une lecture manquée plus 5 minutes (environ 35 minutes) et hors ligne après 2 heures. Quand tous les Cora Max qui lisent l’appareil sont eux-mêmes hors ligne, la ligne est grise, indique **Inconnu, Cora Max est hors ligne** et n’est pas comptée. La ligne de ce Cora Max dit ce qui ne va pas.

### Ouvrir un appareil {#device-sheet}

Touchez une ligne pour ouvrir la fiche de l’appareil. Elle montre son état, l’aquarium ou les aquariums auxquels il appartient (ou **Lié à aucun aquarium**), ses propres commandes et **Renommer**. Un appareil que Cora Max ne joint que par une passerelle indique **via** et le nom de la passerelle. **Ouvrir** apparaît pour les appareils qui ont une page à eux. Ce que peut faire chaque page se trouve dans [Commander l’équipement depuis Cora Max](/help/max-device-control).

La fiche indique aussi si vous pouvez commander l’appareil à distance, par le Cora Max de l’aquarium : **Contrôle à distance : prêt**, ou **Contrôle à distance : indisponible** avec une raison. Les raisons sont *aucun appareil Cora de ce bac ne l’exécute en ce moment* et *l’appareil Cora qui l’exécute ne s’est pas manifesté depuis un moment*.

Si la liste indique **Chargement de certains appareils en cours : cette liste peut être incomplète.**, laissez-lui un moment.



### Renommer un appareil {#renaming-a-device}

Touchez la ligne de l’appareil, puis **Renommer** dans sa fiche, et saisissez le nouveau nom. La page d’un appareil a **Renommer** dans son menu à trois points, qui fait la même chose. Laissez le nom vide pour revenir au nom propre de l’appareil. Le nom est partagé avec votre téléphone, il y change donc aussi.

### Ajouter et retirer des appareils {#adding-and-removing-devices}

Vous ajoutez des appareils ici ou sur votre téléphone. C’est toujours sur le téléphone que vous déplacez ou dissociez un appareil déjà sur un aquarium, et que vous ajoutez les appareils pour lesquels cet écran vous renvoie au téléphone. Cora Max affiche et commande chaque appareil. **Ajouter un appareil**, en haut de cet écran, ouvre d’abord **Produits Cora**, et sa dernière tuile, **Autres marques**, liste toutes les autres marques. Chaque marque s’ajoute ici comme décrit ci-dessous. Pour les lampes ATI Straton X, touchez **ATI**, gardez la lampe à portée Bluetooth de ce Cora Max et fermez Reef Pilot, puis choisissez les lampes trouvées et l’aquarium. Cora Max les lit et les commande dès lors. Une lampe déjà liée à un aquarium se déplace depuis votre téléphone. Les lampes GNC fonctionnent de la même façon : touchez **GNC**, puis choisissez les lampes trouvées et l’aquarium. Si vous avez déjà associé un compte GNC, Cora Max le propose ensuite pour les nouvelles lampes, sans mot de passe. Pour associer un autre compte GNC, touchez **Se connecter à un autre compte GNC** et saisissez son e-mail et son mot de passe. **Continuer sans compte GNC** garde la lampe en Bluetooth uniquement. Les pompes Hydor Koralia Wi-Fi aussi : touchez **Hydor** et connectez-vous avec l’e-mail et le mot de passe de votre compte Hydor. Ce Cora Max lit vos pompes chez Hydor, n’utilise le mot de passe qu’une fois et ne garde rien, puis les cherche sur son Wi-Fi : une pompe qu’il ne voit pas affiche **Non vu sur le Wi-Fi**. Choisissez les pompes et l’aquarium. S’il manque une pompe, ouvrez l’application Hydor, touchez Sync dans son menu, puis réessayez. Un compte Hydor sans mot de passe, et une pompe déjà sur un aquarium, se gèrent depuis Cora Mobile sur votre téléphone. Cora n’est pas affilié à Hydor. Les contrôleurs KH AquaWiz s’ajoutent ici aussi : touchez **AquaWiz**, connectez-vous avec l’identifiant et le mot de passe de votre compte AquaWiz, puis choisissez les contrôleurs et l’aquarium. Cora n’utilise le mot de passe qu’une fois et ne garde que l’identifiant. Un contrôleur déjà sur un aquarium se déplace depuis votre téléphone. Cora n’est pas affilié à AquaWiz. Les moniteurs d’air Inkbird aussi : touchez **Inkbird**, puis choisissez les moniteurs trouvés et l’aquarium. Un moniteur qui indique **Rapprochez-le de ce Cora Max et relancez la recherche** n’a pas encore transmis son identifiant. Un moniteur déjà lié à un aquarium se déplace depuis votre téléphone. Les lampes EcoTech Radion et les doseuses Versa aussi : touchez **Mobius (EcoTech)**, puis choisissez les appareils trouvés, classés par réseau, et l’aquarium. Un appareil qui n’apparaît pas (certains ne s’annoncent jamais) s’ajoute depuis Cora Mobile sur votre téléphone, de même qu’un appareil déjà lié à un aquarium. Les pompes et brasseurs Jecod en Wi-Fi s’ajoutent aussi ici : touchez **Jecod**, puis **Rechercher**. Cora Max les cherche sur son réseau domestique. S’il en manque une, relancez la recherche : la liste garde ce qu’elle a déjà trouvé. Choisissez les pompes et l’aquarium. Une pompe en Bluetooth seulement s’ajoute aussi ici : gardez-la près de ce Cora Max et touchez **Rechercher en Bluetooth**. Cora Max la lit une fois en Bluetooth avant de l’ajouter. Cora n’est pas affilié à Jecod ni à Jebao. Les appareils Red Sea ReefBeat s’ajoutent aussi ici : touchez **Red Sea**, puis **Rechercher**. Cora Max les cherche sur son réseau domestique, ils doivent donc être sur le même Wi-Fi. Choisissez les appareils trouvés et l’aquarium. Un appareil déjà lié à un aquarium se déplace depuis votre téléphone. Cora n’est pas affilié à Red Sea. Un Neptune Apex s’ajoute aussi ici : touchez **Neptune Apex**, saisissez son adresse ou touchez **Rechercher** et choisissez-le, saisissez son identifiant web et touchez **Suivant**. Cora Max essaie l’identifiant une fois avant d’ajouter quoi que ce soit, puis vous choisissez l’aquarium. Un aquarium qui a déjà un contrôleur se modifie depuis Cora Mobile sur votre téléphone. Cora n’est pas affilié à Neptune Systems. Les caméras aussi : touchez **Caméra**, choisissez Wyze, Tapo ou **Autre caméra (RTSP)**, saisissez un nom, l’adresse du flux et l’identifiant de la caméra, puis touchez **Suivant**. Cora Max vérifie que la caméra répond, puis vous choisissez l’aquarium. Un aquarium qui a déjà quatre caméras en reçoit d’autres depuis Cora Mobile sur votre téléphone. Cora n’est pas affilié à Wyze, TP-Link ou Sonoff. Tant qu’il n’y a aucun appareil, cet écran indique **Touchez Ajouter un appareil pour en ajouter un.** Plus de détails dans [Ajouter, modifier et retirer des appareils](/help/mobile-devices).

## Cora Max principal : quel appareil parle à votre équipement {#primary-cora-max}

Le **Cora Max principal** est le Cora Max (ou autre appareil Cora) qui lit le contrôleur et les autres équipements d’un aquarium pour tout le compte. Chaque aquarium n’a besoin que d’un appareil pour cela. Tous les autres écrans affichent ce qu’il lit.

Pour le voir ou le changer, ouvrez **Paramètres → [votre aquarium] → Cora Max principal**. Vous avez deux options.

- **Tout appareil actif (automatique)** veut dire que chaque appareil Cora en ligne qui peut joindre l’équipement de cet aquarium partage le travail, et la dernière écriture l’emporte. Utilisez cette option sauf si vous avez une raison d’épingler un appareil.
- Épinglez un appareil, pour que lui seul lise l’équipement. S’il se déconnecte, aucun autre Cora Max ne prend le relais. Seul Cora Mobile, ouvert sur le même Wi-Fi, lit l’équipement jusqu’à ce que vous en épingliez un autre ou que vous repassiez sur **Tout appareil actif (automatique)**.

Les pompes Hydor, les images de caméra, la surveillance de l’écumeur et la vérification des caméras fonctionnent autrement. Sur un aquarium dont l’appareil principal n’est pas un Cora Max, le Cora Max actif ayant le numéro le plus bas de l’aquarium fait ce travail, ils continuent donc de fonctionner.

Vous le réglez une fois pour l’aquarium, et il s’applique à tous les écrans Cora. Vous pouvez le changer depuis n’importe quel Cora Max qui affiche l’aquarium, ou depuis Cora Mobile (**Définir comme Cora Max principal** sur la page du Cora Max). Plus de détails dans [Plus d’un appareil Cora](/help/mobile-multi-device).

:::note Le Cora Max principal et l’appareil répondant sont deux réglages distincts
Le Cora Max principal décide quel appareil **lit votre équipement**. L’**Appareil répondant** dans Cora Mobile décide lequel **répond à "Hey Cora"**. Si vous avez plusieurs Cora Max, vous pouvez les régler séparément. Plus de détails dans [Parler à Cora](/help/max-voice).
:::

## Si les mesures d’un aquarium s’arrêtent {#if-a-tanks-readings-stop}

Si les mesures d’un aquarium s’arrêtent alors qu’un autre aquarium du même écran continue de se mettre à jour, commencez ici.

1. Ouvrez **Paramètres → [cet aquarium] → Cora Max principal**. Vérifiez qu’un appareil est attribué et qu’il est en ligne.
2. Si un autre Cora Max de cet aquarium affiche **Cora principal hors ligne** dans sa barre du haut, le principal a perdu sa connexion. La signification de l’étiquette d’état est expliquée dans [L’écran d’accueil de Cora Max](/help/max-tour#what-the-status-pill-means).
3. **Paramètres → Cet écran → Wi-Fi et mises à jour → Interrogation des appareils** indique à quelle fréquence ce Cora Max lit vos appareils. Ici, vous pouvez seulement le consulter. Il se règle depuis Cora Mobile.
4. Vérifiez **Paramètres → Cet écran → État**. Cet onglet affiche l’état de l’interrogation, l’heure de la dernière interrogation et la dernière écriture cloud pour chaque aquarium, sans rien changer.

Si cela ne suffit pas, consultez [Résolution de problèmes](/help/troubleshooting).

## Gérer un Cora Max depuis votre téléphone {#managing-a-cora-max-from-your-phone}

Ouvrez l’onglet **Appareils** sur votre téléphone et touchez le Cora Max. La carte du haut indique sa variante, son micrologiciel et sa dernière connexion. De là, vous pouvez le renommer, et quand une nouvelle version existe, toucher **Mettre à jour vers v…** pour l’installer maintenant. La carte **Code PIN de récupération** se trouve juste en dessous.

![La page d’un Cora Max dans Cora Mobile, avec Verrouillage enfant, Interrogation de l’appareil, Fuseau horaire et Aquariums attribués](img/max-from-phone.webp "Les réglages propres d’un Cora Max sur votre téléphone : Verrouillage enfant, Interrogation de l’appareil et Fuseau horaire, puis ses aquariums.")

Ces réglages ne concernent que **cet écran-là**, exactement comme si vous les changiez au mur :

| Section | Réglages |
|---|---|
| **Affichage** | **Luminosité**, **Atténuer après** |
| **Son et voix** | **Son d’alerte** active ou désactive le carillon d’alerte sur cet écran, et **Volume des alertes** règle son niveau. Les alertes s’affichent toujours à l’écran, et l’historique des alertes et les notifications push ne changent pas |
| **Verrouillage enfant** | **Verrouillage enfant** verrouille l’écran tactile de cet écran et l’empêche de commander l’équipement à la voix |
| **Réseau et mises à jour** | **Interrogation de l’appareil** (la fréquence à laquelle il lit votre équipement) et **Fuseau horaire** (utilisé pour l’atténuation nocturne et la plage de mise à jour) |

Sous **Aquariums**, chaque aquarium affiché par ce Cora Max a une carte avec **Disposition du tableau de bord**, **Modifier l’aquarium** et son appareil d’interrogation. **Ajouter un aquarium** et l’icône de retrait changent les aquariums qu’il affiche, et ces changements s’appliquent à tout le compte. Vous ne pouvez les faire que sur votre téléphone. Les étapes sont dans [Configurer Cora Max](/help/max-setup#changing-which-tanks-it-shows). Le Cora Max principal d’un aquarium peut se changer depuis votre téléphone comme depuis Cora Max.

Sous **Réinitialisation**, **Réinitialiser l’écran** renvoie l’écran à son écran d’association. Il reste sur votre Wi-Fi, vous pouvez donc l’associer à nouveau en Bluetooth, et les données de vos aquariums sont conservées. **Retirer l’appareil**, dans le menu à trois points de la page, le retire de votre compte. Les mesures de vos aquariums sont conservées, et vous pourrez l’associer à nouveau plus tard.
