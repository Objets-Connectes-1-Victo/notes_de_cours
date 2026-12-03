# Planification ESPHome

Le cours d'introduction basé sur les fiches 152 et 153 a déjà été donné en S08 et compte comme cours 1. Le cours 2 a également lieu en S08. Les cours 3 à 6 ont lieu en S09 et S10. En S11, l'examen 2 a lieu dans la première partie et le cours 7 dans la deuxième. Les cours 8 et 9 ont lieu en S12, les cours 10 et 11 en S13, les cours 12 et 13 en S14, puis les cours 14 et 15 en S15. Chaque cours comprend une ou plusieurs fiches et un exercice.

## S08

### Cours 1 — Introduction et première installation (déjà donné)

* **Contenu :** rôle d'ESPHome, ESPHome Device Builder, configuration initiale du XIAO ESP32-C3, installation USB et connexion à Home Assistant (fiches 152 et 153).
* **Exercice :** créer un appareil avec un nom unique, installer son micrologiciel et vérifier qu'il se connecte au Wi-Fi et apparaît dans Home Assistant.

### Cours 2 — Informations intégrées, première DEL, journaux, OTA et dépannage

* **Contenu :** exposer les entités intégrées `internal_temperature`, `wifi_signal`, `uptime`, `status`, `wifi_info` et `version` dans Home Assistant; monter et déclarer une première DEL; lire les journaux, reconnaître les erreurs fréquentes, effectuer une mise à jour OTA et savoir quand revenir à une installation USB.
* **Exercice :** ajouter les informations intégrées à la configuration et au tableau de bord, commander une DEL avec une résistance, puis diagnostiquer un problème préparé à l'aide des journaux et effectuer une mise à jour OTA. Préciser que `internal_temperature` mesure la puce, et non la pièce.

## S09

### Cours 3 — Lire un bouton et utiliser les actions ESPHome

* **Contenu :** entrées numériques, capteur binaire, résistance de rappel interne, logique inversée et rebond mécanique; actions ESPHome déclenchées par `on_press` et `on_release`.
* **Exercice :** brancher un bouton sur une broche compatible, exposer son état dans Home Assistant et configurer une action ESPHome pour basculer la DEL à chaque pression; vérifier les états relâché et appuyé.

### Cours 4 — Contrôler l'intensité d'une DEL avec un potentiomètre

* **Contenu :** sortie PWM, configuration d'une lumière monochrome, entrée analogique (ADC) du ESP32-C3 et lecture d'un potentiomètre; associer une valeur d'entrée au réglage de la luminosité.
* **Exercice :** transformer le montage du premier cours en lumière réglable, exposer la valeur du potentiomètre comme capteur et l'utiliser pour faire varier la luminosité de la DEL; comparer le contrôle par potentiomètre et par Home Assistant.

## S10

### Cours 5 — Automatisations, substitutions et packages ESPHome

* **Contenu :** approfondir les actions, conditions, déclencheurs et scripts ESPHome; organiser une automatisation exécutée localement sur l'ESP32-C3. Introduire les `substitutions` pour paramétrer et réutiliser des valeurs dans le YAML, puis les `packages` pour séparer et réutiliser des sections de configuration. Comparer les automatisations ESPHome à celles de Home Assistant, exécutées par le serveur et fondées sur les entités disponibles. Une logique ESPHome locale peut continuer à commander les composants reliés à la carte si Home Assistant ou la connexion Wi-Fi devient indisponible; les fonctions qui nécessitent Home Assistant ou le réseau, comme les commandes depuis son tableau de bord, ne sont alors pas disponibles.
* **Exercice :** remplacer les valeurs répétées de la configuration par des `substitutions`, puis extraire une partie réutilisable dans un fichier de package et l'inclure dans le YAML de l'appareil. Programmer ensuite une action locale déclenchée par `on_value` du capteur du potentiomètre, avec une condition fondée sur la mesure, et la réutiliser dans un script ESPHome. Créer une automatisation Home Assistant comparable, déclenchée par les changements de ce capteur, et comparer leur comportement en simulant de façon contrôlée une perte de connexion avec Home Assistant. Noter ce qui continue de fonctionner sur la carte et ce qui dépend du serveur.

### Cours 6 — Filtres, lambdas et capteurs template ESPHome

