# 158. Exercice : jeu-questionnaire MQTT avec ESP32 {#chapitre-exercice_jeu_questionnaire_mqtt}

## 158.1 Travail demandé {#fiche-travail_demande}

Réaliser un périphérique pour un jeu-questionnaire commandé par l'application du professeur. L'application affiche une question et deux choix, rouge et jaune. Chaque montage ESP32 possède un bouton rouge, un bouton jaune, une DEL rouge et une DEL jaune. La DEL allumée indique le choix fait sur le montage.

Les montages et l'application utilisent le broker MQTT existant. Chaque montage a un **ID numérique unique**, qui correspond au numéro de kit attribué à l'étudiant. La réponse publiée contient cet ID; l'application du professeur s'en sert pour compter les bonnes réponses par étudiant.

### Échange des messages

Utiliser les deux topics suivants et respecter les noms et la casse :

| Fonction | Topic | Payload JSON |
|---|---|---|
| L'application transmet le début d'une question aux montages. | `oc1/quiz/nouvelle_question` | `{"question": 1}` |
| Chaque montage publie la réponse de son étudiant. | `oc1/quiz/reponses` | `{"id": 12, "question": 1, "choix": "rouge"}` |

`id` est un nombre, pas une chaîne entre guillemets. Le numéro de question permet à l'application de rattacher chaque réponse au bon tour et d'ignorer un doublon éventuel. Les valeurs d'exemple sont à remplacer par le numéro de question en cours et l'ID unique du kit.

À chaque nouvelle question, l'application du professeur publie le message sur `oc1/quiz/nouvelle_question` sans le conserver (*retain=false*). Tous les montages abonnés reçoivent le signal et éteignent leurs deux DEL. Ils peuvent alors enregistrer une nouvelle réponse. L'application du professeur écoute `oc1/quiz/reponses`, compare le choix reçu à la bonne réponse de la question et ajoute un point au score associé à l'ID si la réponse est correcte. Elle ne compte qu'une seule réponse par couple question–ID.

Le contenu de la question et ses choix sont affichés par l'application du professeur; le message MQTT sert à annoncer aux montages qu'un nouveau tour commence et à réinitialiser leurs DEL.

### Matériel

* un XIAO ESP32-C3 configuré avec ESPHome;
* deux boutons poussoirs;
* une DEL rouge et une DEL jaune, avec une résistance adaptée en série pour chaque DEL;
* fils et plaque d'essai;
* l'application du professeur et le broker MQTT déjà disponibles;
* l'ID numérique du kit attribué à l'étudiant.

## 158.2 Montage et configuration ESPHome

Hors tension, câbler chaque bouton entre une entrée GPIO et GND. La configuration utilise la résistance de rappel interne (`pullup`) et l'inversion logique. Câbler chaque DEL à une sortie GPIO par l'intermédiaire de sa résistance. Les broches ci-dessous sont des exemples : les remplacer si elles sont déjà utilisées et vérifier le brochage de la carte.

!!! warning

    Ne jamais appliquer 5 V à une entrée ou sortie du XIAO ESP32-C3. Vérifier le brochage, les résistances et les connexions avant de remettre le montage sous tension.

Dans la configuration de l'appareil, remplacer `12` par le numéro de kit attribué. Si `substitutions:`, `mqtt:`, `globals:`, `output:`, `light:` ou `binary_sensor:` existe déjà, fusionner les éléments dans les sections présentes au lieu de créer des clés YAML dupliquées. Garder les identifiants et les broches uniques.

Dans `secrets.yaml`, `mqtt_broker` doit désigner l'adresse IP du broker, ou un nom d'hôte que le réseau de l'ESP32 peut résoudre. Ne pas utiliser `localhost` : il désignerait l'ESP32 lui-même, et non le broker.  La version numérique de l'adresse IP peut être nécessaire:  vérifier le journal de l'ESP32 si la résolution DNS échoue. 

