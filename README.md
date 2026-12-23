# 🌈 ARK: ASA Shiny Sentry

Surveille à ta place les **dinos Shiny** d'ARK: Survival Ascended annoncés par **L'indic** sur le Discord **[FR] France Ark**, et te prévient dès qu'un Shiny qui t'intéresse apparaît.

Disponible sur **PC Windows** et sur **Android** (le téléphone fait tout seul, sans PC).

> **Téléchargement** : page [Releases](https://github.com/freedevnox-sys/ark-asa-shiny-sentry/releases)
> — les versions **`V…`** sont pour **PC** (`ARK_ASA_Shiny_Sentry.exe`), les versions **`A…`** pour **Android** (`ShinySentry-x.y.z.apk`).

---

## ✨ Fonctions

- **Surveillance automatique** du salon Shiny de L'indic, map par map, à intervalle régulier. **Scan allégé** : une map dont le nombre de Shinies n'a pas changé n'est pas rouverte, pour solliciter le bot le moins possible ; un nombre qui monte ou baisse la fait relire aussitôt (PC 1.3.20 / Android 1.1.18). **Rafraîchissement complet** de toutes les maps tous les 5 cycles et sur « Scanner maintenant », pour ne pas garder un Shiny parti et remplacé par un autre (PC 1.3.21 / Android 1.1.19), plus un contrôle complet réglable (15, 30 ou 60 minutes). **Plage horaire** de surveillance (pause la nuit, reprise automatique) et choix des **maps surveillées** (PC 1.3.17 / Android 1.1.14). **Ralentissement automatique** : quand L'indic répond mal, l'attente entre deux cycles double (jusqu'à ×4) puis revient à la normale (PC 1.3.15 / Android 1.1.12). **Mode discret** (par défaut) : 1 minute entre deux cycles après un nouveau Shiny, puis une minute de plus à chaque cycle calme, jusqu'à 5 minutes (PC 1.3.34 / Android 1.1.31).
- **Alertes** (notification Windows ou Android) pour les nouveaux Shinies uniquement, jamais deux fois le même. Plusieurs Shinies dans un même cycle : la première alerte tout de suite, les suivantes réunies en une seule. **Alertes importantes** qui passent le mode « Ne pas déranger » (PC 1.3.14 / Android 1.1.12) ; sur PC, **son d'alerte** joué par l'appli et liste des **alertes récentes** pour rattraper celles passées pendant une partie (PC 1.3.15).
- **Filtres** : créatures, types de Shiny et couleurs, combinables en **ET / OU** — ou tout recevoir, ou rien. Les types suivent le mod Shiny : **Cosmic**, **Honey** et **Angelic** (mise à jour du mod du 8 novembre) sont reconnus depuis PC 1.3.28 / Android 1.1.25. **Horned** (29 novembre) l'est depuis PC 1.3.39 / Android 1.1.36. Un type ou une couleur que l'appli ne connaît pas encore (nouveauté du mod) est signalé dans le journal et par une notification, la première fois (PC 1.3.31 / Android 1.1.28). Vu devant au moins 2 créatures différentes, ce mot **devient un type tout seul** (reconnu et choisissable dans les filtres), et la description des nouveaux types arrive par une liste en ligne lue au démarrage, sans attendre une nouvelle version (PC 1.3.32 / Android 1.1.29). La **liste des dinos** vient d'Obelisk (ASA + mods choisis), se reconstruit seule quand elle a plus de 7 jours ou dès qu'Obelisk change (PC 1.3.40 / Android 1.1.37), et retient les créatures vues sur ton serveur mais absentes d'Obelisk (PC 1.3.19 / Android 1.1.16). Les créatures toutes récentes qu'Obelisk n'a pas encore (nouveaux S-Dinos…) arrivent par la liste en ligne, pour les mods de ta liste (PC 1.3.33 / Android 1.1.30).
- **World Boss** en tête de la liste des Shinies : prochaine apparition (9 h, 12 h, 15 h, 18 h, 21 h, 23 h), puis map, boss, difficulté et position dès l'annonce de 30 minutes avant (salon wb-booste ou wb-classique, lu autour de ces heures pendant la surveillance) ; un clic ouvre la carte avec la position (PC 1.3.29 / Android 1.1.26). Fin du combat vue en 3 minutes au plus, ligne désactivable dans la configuration (PC 1.3.30 / Android 1.1.27). **Notification** dès l'annonce, et à la fin du combat si tu le demandes, avec le choix des difficultés et des maps notifiées (PC 1.3.31 / Android 1.1.28).
- **Liste des Shinies présents** avec recherche, tri, coordonnées **Lat / Lon** à copier en un clic, et **âge de la liste** : depuis quand chaque map a été lue, signalé au-delà de 15 minutes (PC 1.3.22 / Android 1.1.20).
- **Fiche taming** de chaque créature : méthode, nourriture préférée, déroulé propre à l'espèce et points d'attention, d'après le wiki officiel d'ARK (177 créatures, dont les 12 dragons de Dragontopia depuis PC 1.3.40 / Android 1.1.37), avec lien Dododex.
- **Historique** des Shinies détectés sur 7 jours, avec ses **statistiques** : heures, maps, créatures, types et couleurs les plus fréquents (PC 1.3.18 / Android 1.1.15).
- **Cartes des recensements de tribus** (plugin TribeRegistry) : une carte par map avec les bases principales 🏠, avant-postes 📍 et déménagements 🚚, zoomable. Mise à jour **une fois par jour** ou à la demande, pour ton cluster ou n'importe quel autre. Depuis la fiche d'un Shiny, **« Tribus sur <map> »** ouvre la carte de sa map avec **la position du Shiny repérée** : tu vois tout de suite s'il est près d'une base.
- **Shops des tribus** : les offres du forum shop-tribus de France Ark en une liste, avec recherche et filtres, lue à la demande ; alerte quand une nouvelle offre concerne une de tes créatures.
- **OSD et veines d'élément** : le salon osd-veines-actifs de L'indic, lu à la demande (jamais automatiquement), avec chaque OSD (losange de sa couleur) et chaque veine (hexagone cyan) placés sur la carte de recensement de leur map : difficulté, coordonnées et âge au survol ou au toucher (PC 1.3.25 / Android 1.1.22). Onglet **🛰 OSD** : les OSD et veines du cluster en liste, un clic ouvre la carte avec la position (PC 1.3.29 / Android 1.1.26).
- **Alertes Père Noël** (événement de Noël) : Raptor Claus apparaît à minuit, heure du jeu, sur chaque map. Une fois l'option cochée, l'heure du jeu de chaque map de ton cluster est relue toutes les 2 minutes pendant la surveillance (salon statuts-serveurs, lecture seule) et une alerte prévient environ **5 minutes avant son passage**, map par map (PC 1.3.26 / Android 1.1.23). L'onglet **🎅 Père Noël** liste les maps de la plus proche de minuit à la plus lointaine, avec un compte à rebours à la seconde (PC 1.3.27 / Android 1.1.24), et la **fiabilité** de chaque map : l'écart constaté entre la prévision faite 5 minutes avant et le vrai minuit (PC 1.3.31 / Android 1.1.28). Sur PC, un **widget au premier plan** affiche ces heures par-dessus ARK en plein écran fenêtré : place, taille et transparence réglables (PC 1.3.41). Sur Android, une **fenêtre flottante** fait la même chose par-dessus les autres applis (Android 1.1.38). Si L'indic arrête de mettre à jour le salon, les heures continuent d'être estimées, marquées ≈ (PC 1.3.42 / Android 1.1.38).
- **Glitches de Genesis 1** : les 150 glitches (biomes, histoire, anecdotes) à cocher une fois réparés, avec leur **position sur la carte** de Genesis (ou celle que tu notes en jeu) et ta progression.
- **Santé du scanner** : une map qui échoue plusieurs fois est mise en pause et signalée, puis reprise automatiquement ; écran **Diagnostic** exportable, avec la **charge du bot** (appels par heure, appels évités) et des incidents qui donnent la réponse du bot et la raison de chaque ligne refusée.
- **Mises à jour intégrées** : l'application propose elle-même les nouvelles versions, vérifiées avant installation.