* **Contenu :** transformer les mesures avec les filtres de capteur ESPHome les plus courants (`offset`, `multiply`, `calibrate_linear`, `clamp`, `round` et moyenne glissante), comprendre que les filtres s'appliquent dans l'ordre et modifient la valeur publiée par le capteur source; écrire des lambdas C++ avec `x`, `id(...).state`, des conditions et `return`, et choisir un filtre YAML lorsque cela suffit; distinguer un capteur template, qui publie une nouvelle entité calculée depuis un capteur existant, d'un filtre, puis présenter les capteurs de texte et sorties template.
* **Exercice :** créer un capteur template qui convertit en pourcentage la tension du potentiomètre et un capteur de texte template qui indique une catégorie (bas, moyen ou élevé); utiliser `on_value` sur le capteur de pourcentage pour régler la lumière, avec une luminosité maximale de 70 %. Comparer les entités dans Home Assistant et vérifier les limites de calibration. Distinguer ces entités calculées des valeurs transformées directement par les filtres du capteur ADC.

## S11

### Examen 2

L'examen 2 a lieu dans la première partie de S11.

### Cours 7 — Capteur de température et automatisation sur seuil

* **Contenu :** identifier le modèle du capteur de température disponible, le câbler et l'exposer dans Home Assistant; combiner sa mesure avec les actions du bouton et la valeur analogique du potentiomètre. Distinguer la température ambiante de `internal_temperature`, qui mesure la puce.
* **Exercice :** construire un appareil où le bouton commande la DEL, le potentiomètre règle son intensité et la température est mesurée dans Home Assistant; créer une automatisation qui réagit à un seuil de température. Vérifier le fonctionnement de chaque entité.

## S12

### Cours 8 — Écran LCD (contenu) et capteur MPU6050

* **Contenu :** identifier le type d'écran LCD disponible, son câblage et ses broches; voir comment configurer l'afficheur pour montrer les valeurs des capteurs et états de l'appareil, et comment l'intégrer aux composants déjà utilisés. Pour l'écran de la classe, expliquer la différence entre ses signaux à 5 V et les entrées/sorties à 3,3 V du ESP32-C3, ainsi que la nécessité de vérifier la compatibilité électrique et d'utiliser un convertisseur de niveau au besoin. Présenter ensuite le MPU6050 (accéléromètre et gyroscope), son branchement I2C et sa configuration dans ESPHome pour exposer les axes d'accélération et de vitesse angulaire dans Home Assistant.
* **Exercice :** brancher le MPU6050 au ESP32-C3 sur le bus I2C, configurer ses capteurs d'accélération et de gyroscope dans ESPHome, puis vérifier les mesures dans Home Assistant en inclinant et en déplaçant le module. Ne pas faire d'exercice sur le LCD.

### Cours 9 — Bluetooth LE : proxy ESPHome et Bermuda

* **Contenu :** distinguer Bluetooth classique et Bluetooth Low Energy (BLE), puis expliquer le principe des annonces BLE que les appareils diffusent sans nécessairement établir de connexion ou de pairage. Configurer `esp32_ble_tracker` et `bluetooth_proxy` sur le XIAO ESP32-C3 et expliquer comment le proxy transmet à Home Assistant les appareils BLE détectés. Présenter Bermuda comme une intégration qui compare les observations et l'intensité du signal (RSSI) de plusieurs récepteurs pour estimer la pièce d'un appareil; préciser que cette estimation dépend de la disposition des récepteurs, des obstacles et de la compatibilité de l'appareil BLE, et qu'elle ne constitue pas un positionnement précis.
* **Exercice :** flasher et vérifier un proxy dans l'intégration Bluetooth de Home Assistant, puis utiliser Bermuda avec une balise ou un appareil qui diffuse des annonces BLE compatibles. Si au moins deux proxys sont disponibles dans des pièces distinctes, les associer aux pièces et observer l'estimation de présence lorsque l'appareil se déplace. Avec un seul proxy, se limiter à vérifier la détection et à observer les variations de signal; ne pas présenter cela comme une localisation par pièce. L'exercice dépend de la disponibilité d'un appareil BLE compatible et, pour comparer des pièces, de plusieurs proxys.

NOTE STROTTIER: préparer des beacons mobiles pour l'exercice (compatibles Eddystone ou iBeacon) et vérifier qu'ils diffusent des annonces BLE repérables. Pourrait être fait avec un ESP32-C6 (antenne intégrée) avec un support à batterie (dans un boitier)

Composante esp32_ble_beacon: déjà existante dans ESPHome! 
https://esphome.io/components/esp32_ble_beacon/

## S13

### Cours 10 — Utiliser un buzzer passif

* **Contenu :** distinguer un buzzer passif d'un buzzer actif; comprendre qu'un buzzer passif produit des sons lorsqu'on lui applique un signal périodique et que la fréquence détermine la hauteur de la note. Présenter la commande par PWM, le format RTTTL (Ring Tone Text Transfer Language) pour décrire des mélodies monophoniques et le composant `rtttl` d'ESPHome, ainsi que les précautions de branchement selon le modèle.
* **Exercice :** brancher un buzzer passif au XIAO ESP32-C3, configurer sa sortie PWM et le composant `rtttl`, puis jouer une courte mélodie RTTTL déclenchée par le bouton.

