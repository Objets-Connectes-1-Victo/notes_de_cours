# 159. Exercice 11 : Projet Botnet avec ESPHome {#chapitre-projet_botnet_esphome}

## 159.1 Mandat

Le projet Botnet consiste à construire des kits ESPHome qui mesurent la température ambiante, écoutent une balise BLE et signalent les résultats d'un classement établi par Home Assistant. Chaque kit possède un ID unique. Home Assistant compare les mesures reçues des kits sélectionnés et identifie :

* le kit dont le signal BLE reçu est le plus fort, donc celui qui est **estimé le plus près** de la balise;
* le kit dont le DHT11 mesure la température la plus élevée.

Le kit le plus près allume sa DEL jaune et joue une première séquence RTTTL lorsqu'il prend la première place. Le kit le plus chaud allume sa DEL rouge et joue une autre séquence RTTTL lorsqu'il devient le plus chaud. Un kit peut occuper les deux premières places à la fois : ses deux DEL restent alors allumées.

```text
Balise BLE
    │ annonces
    ▼
+--------------------------------------+       MQTT : RSSI et température
| Un kit ESPHome                       | ------------------------------------> +----------------------+
| XIAO ESP32-C3, DHT11, DEL jaune/rouge|                                       | Broker MQTT externe |
| et buzzer passif                     |                                       +----------▲-----------+
+------------------▲-------------------+                                                  │ MQTT
                   │ API native                                                            ▼
                   +-------------------------------------------------------- Home Assistant
```

Le broker MQTT est un service indépendant de Home Assistant, hébergé séparément; ne pas utiliser un broker fourni comme module complémentaire de Home Assistant. Les kits ESPHome et l'intégration MQTT de Home Assistant se connectent tous deux à ce même broker. MQTT transporte les mesures et Home Assistant les lit à partir du broker. L'API native ESPHome reste active séparément pour permettre à Home Assistant de commander les indicateurs des kits.

!!! warning

    Le RSSI est une mesure de puissance du signal reçu, pas une mesure fiable de distance en mètres. Le classement indique une proximité estimée : à emplacement comparable, un RSSI moins négatif (par exemple `-55 dBm` plutôt que `-75 dBm`) est généralement plus fort. Les murs, les personnes, l'orientation et les réflexions radio peuvent modifier le résultat.

## 159.2 Matériel et préparation

Pour chaque kit :

* un XIAO ESP32-C3 exécutant ESPHome;
* une DEL jaune et une DEL rouge, chacune avec une résistance adaptée;
* un buzzer passif et, si nécessaire, un transistor et son circuit de commande;
* un capteur DHT11;
* une balise BLE de test qui diffuse des annonces avec un identifiant stable : un téléphone Android avec Home Assistant Companion et son transmetteur BLE, ou un autre ESP32 exécutant ESPHome avec `esp32_ble_beacon`.
* fils, plaque d'essai et accès au broker MQTT indépendant fourni pour le cours.

Les ID numériques uniques des kits sont déjà attribués : conserver celui de son kit dans les topics MQTT et dans le nom de l'appareil ESPHome. Par exemple, pour le kit 12 :

```yaml
substitutions:
  kit_id: "12"

esphome:
  name: "botnet-kit-${kit_id}"
  friendly_name: "Botnet kit ${kit_id}"
```

Remplacer `12` par l'ID attribué au kit. Home Assistant verra chaque carte comme un appareil ESPHome distinct par l'API native. Plusieurs balises peuvent être disponibles, mais chaque kit suit une seule balise sélectionnée à la fois. Choisir la balise pour l'essai, l'activer et relever son UUID iBeacon ainsi que ses valeurs `major` et `minor`, ou son adresse MAC stable. Vérifier le modèle exact du DHT11, les broches disponibles, les résistances nécessaires et le circuit du buzzer. La réception BLE ne demande pas de broche externe, mais utilise la mémoire de l'ESP32.

!!! warning

    Couper l'alimentation avant de modifier le câblage. Vérifier les limites électriques de la carte et ne jamais appliquer 5 V à une broche du XIAO ESP32-C3. Utiliser uniquement une balise de cours ou un appareil dont le suivi est autorisé.

Consulter les fiches [DHT11](168_capteur_temperature_esphome.md), [BLE](172_bluetooth_le_esphome.md) et [buzzer RTTTL](174_buzzer_passif_rtttl_esphome.md) pour le brochage et les configurations de base. Les broches des exemples doivent être adaptées au montage réel; ne pas dupliquer une section YAML déjà présente.

## 159.3 Mesures et échanges MQTT