```yaml
substitutions:
  kit_id: "12" # Remplacer par l'ID numérique unique du kit.

globals:
  - id: question_active
    type: bool
    restore_value: no
    initial_value: "false"
  - id: reponse_envoyee
    type: bool
    restore_value: no
    initial_value: "false"
  - id: numero_question
    type: int
    restore_value: no
    initial_value: "0"

mqtt:
  broker: !secret mqtt_broker
  port: 1883
  username: !secret mqtt_username
  password: !secret mqtt_password
  on_json_message:
    topic: oc1/quiz/nouvelle_question
    then:
      - lambda: |-
          if (x.containsKey("question")) {
            id(numero_question) = x["question"];
            id(question_active) = true;
            id(reponse_envoyee) = false;
          }
      - light.turn_off: del_rouge
      - light.turn_off: del_jaune

output:
  - platform: gpio
    pin: GPIO6
    id: sortie_del_rouge
  - platform: gpio
    pin: GPIO7
    id: sortie_del_jaune

light:
  - platform: binary
    id: del_rouge
    output: sortie_del_rouge
    internal: true
  - platform: binary
    id: del_jaune
    output: sortie_del_jaune
    internal: true

binary_sensor:
  - platform: gpio
    name: "Bouton rouge"
    pin:
      number: GPIO4
      mode:
        input: true
        pullup: true
      inverted: true
    filters:
      - delayed_on: 20ms
      - delayed_off: 20ms
    on_press:
      then:
        - if:
            condition:
              lambda: 'return id(question_active) && !id(reponse_envoyee);'
            then:
              - lambda: 'id(reponse_envoyee) = true;'
              - light.turn_on: del_rouge
              - light.turn_off: del_jaune
              - mqtt.publish_json:
                  topic: oc1/quiz/reponses
                  qos: 1
                  retain: false
                  payload: |-
                    root["id"] = ${kit_id};
                    root["question"] = id(numero_question);
                    root["choix"] = "rouge";

  - platform: gpio
    name: "Bouton jaune"
    pin:
      number: GPIO5
      mode:
        input: true
        pullup: true
      inverted: true
    filters:
      - delayed_on: 20ms
      - delayed_off: 20ms
    on_press:
      then:
        - if:
            condition:
              lambda: 'return id(question_active) && !id(reponse_envoyee);'
            then:
              - lambda: 'id(reponse_envoyee) = true;'
              - light.turn_on: del_jaune
              - light.turn_off: del_rouge
              - mqtt.publish_json:
                  topic: oc1/quiz/reponses
                  qos: 1
                  retain: false
                  payload: |-
                    root["id"] = ${kit_id};
                    root["question"] = id(numero_question);
                    root["choix"] = "jaune";
```

La réponse est verrouillée après le premier appui jusqu'à la réception du signal de la question suivante. Cela évite de publier plusieurs choix pour un même étudiant et un même tour. Les deux DEL sont éteintes au début de chaque nouveau tour; aucune DEL ne s'allume avant que l'étudiant choisisse une réponse.

## 158.3 Réalisation et vérification

1. Recopier la configuration ESPHome actuelle et inscrire l'ID unique du kit dans `kit_id`.
1. Vérifier les broches réellement disponibles, puis câbler les deux boutons et les deux DEL hors tension. Faire vérifier le montage avant l'alimentation.
1. Ajouter ou fusionner les déclarations ESPHome nécessaires. Garder `api:` pour l'intégration native existante avec Home Assistant et placer les identifiants du broker dans `secrets.yaml`.
1. Compiler la configuration. Corriger les erreurs YAML et les identifiants dupliqués avant de flasher l'appareil.
1. Démarrer une question dans l'application du professeur. Vérifier que le message JSON est publié sur `oc1/quiz/nouvelle_question` et que les deux DEL du montage s'éteignent.
1. Appuyer sur le bouton rouge. Vérifier que seule la DEL rouge s'allume et qu'un message JSON contenant l'ID numérique du kit, le numéro de question et `rouge` est publié sur `oc1/quiz/reponses`.
1. Démarrer une nouvelle question. Vérifier que les deux DEL s'éteignent et que l'appareil accepte une nouvelle réponse.
1. Répéter avec le bouton jaune. Vérifier le payload et le comportement de la DEL jaune.
1. Tester deux montages avec des ID différents. Vérifier que l'application du professeur attribue les points aux bons ID et ne compte pas deux fois une réponse pour le même tour.
1. Envoyer un nouveau message de question et vérifier que les deux montages se réinitialisent. Confirmer qu'un appui avant le premier signal de nouvelle question ne publie pas de réponse.

### Dépannage

* **L'appareil ne se connecte pas au broker :** vérifier l'adresse, le port et les identifiants fournis, la connexion Wi-Fi et les journaux ESPHome.
* **Aucun message dans l'application du professeur :** vérifier le topic exact, l'orthographe, la casse et le payload JSON; vérifier que l'application écoute le même broker.
* **Le payload contient un ID entre guillemets ou un ID incorrect :** vérifier la valeur de `kit_id` et utiliser l'ID numérique du kit, unique pour chaque étudiant.
* **Les DEL ne se réinitialisent pas :** vérifier l'abonnement au topic `oc1/quiz/nouvelle_question`, la validité du message JSON et le numéro des broches.
* **Le bouton répond plusieurs fois :** vérifier les filtres anti-rebond et que `reponse_envoyee` ne repasse à `false` qu'au début d'une nouvelle question.

## Remise

Remettre la configuration ESPHome sans secrets, un schéma de branchement indiquant les quatre GPIO utilisés, les topics et les exemples de payloads testés, ainsi qu'une capture ou une démonstration montrant les scores associés aux ID des kits.

## Critères de réussite

* Les deux boutons sont lus de façon stable et commandent chacun la DEL de leur couleur.
* Un seul choix par montage est publié par question, avec l'ID numérique unique du kit et le numéro de la question.
* Le signal de nouvelle question éteint les deux DEL et autorise la réponse suivante.
* L'application du professeur reçoit les réponses, compte les bonnes réponses par ID et ne compte pas deux fois le même tour.
* Les identifiants du broker ne figurent pas dans la configuration remise.

## Références

* [Introduction à MQTT et Home Assistant](176_introduction_mqtt_home_assistant.md)
* [MQTT dans ESPHome](177_mqtt_esphome.md)
* [MQTT Client Component — actions et messages JSON](https://esphome.io/components/mqtt/)