### Cours 11 — Introduction à MQTT avec Home Assistant et ESPHome

* **Fiche 1 — Introduction à MQTT et Home Assistant :** présenter MQTT comme un protocole de messagerie fondé sur un broker, des publications et des abonnements à des topics; expliquer le rôle du broker et des messages. Montrer comment Home Assistant utilise le broker MQTT déjà disponible et vérifier les échanges de messages.
* **Fiche 2 — MQTT dans ESPHome :** configurer un appareil ESPHome pour se connecter au broker existant, publier un message sur un topic et recevoir un message d'un autre topic. Distinguer cette communication de l'intégration native d'ESPHome avec Home Assistant.
* **Fiche 3 — Exercice : jeu-questionnaire MQTT :** l'application du professeur affiche une question avec deux choix, rouge et jaune. Chaque montage ESP32 possède deux boutons, un de chaque couleur, et deux DEL correspondantes qui indiquent le choix sélectionné. Lorsqu'un étudiant répond, le montage publie sur un topic de réponses le numéro de kit de l'étudiant (son ID) et le choix; l'application du professeur utilise cet ID pour compter les bonnes réponses de chaque étudiant. Sur un autre topic, l'application publie un message signalant l'affichage d'une nouvelle question; les montages abonnés à ce topic éteignent alors leurs deux DEL pour commencer le tour suivant. Utiliser le broker MQTT existant.

## S14

### Cours 12 — Projet Botnet : cadrage et conception

* **Contenu :** concevoir un kit ESPHome avec deux DEL (jaune et rouge), un buzzer passif, un DHT11 et la réception d'une balise BLE. Définir les topics MQTT pour publier le RSSI de la balise et la température, ainsi que les entités commandées par Home Assistant via l'API native.
* **Exercice :** attribuer un ID unique au kit, vérifier les composants et les broches, puis remettre un schéma de branchement et le plan des échanges MQTT et Home Assistant avant le montage.

### Cours 13 — Projet Botnet : réalisation et intégration

* **Contenu :** assembler le kit et configurer le DHT11, le suivi RSSI BLE, les deux DEL, le buzzer RTTTL et MQTT dans ESPHome, tout en conservant l'API native pour Home Assistant.
* **Exercice :** vérifier chaque composant, publier le RSSI et la température sur le broker, puis exposer à Home Assistant les commandes qui indiquent si le kit est le plus proche ou le plus chaud.

## S15

### Cours 14 — Projet Botnet : validation, démonstration et remise

* **Contenu :** finaliser l'automatisation Home Assistant qui compare les mesures MQTT de tous les kits, identifie le RSSI le plus fort (proximité estimée) et la température la plus élevée, puis notifie les appareils concernés par l'API native.
* **Exercice :** vérifier les indicateurs — DEL jaune pour le kit le plus proche, DEL rouge pour le plus chaud — et les mélodies RTTTL jouées lors d'un changement de classement; dépanner, démontrer et remettre le YAML sans secrets et le schéma final.

### Dernier cours: Examen final

L'examen final a lieu en S15.

## Matériel et précautions

* Matériel de base : XIAO ESP32-C3, DEL, résistances, boutons, potentiomètre, buzzer passif, écran LCD disponible en classe et capteur de température compatible (modèle à confirmer).
* Vérifier le brochage et la compatibilité de chaque broche avec le modèle exact de carte. Ne jamais appliquer 5 V à une entrée du ESP32-C3.
* Pour le buzzer passif, vérifier le modèle et ses exigences de branchement; ne pas dépasser le courant admissible par une broche du ESP32-C3 et utiliser un circuit de commande adapté au besoin.
* Vérifier le type d'interface et les niveaux logiques du LCD avant la séance; l'écran disponible fonctionne en 5 V alors que le ESP32-C3 utilise des signaux à 3,3 V. Ne pas relier directement au ESP32-C3 un signal susceptible d'atteindre 5 V; utiliser un convertisseur de niveau compatible si nécessaire. Le LCD est présenté en cours, mais ne fait pas l'objet d'un exercice.
* Vérifier le brochage du MPU6050 et sa compatibilité électrique avant la séance; confirmer son adresse I2C et ses broches SDA/SCL selon le module disponible.
* Vérifier le modèle et les exigences de câblage du capteur de température avant la séance.
* Pour le cours 9, préparer l'intégration Bermuda et au moins deux proxys Bluetooth ESPHome placés dans des pièces distinctes afin de pouvoir démontrer l'estimation de présence par pièce. Vérifier qu'une balise ou un appareil compatible diffuse des annonces BLE repérables; à défaut, limiter l'exercice à la détection par proxy.
* Garder les mots de passe et les clés dans `secrets.yaml`; ne pas les inclure dans les exercices remis.