Chaque kit publie son RSSI lorsqu'il reçoit une annonce de la balise et sa température à chaque nouvelle lecture du DHT11. Remplacer `<id>` par l'ID numérique du kit dans les topics :

| Mesure | Topic MQTT | Exemple de payload |
|---|---|---|
| RSSI de la balise reçue par le kit | `oc1/botnet/kit/<id>/rssi_dbm` | `-63` |
| Température mesurée par le DHT11 | `oc1/botnet/kit/<id>/temperature_c` | `24` |

### Filtrer la balise suivie dans ESPHome

`esp32_ble_tracker` écoute les annonces BLE à proximité. Pour que le capteur RSSI du projet ne publie que les mesures de la balise choisie, configurer `ble_rssi` avec un identifiant propre à cette balise. Pour une balise iBeacon, utiliser son UUID et, si nécessaire pour la distinguer d'autres balises du même groupe, ses valeurs `major` et `minor` :

```yaml
esp32_ble_tracker:

sensor:
  - platform: ble_rssi
    name: "RSSI de la balise Botnet"
    id: rssi_balise_botnet
    ibeacon_uuid: "11111111-2222-3333-4444-555555555555"
    ibeacon_major: 1
    ibeacon_minor: 12
```

Remplacer l'UUID, `major` et `minor` par les valeurs configurées sur la balise. Ajouter `esp32_ble_tracker:` et la déclaration `ble_rssi` aux sections déjà présentes dans le YAML; ne pas créer de clés dupliquées. Si la balise n'est pas un iBeacon mais possède une adresse MAC stable, remplacer les critères iBeacon par `mac_address: "C0:98:E5:00:00:01"`. Pour cette plateforme, configurer exactement un critère d'identification (`mac_address`, `ibeacon_uuid`, `service_uuid` ou `irk`). Une adresse MAC aléatoire ou changeante ne permet pas un suivi fiable par MAC; privilégier alors un identifiant iBeacon stable et assez spécifique.

Le filtre du capteur limite les valeurs RSSI publiées pour le projet à la balise correspondante; le récepteur radio peut néanmoins entendre d'autres annonces BLE à proximité. Vérifier dans les journaux et dans Home Assistant que le capteur reçoit des valeurs lorsque la balise choisie est active et n'en confond pas une autre.

Dans un abonnement ou un déclencheur MQTT, le caractère `+` est un joker qui remplace **un seul niveau** du topic. Par exemple, Home Assistant peut écouter `oc1/botnet/kit/+/rssi_dbm` pour recevoir les mesures RSSI de tous les kits : ce filtre correspond à `oc1/botnet/kit/12/rssi_dbm` ou `oc1/botnet/kit/13/rssi_dbm`. Il ne correspond pas à un topic qui contient plusieurs niveaux à la place du `+`. Le `+` sert uniquement à s'abonner à plusieurs topics; chaque kit publie sur son topic précis avec son propre ID numérique, jamais avec `+`.

Les payloads sont numériques, sans unité ni guillemets. Par exemple, le kit 12 publie `-63` sur `oc1/botnet/kit/12/rssi_dbm` et `24` sur `oc1/botnet/kit/12/temperature_c`. Les kits publient vers le broker MQTT indépendant; Home Assistant se connecte au même broker avec son intégration MQTT pour recevoir les mesures. Le broker n'est pas hébergé par Home Assistant. Ne jamais inclure les identifiants du broker dans les topics ou les payloads.

Configurer l'intégration MQTT de Home Assistant avec l'adresse réseau et les identifiants du broker indépendant. Pour le cours, utiliser `ha99.local`; si ce nom ne se résout pas sur le réseau du kit, essayer l'adresse IP `172.19.240.237`. Les appareils ESPHome doivent aussi pouvoir joindre cette adresse sur le réseau. Ne pas utiliser `localhost` ou `127.0.0.1` dans la configuration ESPHome : ces adresses désignent le kit lui-même, pas le broker. Placer le nom d'utilisateur et le mot de passe fournis pour le cours dans `secrets.yaml`; ne pas les inscrire dans cette fiche ni dans les fichiers de configuration partagés. Dans Home Assistant, créer ou vérifier les entités MQTT correspondant aux deux topics de chaque kit. On peut utiliser la découverte MQTT ou déclarer les capteurs selon la configuration du broker et de Home Assistant. Vérifier les unités (`dBm` et `°C`) et que les valeurs reçues sont attribuées au bon ID.


## 159.4 Classements et commandes Home Assistant