Côté PC uniquement : **Status serveur** (joueurs connectés par map) et **pause quand ARK est fermé** (case à décocher pour scanner jeu fermé).
Côté Android : surveillance **en arrière-plan et écran éteint**, import de la configuration PC, **widget** pour l'écran d'accueil (prochain World Boss, prochain minuit du jeu, dernier Shiny vu, Android 1.1.28).

---

## 💻 Installation PC (Windows 10 / 11, 64 bits)

1. Télécharge `ARK_ASA_Shiny_Sentry.exe` depuis la dernière release **`V…`**.
2. Lance-le. Windows SmartScreen peut afficher « Windows a protégé votre ordinateur » : **Informations complémentaires → Exécuter quand même**.
3. **Activation** : l'écran « Activation requise » affiche ton **ID d'installation** → **Copier l'ID** et envoie-le à **Nox** (voir [Contact](#-contact)). Colle la clé reçue puis **Activer et démarrer**.
4. **Première configuration** (assistant) :
   1. **Ouvrir Discord** : un navigateur Chromium dédié s'ouvre.
   2. **Connecte-toi à Discord** dans ce navigateur.
   3. **Canal Shiny** : trouvé **automatiquement** (salon Shiny de L'indic et post des cartes), tu confirmes. Sinon **🔍 Détection automatique**, ou ouvre le salon et colle son adresse (`https://discord.com/channels/…`). Plus tard, **⚙ Configuration → 🔍 Détecter** (à côté de l'adresse du salon) relance la recherche.
   4. **Sources des dinos** : liste ASA officielle, plus les mods de ton cluster si besoin.
