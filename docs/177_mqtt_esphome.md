# 157. MQTT dans ESPHome {#chapitre-mqtt_esphome}

## 157.1 Connecter ESPHome au broker

ESPHome utilise le composant `mqtt` pour se connecter à un broker MQTT. Ajouter cette section à la configuration YAML de l'appareil, en conservant ses autres composants. Remplacer l'adresse et les identifiants par les valeurs fournies pour le cours :

```yaml
mqtt:
  broker: !secret mqtt_broker
  username: !secret mqtt_username
  password: !secret mqtt_password
```

Les secrets correspondants doivent se trouver dans `secrets.yaml`; ne pas les copier dans une remise ni les publier. Si l'appareil possède déjà une section `mqtt:`, compléter celle-ci plutôt que d'en ajouter une deuxième. Conserver la section `api:` existante : MQTT peut coexister avec l'API native ESPHome.

Après l'installation du micrologiciel, consulter les journaux ESPHome et vérifier que l'appareil rejoint le Wi-Fi et se connecte au broker. Une erreur d'authentification indique souvent un nom d'utilisateur ou un mot de passe incorrect; une erreur de connexion peut indiquer une adresse, un port ou un réseau inadéquat.

## 157.2 Publier et recevoir un message

Une action ESPHome peut publier un payload sur un topic. Ajouter cette action sous le `on_press` d'un bouton déjà configuré :

```yaml
on_press:
  then:
    - mqtt.publish:
        topic: oc1/demo/reponse
        payload: bouton_appuye
        retain: false
```

Pour recevoir les messages d'un topic, ajouter un déclencheur `on_message` dans la section `mqtt:` :

```yaml
mqtt:
  broker: !secret mqtt_broker
  username: !secret mqtt_username
  password: !secret mqtt_password
  on_message:
    - topic: oc1/demo/commande
      then:
        - logger.log: "Message reçu sur oc1/demo/commande"
```

Cette configuration illustre l'abonnement au topic et confirme sa réception dans les journaux. Pour agir sur une DEL ou un autre composant, remplacer ou compléter l'action `logger.log` par une action ESPHome appropriée. Les actions exécutées par l'ESP32 sont locales à l'appareil; elles ne nécessitent pas que Home Assistant exécute lui-même l'action.

Les extraits montrent des blocs distincts pour expliquer chaque opération. Dans la configuration finale, fusionner leur contenu dans une seule section `mqtt:` et conserver une seule déclaration de chaque composant YAML.

## 157.3 Comparer MQTT et l'API ESPHome

| API native ESPHome | MQTT |
|---|---|
| Connecte directement Home Assistant à l'appareil ESPHome. | Fait transiter les messages par un broker. |
| Expose les entités ESPHome dans Home Assistant. | Permet à plusieurs clients de publier ou de s'abonner à des topics. |
| Est généralement le choix recommandé pour l'intégration ESPHome–Home Assistant. | Est utile lorsqu'un appareil ou un programme doit échanger des messages MQTT personnalisés. |

Une configuration peut conserver `api:` et ajouter `mqtt:`. Ajouter MQTT pour un exercice ne signifie donc pas qu'il faut remplacer ou supprimer l'intégration ESPHome déjà fonctionnelle dans Home Assistant.

## Références

* [MQTT Client Component — documentation ESPHome](https://esphome.io/components/mqtt/)
* [API native ESPHome](https://esphome.io/components/api/)
* [Introduction à MQTT et Home Assistant](176_introduction_mqtt_home_assistant.md)
