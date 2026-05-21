---
zendesk:
  article_id: 25619376817053
  name: Google Assistant
  position: 20
  labels: cloud
---

L'intégration Google Assistant permet aux utilisateurs de contrôler les entités Home Assistant depuis Google Home. Vous pouvez ensuite dire des choses comme « Ok Google, allume la lumière de la cuisine » pour piloter votre Home Assistant local.

Pour contrôler les entités Home Assistant depuis Google Home, suivez ces étapes :

1. [Configurez Home Assistant Cloud](/hc/fr/articles/25649130769949)
1. Dans [**Paramètres** > **Assistant vocal**](https://my.home-assistant.io/redirect/voice_assistants/), activez **Google Assistant**.
   <img src="/static/img/cloud/google-assistant-enable.png" alt="Activer Google Assistant">
1. Dans l'onglet **Exposer**, exposez au moins une entité à Google.

   - Ouvrez l'onglet **Exposer**.

     <img src="/static/img/cloud/assistant-expose-05.png" alt="Ouvrir l'onglet Exposer">

   - Sélectionnez l'entité que vous souhaitez pouvoir contrôler via Google Assistant.

     <img src="/static/img/cloud/assistant-expose-06.png" alt="Sélectionner les entités à exposer à Google Assistant">

   - Activez Google Assistant.

     <img src="/static/img/cloud/assistant-expose-07.png" alt="Activer Google Assistant">

     - L'icône Google Assistant est désormais visible dans la colonne **Assistants**.

        <img src="/static/img/cloud/assistant-expose-08.png" alt="Exposer les entités : l'icône Google Assistant est désormais visible">

1. Activez la skill Home Assistant Smart Home pour Google Assistant.
   - Si vous disposez d'un appareil Google Home, utilisez l'application Google Home.
     - Sélectionnez l'icône plus en haut à gauche, puis **Configurer un appareil**, puis **Fonctionne avec Google**.
     - Recherchez **Home Assistant Cloud by Nabu Casa** et ajoutez-la.
   - Si vous n'avez qu'un téléphone portable, lancez Google Assistant et sélectionnez le menu à trois points.
     - Sous **Paramètres**, vous trouverez **Contrôle de la maison**.
     - Vous pourrez y ajouter **Home Assistant Cloud by Nabu Casa** à l'aide de l'option **Ajouter des appareils**.
   - Dépannage : si, après avoir ajouté **Home Assistant Cloud by Nabu Casa**, le message _Aucun appareil compatible n'a été trouvé dans votre Home Assistant Cloud by Nabu Casa_ s'affiche, cela signifie qu'aucune entité n'a été exposée à Google Assistant. Recommencez l'étape d'exposition des entités.

## Domaines disponibles

Actuellement, les domaines suivants sont utilisables avec Google Assistant. Ils sont listés avec leurs types par défaut :

- [Alarm Control Panel](https://www.home-assistant.io/integrations/alarm_control_panel/) (en anglais) (armer/désarmer)
- [Button](https://www.home-assistant.io/integrations/button/) (en anglais) (scène)
- [Camera](https://www.home-assistant.io/integrations/camera/) (en anglais) (diffusion en continu, nécessite une caméra compatible)
- [Climate](https://www.home-assistant.io/integrations/climate/) (en anglais) (consigne de température, hvac_mode)
- [Cover](https://www.home-assistant.io/integrations/cover/) (en anglais) (marche/arrêt/définir la position)
- [Fan](https://www.home-assistant.io/integrations/fan/) (en anglais) (marche/arrêt/pourcentage de vitesse/mode préréglé)
- [Group](https://www.home-assistant.io/integrations/group/) (en anglais) (marche/arrêt)
- [Humidifier](https://www.home-assistant.io/integrations/humidifier/) (en anglais) (consigne d'humidité/marche/arrêt/mode)
- [Input boolean](https://www.home-assistant.io/integrations/input_boolean/) (en anglais) (marche/arrêt)
- [Input button](https://www.home-assistant.io/integrations/input_button/) (en anglais)
- [Input select](https://www.home-assistant.io/integrations/input_select/) (en anglais) (option/réglage/mode/valeur)
- [Light](https://www.home-assistant.io/integrations/light/) (en anglais) (marche/arrêt/luminosité/couleur RGB/température de couleur)
- [Lock](https://www.home-assistant.io/integrations/lock/) (en anglais)
- [Media player](https://www.home-assistant.io/integrations/media_player/) (en anglais) (marche/arrêt/réglage du volume (via set volume)/source (via set input source)/contrôle de la lecture)
- [Scene](https://www.home-assistant.io/integrations/scene/) (en anglais) (on)
- [Script](https://www.home-assistant.io/integrations/script/) (en anglais) (on)
- [Select](https://www.home-assistant.io/integrations/select/) (en anglais)
- [Sensor](https://www.home-assistant.io/integrations/sensor/) (en anglais) (consigne de température pour les capteurs de température et consigne d'humidité pour les capteurs d'humidité)
- [Switch](https://www.home-assistant.io/integrations/switch/) (en anglais) (marche/arrêt)
- [Vacuum](https://www.home-assistant.io/integrations/vacuum/) (en anglais) (station d'accueil/démarrer/arrêter/pause)

<div class="alert alert-primary">
Certains de ces appareils peuvent ne pas s'afficher correctement dans l'application Google Home, comme les lecteurs multimédia ; les commandes vocales fonctionnent néanmoins.
</div>

### Appareils sécurisés

Un appareil sécurisé ne peut pas être ouvert par Google Assistant à moins qu'un `secure_devices_pin` ne soit configuré. Les domaines suivants couvrent les appareils sécurisés : `lock`, `alarm_control_panel` et `covers` avec les types d'appareils `garage` et `door`.

Pour autoriser l'ouverture, définissez `secure_devices_pin` sur une valeur et vous serez invité à la communiquer oralement lors de l'ouverture de l'appareil. La fermeture et le verrouillage de ces appareils ne nécessitent pas de code PIN.

  <img src="/static/img/cloud/assistant-secure-devices-01.png" alt="Home Assistant exposer les appareils : appareil sécurisé">

Pour Alarm Control Panel, si un code est défini, il doit être identique à `secure_devices_pin`. Si `code_arm_required` est défini sur `false`, le système s'armera sans demander le code PIN.

### Sources des lecteurs multimédia

Les sources des lecteurs multimédia sont envoyées via la fonctionnalité Modes dans Google Assistant.
Il existe actuellement une limitation de cette fonctionnalité qui requiert un ensemble de paramètres codés en dur. De ce fait, seules les sources [listées ici](https://developers.google.com/actions/reference/smarthome/traits/modes) sont utilisables avec cette fonctionnalité.
Un exemple de commande serait : « Hey Google, change la source d'entrée pour TV sur Living Room Receiver »

### Les appareils n'apparaissent pas pour tous les utilisateurs ?

Certains appareils, tels que `scene` ou `script`, doivent être affectés à une `area` (zone) avant que d'autres membres d'un foyer Google Home partagé puissent les utiliser. En effet, les membres d'un foyer Google Home partagé ne peuvent pas voir les appareils non affectés à une pièce (_à moins_ qu'ils ne soient l'utilisateur ayant lié le service à Google Home). Ce problème n'est pas immédiatement apparent, car les appareils `script` et `scene` ne sont pas visibles dans le tableau de bord principal de Google Home.

### Modes de fonctionnement Climate

Il n'existe pas de correspondance exacte 1-1 entre Home Assistant et Google Assistant pour les modes de fonctionnement disponibles.
Voici les modes actuellement disponibles :

- off
- heat
- cool
- heatcool
- fan-only
- dry
- eco
- auto

Après avoir configuré le cloud, si vous apportez des modifications aux appareils, par exemple en changeant le nom ou en ajoutant un nouvel appareil, dites simplement « Ok Google, synchronise mes appareils » pour que les changements soient pris en compte.

## Communication locale

Les appareils Google peuvent envoyer leurs commandes localement à Home Assistant. Cela permet à Google de répondre plus rapidement à vos commandes. Si une connexion locale n'est pas disponible, il bascule automatiquement vers le cloud.

Google Assistant envisagera d'envoyer les commandes localement à condition qu'elles ne concernent pas un [appareil sécurisé](#secure-devices).

Votre instance Home Assistant doit être connectée au même réseau que l'appareil Google Assistant auquel vous parlez. L'appareil Google Assistant découvrira votre instance Home Assistant via la découverte mDNS (diffusions UDP).

Votre instance Home Assistant ne doit pas être configurée pour utiliser un certificat SSL avec l'intégration HTTP ([documentation](https://www.home-assistant.io/integrations/http/) (en anglais)). Cela est nécessaire car l'appareil Google se connectera directement à l'adresse IP de votre installation Home Assistant et échouera s'il rencontre un certificat SSL non valide.

L'appareil Google doit toujours être connecté à Internet pour pouvoir synchroniser les entités via Home Assistant Cloud, obtenir les identifiants nécessaires à l'établissement d'une connexion locale et comme solution de repli pour les appareils sécurisés ou si votre instance Home Assistant ne peut pas être jointe.

## Configuration manuelle

Vous pouvez utiliser `configuration.yaml` pour configurer les entités présentées à Google Assistant et la manière dont elles sont exposées.
Si vous utilisez des filtres, comme dans l'exemple ci-dessous, les entités ne peuvent plus être exposées via l'interface utilisateur. Elles restent listées sous [**Paramètres** > **Assistant vocal**](https://my.home-assistant.io/redirect/voice_assistants/) > **Exposer**, mais apparaissent grisées.

```yml
# Example configuration.yaml entry configuring Google Assistant

cloud:
  google_actions:
    filter:
      include_entities:
        - light.kitchen
        - light.kitchen_left
      include_domains:
        - switch
      exclude_entities:
        - switch.outside
    entity_config:
      switch.kitchen:
        name: Custom Name for Google Assistant
        aliases:
          - bright lights
          - entry lights
        room: living room
```

## Variables de configuration

<pre>
<b>google_actions:</b>
  (map) (Facultatif) Options de configuration pour l'intégration Google Assistant.

  <b>filter:</b>
    (map) (Facultatif) description : filtres pour les entités à inclure/exclure de Google Assistant.
    <b>include_entities:</b>
      (list) (Facultatif) description : ID des entités à inclure.
    <b>include_domains:</b>
      (list) (Facultatif) Domaines à inclure.
    <b>exclude_entities:</b>
      (list) (Facultatif) ID des entités à exclure.
    <b>exclude_domains:</b>
      (list) (Facultatif) Domaines à exclure.

  <b>entity_config:</b>
    (map) (Facultatif) Configuration spécifique aux entités pour Google Assistant.
    <i>ENTITY_ID</i>:
      (map) (Facultatif) Entité à configurer.
      <b>name:</b>
        (string) (Facultatif) Nom de l'entité à afficher dans Google Assistant.
      <b>aliases:</b>
        (list) (Facultatif) Alias pouvant également être utilisés pour faire référence à cette entité.
      <b>room:</b>
        (string) (Facultatif) Indication à Google Assistant de la pièce dans laquelle se trouve cette entité.
</pre>
