# 156. Introduction à MQTT et Home Assistant {#chapitre-introduction_mqtt_home_assistant}

## 156.1 Le principe de MQTT

MQTT est un protocole léger de messagerie qui permet à des appareils et à des logiciels d'échanger des messages par l'intermédiaire d'un **broker** (courtier ou agent MQTT). Les clients MQTT se connectent au broker; ils n'ont pas besoin de connaître directement les autres clients.

Un client peut publier un message sur un **topic** (sujet) et d'autres clients peuvent s'abonner à ce topic. Le broker transmet alors le message aux clients abonnés.

```text
ESP32 ── publie un message ──> broker MQTT ── transmet ──> Home Assistant
```

Par exemple, l'ESP32 peut publier `bonjour` sur `oc1/demo/salutation`. Home Assistant, s'il écoute ce topic sur le même broker, reçoit le message.

* Le **broker** reçoit les publications et les distribue. Il peut aussi appliquer des règles d'accès.
* Le **topic** identifie le sujet du message, par exemple `oc1/demo/salutation`. Les noms sont sensibles aux majuscules et minuscules; utiliser des niveaux séparés par `/`, sans espaces ni accents.
* Le **payload** est le contenu du message. Il peut être une simple chaîne ou une structure comme un objet JSON.
* Le client **publieur** envoie le message; le client **abonné** écoute un ou plusieurs topics.

Les topics n'ont pas besoin d'être créés à l'avance : le publieur et les abonnés doivent simplement utiliser le même nom. Le broker peut conserver certains messages (option *retain*), ou assurer différents niveaux de confirmation de livraison (QoS). Pour une commande ponctuelle ou un signal de nouvelle question, on évite généralement de conserver le message : un appareil qui se reconnecte ne doit pas recevoir un ancien ordre comme s'il était nouveau.

## 156.2 Utiliser le broker existant dans Home Assistant

Pour le cours, le broker MQTT est déjà disponible. Il n'est pas nécessaire d'en installer un autre. Home Assistant et les appareils ESPHome doivent utiliser les mêmes coordonnées de broker; selon la configuration, le broker exige aussi un nom d'utilisateur et un mot de passe.

Dans Home Assistant, vérifier que l'intégration MQTT est configurée et connectée au broker fourni. Les outils MQTT de Home Assistant permettent notamment d'écouter un topic et d'y publier un message de test. Pour une procédure détaillée et les écrans de l'interface, consulter [MQTT dans les notes de cours](121_mqtt.md#fiche-client_mqtt_dans_home_assistant) et [publication et abonnement MQTT avec Home Assistant](121_mqtt.md#fiche-publication_et_abonnement_mqtt_avec_home_assistant).

### Vérification guidée

1. Dans Home Assistant, ouvrir l'outil d'écoute MQTT et s'abonner à `oc1/demo/salutation`.
1. Publier le payload `bonjour` sur `oc1/demo/salutation`.
1. Vérifier que le message `bonjour` apparaît dans l'écouteur.
1. Essayer un deuxième topic, par exemple `oc1/demo/etat`, et observer qu'un client abonné au premier topic ne reçoit pas les publications du second.

Cet essai valide le broker et les échanges MQTT, sans créer d'appareil ni d'entité Home Assistant. Pour qu'un message soit reçu, le client doit être connecté au bon broker et abonné au topic exact. Une faute de frappe dans le nom du topic suffit à séparer les échanges.

## 156.3 Utiliser MQTT Explorer sous Windows

[MQTT Explorer](https://mqtt-explorer.com/) est un client graphique pour MQTT. Il permet de visualiser les topics sous forme d'arborescence, d'écouter les publications et d'en envoyer. C'est un outil de diagnostic indépendant de Home Assistant.

1. Télécharger l'installateur Windows depuis la [page des versions de MQTT Explorer](https://github.com/thomasnordquist/MQTT-Explorer/releases), puis installer et ouvrir l'application.
1. Créer une connexion en indiquant l'adresse et le port du broker fournis pour le cours. Ajouter le nom d'utilisateur et le mot de passe si le broker les exige; ne pas utiliser `localhost` à moins que le broker se trouve sur le même ordinateur.
1. Se connecter au broker. L'arborescence affiche les topics reçus par MQTT Explorer; elle se remplit quand des clients publient des messages.
1. Pour vérifier l'échange, s'abonner à `oc1/#`, puis publier le payload `bonjour` sur `oc1/demo/salutation`. Le message doit apparaître dans l'arborescence. Le caractère `#` permet d'écouter les topics sous `oc1/`.

Utiliser les paramètres de connexion du cours, et ne pas publier de mot de passe, de clé API ou d'autre secret. Pour tester avec un topic précis, il suffit aussi de s'abonner à son nom exact, par exemple `oc1/demo/salutation`.

## 156.4 MQTT et l'intégration native ESPHome

MQTT est un protocole de messagerie générique : ESPHome peut s'en servir pour envoyer des valeurs ou recevoir des commandes destinées à ses composants. Il ne faut pas le confondre avec l'API native ESPHome, qui est le moyen habituel pour connecter un appareil ESPHome à Home Assistant et y exposer ses entités.

Les deux mécanismes peuvent être utilisés ensemble. Dans l'exercice du jeu-questionnaire, l'application du professeur et les montages ESP32 échangent des messages MQTT pour transmettre les réponses et le signal de nouvelle question. Le fonctionnement de base de l'appareil ESPHome avec Home Assistant peut continuer à utiliser l'API native.

!!! warning

    Les topics et payloads sont accessibles aux clients autorisés sur le broker. Ne jamais publier de mot de passe, de clé API ou d'autre secret dans un message MQTT. Utiliser uniquement le broker fourni pour l'exercice.

## Références

* [MQTT dans les notes de cours](121_mqtt.md)
* [MQTT dans Home Assistant](https://www.home-assistant.io/integrations/mqtt/)
* [MQTT Client Component d'ESPHome](https://esphome.io/components/mqtt/)