Créer un helper **Bascule** (`input_boolean.suivre_kit_<id>`) par kit — par exemple `input_boolean.suivre_kit_12` — et les afficher ensemble dans une carte **Entités** du tableau de bord. Chaque interrupteur sert de case à cocher : plusieurs kits peuvent être activés simultanément. C'est une multi-sélection native; un helper `input_select` ne convient pas, car il ne permet de choisir qu'une seule option. La sélection détermine quels kits Home Assistant prend en compte pour les classements. Les kits non sélectionnés continuent de publier leurs mesures MQTT, mais celles-ci sont ignorées.

- Créer dans Home Assistant un indicateur du kit le plus près et un indicateur du kit le plus chaud, visibles sur le même tableau de bord. 
- Indiquer le RSSI et la température du kit gagnant dans chaque indicateur. Afficher les valeurs historiques (*history-graph*).
- Recalculer les classements à la réception d'une nouvelle mesure **ou** au changement d'un helper de sélection :

1. Ne considérer que les kits sélectionnés dont les mesures sont actuelles et valides.
1. Comparer leurs RSSI; le RSSI numériquement le plus élevé (le moins négatif) désigne le kit estimé le plus près.
1. Comparer leurs températures; la température la plus élevée désigne le kit le plus chaud.
1. En cas d'égalité, appliquer une règle stable — par exemple, choisir le plus petit ID — afin que le résultat soit reproductible.
1. Mettre à jour les deux indicateurs et commander les entités du ou des kits concernés. Si un kit gagnant est désélectionné, le retirer immédiatement des résultats et désactiver ses deux commandes ESPHome via l'API native.

Si aucun kit n'est sélectionné, ou si aucun kit sélectionné n'a de mesure actuelle, afficher qu'il n'y a pas de gagnant et désactiver les commandes des kits. Sélectionner un kit sans mesure valide ne le fait pas gagner avant la réception de mesures actuelles.

Chaque appareil ESPHome expose à Home Assistant, par l'API native, deux commandes logiques : **Kit le plus près** et **Kit le plus chaud**. Elles peuvent être réalisées avec des commutateurs template ESPHome. Quand Home Assistant active la première commande, le kit allume la DEL jaune et joue sa mélodie de proximité; quand il la désactive, il éteint cette DEL. La deuxième commande fait de même avec la DEL rouge et la mélodie de chaleur.

L'ID dans le topic MQTT permet à Home Assistant de savoir quel kit a publié une mesure, mais il ne relie pas automatiquement le topic à une commande ESPHome. Utiliser le même ID dans le nom de l'appareil et dans le nom des entités de commande, puis conserver cette correspondance dans l'automatisation Home Assistant. Par exemple, le gagnant de proximité dont l'ID est `12` peut correspondre à `switch.botnet_kit_12_plus_pres`; celui de chaleur à `switch.botnet_kit_12_plus_chaud`. Régler ou renommer les entités dans Home Assistant pour que ces identifiants soient uniques et correspondent aux vrais appareils. Lorsque le gagnant change, Home Assistant éteint la commande de l'ancien kit et active celle du nouveau. L'action `turn_on_action` s'exécute sur le kit ciblé et commande localement sa DEL et son buzzer; `turn_off_action` éteint sa DEL.

### Modifier les mélodies RTTTL depuis Home Assistant

Déclarer deux entités texte template ESPHome. Elles apparaissent dans Home Assistant et permettent de modifier les chaînes RTTTL sans recompiler le micrologiciel. `restore_value` conserve les textes choisis après un redémarrage; `initial_value` sert de valeur par défaut au premier démarrage. Fusionner ces éléments dans le bloc `text:` existant, s'il y en a un.

```yaml
text:
  - platform: template
    name: "Mélodie du kit le plus près"
    id: melodie_plus_pres
    mode: text
    min_length: 1
    max_length: 255
    optimistic: true
    restore_value: true
    initial_value: "proche:d=4,o=5,b=120:c,e,g"

  - platform: template
    name: "Mélodie du kit le plus chaud"
    id: melodie_plus_chaud
    mode: text
    min_length: 1
    max_length: 255
    optimistic: true
    restore_value: true
    initial_value: "chaud:d=4,o=5,b=120:g,e,c"
```

Dans l'action `turn_on_action` du commutateur correspondant — exécutée lorsque Home Assistant déclare le kit gagnant — lancer la valeur actuelle du texte. Par exemple, pour le kit le plus près :

```yaml
- rtttl.stop
- rtttl.play: !lambda 'return id(melodie_plus_pres).state;'
```