5. Choisis tes filtres dans **⚙ Configuration**, puis **Démarrer**.

Le scan ne démarre jamais tout seul, et une seule fenêtre de l'application peut être ouverte à la fois. Chromium reste ouvert entre deux surveillances pour garder ta session Discord. Il est lancé en français : Discord y affiche l'âge des Shinies comme L'indic l'attend (l'anglais est aussi compris).

## 📱 Installation Android (Android 8 ou plus)

1. Sur le téléphone, télécharge `ShinySentry-x.y.z.apk` depuis la dernière release **`A…`** et ouvre-le (autorise l'installation depuis cette source si Android le demande).
2. **Activation** : envoie l'**ID d'installation** affiché à **Nox** (bouton d'envoi intégré, ou voir [Contact](#-contact)), puis colle la clé reçue.
3. Autorise les **notifications**.
4. **Discord** → **Connexion** → connecte-toi à Discord dans l'application.
5. Les salons de L'indic (salon Shiny et post des cartes) sont **trouvés automatiquement** : confirme avec **Enregistrer**. Sinon **🔍 Détection auto**, ou va dans le salon Shiny puis **Utiliser ce salon**.
6. **Configuration** : ton cluster (Boosté par défaut) et tes filtres, puis **Démarrer la surveillance**.

Pour que la surveillance continue application fermée et écran éteint, autorise **« Afficher par-dessus les autres applis »** et retire l'**optimisation de batterie** pour Shiny Sentry (l'écran principal te guide).

---

## 🗺 Cartes des recensements

Les cartes viennent du post **« Panel de recensement des tribus »** (forum *recensements-auto* du Discord), celui qui a le bouton **« Carte des recensements »**. Il est **trouvé automatiquement** avec le salon Shiny (recherche rapide de Discord, vérification du bouton, confirmation avant d'enregistrer). Sinon :

- **PC** : vue **🗺 Cartes** → **« 🔍 Détecter »**, ou ouvre ce post dans le Chromium de Shiny Sentry → **« Utiliser l'onglet Discord actuel »** (ou colle son lien).
- **Android** : écran **Discord** → **« 🔍 Détection auto »**, ou ouvre ce post → **« Utiliser pour les cartes »**.

La détection ne fait qu'ouvrir et lire des pages Discord : aucun clic, rien n'est publié.

Ensuite, les cartes de ton cluster se mettent à jour **une fois par jour** (entre deux cycles de surveillance, dans un onglet séparé sur PC) ; **Actualiser** les met à jour à la demande. Le sélecteur **Cluster** permet de consulter Omega, Chaos, Classique… Une map en échec garde sa dernière carte connue.

**Position du Shiny** : depuis la fiche d'un Shiny, **« Tribus sur <map> »** affiche sa carte avec une **cible jaune** à ses coordonnées Lat / Lon, et son nom. Sur PC, la vue à 100 % s'ouvre centrée sur lui ; sur Android, la carte s'ouvre zoomée dessus (double tap : carte entière).

**Tous les Shinies de la map** : les autres Shinies présents apparaissent en **cibles roses** sur la carte ; un clic (PC) ou un toucher (Android) ouvre leur fiche.

## 🏠 Tes bases

Pose ta base sur la carte d'une map : **clic droit** sur la carte (PC) ou **appui long** (Android, à partir de la 1.1.0), puis « Ma base ici ». Ensuite :

- les alertes des Shinies de cette map indiquent **la distance et la direction** : « 🏠 à 12 de ta base (nord-est) » (distance en unités GPS, 0 à 100) ;
- un **rayon d'alerte** optionnel (vue Cartes sur PC, ligne « 🏠 Mes bases » sur Android) ne garde que les Shinies proches de tes bases ; les maps où tu n'as pas de base ne sont pas filtrées. 0 = alertes partout.

## 🧩 Glitches de Genesis 1

Bouton **🧩 Glitches Gen 1** (PC) ou menu **⋮ → Glitches de Genesis 1** (Android) : les 150 glitches du wiki (36 de biome, 40 d'histoire, 74 anecdotes).

- **Coche** un glitch une fois réparé (PC : clic dans la colonne ✔, double-clic ou Espace) ; ta progression s'affiche par type.
- Filtres **À réparer / Réparés**, par type, par biome, et recherche (« siphon », « volcan »…).
- Choisis un glitch : il apparaît en **cible jaune** sur la carte de Genesis du recensement, les autres glitches en pastilles **vertes** (réparés) ou **orange** (à réparer). Seuls les glitches sont affichés : ni ressources, ni autres points d'intérêt. Coordonnées Lat / Lon à copier (PC).
- Les positions des glitches terrestres sont celles du wiki, converties pour ASA (Genesis est agrandie en ASA). Celles des **30 glitches de l'océan** viennent des données du jeu ASA, sur la carte « Genesis Ocean » : 27 au centre de l'océan, autour des terminaux des missions, et 3 sur des îles (PC 1.3.12 / Android 1.1.10).
- **📍 Noter la position** (PC : bouton ou clic droit sur la carte ; Android : **📍 Position** ou appui long sur la carte) : place un glitch là où tu l'as trouvé en jeu, ou corrige une position fausse. Ta position (notée) remplace celle du wiki ; « Oublier » la retire. Celles notées sur le PC passent sur le téléphone avec **Configuration → ⋮ → Importer une config…** (config.json du PC).
- La carte vient du recensement : ouvre une fois **🗺 Cartes → Actualiser** sur un cluster qui a Genesis.

## 💰 Shops des tribus (PC 1.3.6 / Android 1.1.4)

Bouton **💰 Shops** (PC) ou menu **⋮ → Shops des tribus** (Android) : les offres postées dans le forum **shop-tribus** du Discord France Ark, réunies en une seule liste.

- **Recherche** (dino, objet, tribu, vendeur…) et filtres par **cluster** et par **type** (étiquettes du forum).
- Pour chaque offre : le texte du vendeur, les **prix** et les **espèces** repérés, et les **images** (clic ou toucher = image en grand).
- **Tri par prix** (croissant ou décroissant) et **prix maximum** (de ≤ 10 k à ≤ 5 M), d'après le premier prix annoncé dans chaque offre (PC 1.3.10 / Android 1.1.8).
- Un clic (ou un toucher) sur un shop ouvre **son post dans Discord**.
- **Nouvelles offres** (PC 1.3.7 / Android 1.1.5) : à chaque lecture, les offres apparues depuis la précédente sont marquées 🆕 (case « Nouvelles seulement ») et une **alerte** signale celles qui concernent une créature de tes filtres ; un clic (ou un toucher) ouvre les shops. La case « 🔔 Alerte… » de l'écran Shops la coupe.
- La liste est lue **seulement quand tu cliques ou touches « Actualiser »** (environ 2 minutes) ; pendant une surveillance, la lecture passe entre deux cycles de scan. Lecture seule : rien n'est jamais posté.

## 🔄 Mises à jour

L'application vérifie les mises à jour **à chaque démarrage** — sur PC, le lien **« ⟳ Mises à jour »** sous le titre relance la vérification à la demande. Une nouvelle version est téléchargée depuis ces releases et **installée seulement si son empreinte SHA-256 correspond** à celle publiée. Tes réglages, ta licence et ta session Discord sont conservés.

Après chaque mise à jour, une fenêtre **« ✨ Nouveautés »** présente une fois les changements des cinq dernières versions. Pour la revoir : lien **« ✨ Nouveautés »** sous le titre (PC), ou menu **⋮ → Nouveautés** (Android).

---

## 🔒 Confidentialité

- Tout reste **sur ton appareil** : configuration, mémoire des Shinies, historique, cartes et session Discord (PC : `%LOCALAPPDATA%\ARK_ASA_Shiny_Sentry\`).
- L'application **ne publie jamais rien** sur Discord et n'envoie aucune commande au bot en ton nom : elle lit les réponses de L'indic comme tu le ferais, et clique uniquement sur ses boutons de consultation.
- L'export **Diagnostic** est nettoyé : ni clé de licence, ni lien de salon, ni session Discord.

## 🆘 En cas de souci

- **« Connexion Discord requise »** : reconnecte-toi dans le Chromium de Shiny Sentry (PC) ou via l'écran Discord (Android).
- **Une map reste en pause** : **Diagnostic → Retester les maps en pause**.
- **Cartes vides** : vérifie que le post du panel est bien choisi (voir ci-dessus) et que Discord est connecté.
- Pour signaler un problème, joins l'export **Diagnostic** (PC : bouton Diagnostic ; Android : menu ⋮ → Diagnostic → Exporter).

## 📬 Contact

- **Discord** : **noxly**
- **E-mail** : [free.dev.nox@gmail.com](mailto:free.dev.nox@gmail.com)

Pour une clé d'activation, une question ou un bug (avec l'export Diagnostic si possible).

---

*ARK: ASA Shiny Sentry — BY Nox. Outil de joueur non officiel, sans lien avec Studio Wildcard ni avec [FR] France Ark.*