Pour le kit le plus chaud, utiliser `id(melodie_plus_chaud).state`. L'action `rtttl.stop` interrompt une mélodie déjà en cours avant d'en lancer une autre. Saisir dans Home Assistant une chaîne RTTTL complète, par exemple `proche:d=4,o=5,b=120:c,e,g`; la modification sera utilisée au prochain déclenchement de la mélodie.

Déclencher la mélodie uniquement lorsqu'un kit **devient** le gagnant de sa catégorie, pas à chaque nouvelle mesure. Éviter les changements répétés dus aux fluctuations du RSSI en stabilisant le classement (par exemple, moyenne glissante ou confirmation de plusieurs lectures). Le DHT11 a une résolution et une précision modestes; de petites différences ou des égalités sont normales.

Les deux commandes peuvent être actives simultanément sur un kit. Comme elles partagent un buzzer, ne pas lancer deux mélodies RTTTL en même temps : les séquencer, proximité puis chaleur, si les deux classements changent simultanément.

!!! note

    La température mesurée est celle autour du DHT11 sur le kit. Elle ne représente pas nécessairement la chaleur produite par l'ESP32 et ne constitue pas une mesure de sécurité thermique.

## 159.5 Réalisation par étapes

### Cours 12 — Cadrage et conception

1. Reprendre l'ID déjà attribué à son kit et choisir une seule balise à suivre pour l'essai : Home Assistant Companion sur Android ou un ESP32 exécutant ESPHome en mode `esp32_ble_beacon`. Relever son identifiant BLE.
1. Relever les composants, vérifier leur compatibilité et choisir des broches libres pour les DEL, le buzzer et le DHT11.
1. Dessiner le schéma de branchement et identifier les circuits de résistance ou de commande nécessaires.
1. Définir les deux topics MQTT par kit, les mesures publiées et les entités que Home Assistant utilisera pour les commandes de retour.
1. Consigner les choix de composants, de broches et de balise pour guider le montage et la configuration.

### Cours 13 — Réalisation et intégration

1. Câbler et vérifier séparément les deux DEL, le buzzer, le DHT11 et la réception de la balise.
1. Intégrer `esp32_ble_tracker` et un capteur `ble_rssi` filtré sur l'identifiant unique de la balise iBeacon (UUID, et `major`/`minor` au besoin) ou sur sa MAC stable; exposer également le DHT11.
1. Ajouter MQTT pour publier les deux mesures sur les topics propres au kit, en configurant `ha99.local` (ou `172.19.240.237` si le nom ne se résout pas) et les identifiants du broker indépendant dans `secrets.yaml`. Garder `api:`.
1. Vérifier que le kit et Home Assistant se connectent au même broker indépendant. Utiliser Home Assistant et un outil d'écoute MQTT pour confirmer que le RSSI et la température sont numériques et associés au bon ID.
1. Exposer les commandes logiques du kit dans Home Assistant par l'API native, en gardant l'ID du kit dans son nom et celui de ses entités; vérifier séparément l'allumage des DEL et les mélodies RTTTL.

### Cours 14 — Poursuite et expérimentation

Poursuivre le développement du projet selon l'avancement de chaque équipe. Le temps peut servir à ajuster l'affichage Home Assistant, les topics MQTT, les règles de classement ou les comportements des DEL et du buzzer. Les essais et améliorations se font au rythme de l'équipe; aucune démonstration en classe n'est demandée.

## 159.6 Cadre du projet

Le projet est une activité de synthèse non évaluée. Aucune validation formelle, démonstration ou remise de fichiers n'est demandée. Garder les mots de passe dans `secrets.yaml` et ne pas les partager.

## Références

* [Capteur de température et automatisation sur seuil](168_capteur_temperature_esphome.md)
* [Bluetooth LE, proxy ESPHome et Bermuda](172_bluetooth_le_esphome.md)
* [Buzzer passif et mélodies RTTTL avec ESPHome](174_buzzer_passif_rtttl_esphome.md)
* [Introduction à MQTT et Home Assistant](176_introduction_mqtt_home_assistant.md)
* [MQTT dans ESPHome](177_mqtt_esphome.md)
* [Input Boolean — documentation Home Assistant](https://www.home-assistant.io/integrations/input_boolean/)
* [ESP32 BLE Tracker — documentation ESPHome](https://esphome.io/components/esp32_ble_tracker/)
* [Capteur BLE RSSI — documentation ESPHome](https://esphome.io/components/sensor/ble_rssi/)
* [Texte template — documentation ESPHome](https://esphome.io/components/text/template/)
* [RTTTL — documentation ESPHome](https://esphome.io/components/rtttl/)
* [Template Switch — documentation ESPHome](https://esphome.io/components/switch/template/)
