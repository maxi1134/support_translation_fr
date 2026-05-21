---
zendesk:
  article_id: 25619363899677
  name: Configurer Amazon Alexa pour fonctionner avec Home Assistant
  position: 30
  labels: cloud
---

L'[intégration Alexa](https://www.home-assistant.io/integrations/alexa/) (en anglais) vous permet de contrôler les entités Home Assistant via la [skill Home Assistant Smart Home](https://www.home-assistant.io/integrations/alexa.smart_home/) (en anglais) pour Amazon Alexa. Vous pouvez ensuite dire des choses comme « Alexa, allume la lumière de la cuisine » pour piloter votre Home Assistant local.

## Prérequis

- Pour utiliser cette intégration, vous devez disposer d'un appareil compatible Amazon Alexa. Par exemple, un appareil de la gamme Amazon Echo.

- **Remarque** : la procédure ci-dessous s'applique à Home Assistant version 2023.5 et ultérieures.
  - Si vous utilisez une version antérieure, Amazon Alexa se trouve sous [**Home Assistant Cloud**](https://my.home-assistant.io/redirect/cloud/).

## Pour piloter les entités Home Assistant depuis Alexa

1. [Configurez Home Assistant Cloud](/hc/fr/articles/25649130769949).
2. Dans [**Paramètres** > **Assistant vocal**](https://my.home-assistant.io/redirect/voice_assistants/), activez **Alexa**.

   <img src="/static/img/cloud/alexa-enable.png" alt="Activer Alexa">

3. Dans l'onglet **Exposer**, exposez au moins une entité à Alexa.
   - Ouvrez l'onglet **Exposer**.

     <img src="/static/img/cloud/assistant-expose-05.png" alt="Ouvrir l'onglet Exposer">

   - Sélectionnez toutes les entités que vous souhaitez pouvoir contrôler via Alexa.

     <img src="/static/img/cloud/assistant-expose-06.png" alt="Sélectionner les entités à exposer à Alexa">

   - Sélectionnez **Exposer les entités**.
     **Résultat** : l'icône Alexa est désormais visible dans la colonne **Assistants**.

     <img src="/static/img/cloud/assistant-expose-08-a.png" alt="Exposer les entités : l'icône Alexa est désormais visible">

4. Activez la skill Home Assistant Smart Home via l'application Alexa.

   - Depuis l'application Alexa sur votre téléphone, accédez à **Skills & Games**.
   - Recherchez **Home Assistant** et ajoutez-la.</br>
       <details>
       <summary>La skill Home Assistant Smart Home est disponible sur plusieurs places de marché</summary>

     - [Place de marché AU](https://www.amazon.com.au/Home-Assistant/dp/B0772J1QKB)
     - [Place de marché BR](https://www.amazon.com.br/Home-Assistant/dp/B0772J1QKB)
     - [Place de marché CA](https://www.amazon.ca/Home-Assistant/dp/B0772J1QKB)
     - [Place de marché DE](https://www.amazon.de/Home-Assistant/dp/B0772J1QKB)
     - [Place de marché ES](https://www.amazon.es/Home-Assistant/dp/B0772J1QKB)
     - [Place de marché FR](https://www.amazon.fr/Home-Assistant/dp/B0772J1QKB)
     - [Place de marché GB](https://www.amazon.co.uk/Home-Assistant/dp/B0772J1QKB)
     - [Place de marché IN](https://www.amazon.in/Home-Assistant/dp/B0772J1QKB)
     - [Place de marché IT](https://www.amazon.it/Home-Assistant/dp/B0772J1QKB)
     - [Place de marché JP](https://www.amazon.co.jp/Home-Assistant/dp/B0772J1QKB)
     - [Place de marché MX](https://www.amazon.com.mx/Home-Assistant/dp/B0772J1QKB)
     - [Place de marché US](https://www.amazon.com/Home-Assistant/dp/B0772J1QKB)

       </details>

     **Résultat** : vous serez invité à associer votre compte Nabu Casa.

5. Une fois activée, demandez à Alexa de découvrir de nouveaux appareils : _Alexa, découvre de nouveaux appareils_.

<div class='videoWrapper'>
<iframe width="560" height="315" src="https://www.youtube.com/embed/PhWpnc-Pvko" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

## Liste des domaines disponibles

Actuellement, les domaines suivants sont utilisables avec Alexa :

- [Alarm Control Panel](https://www.home-assistant.io/integrations/alarm_control_panel/) (en anglais) (les panneaux de contrôle d'alarme ne doivent pas nécessiter de code d'armement)
- [Alert](https://www.home-assistant.io/integrations/alert/) (en anglais)
- [Automation](https://www.home-assistant.io/integrations/automation/) (en anglais) (activer/désactiver)
- [Binary sensor](https://www.home-assistant.io/integrations/binary_sensor/) (en anglais)
- [Camera](https://www.home-assistant.io/integrations/camera/) (en anglais)
- [Climate](https://www.home-assistant.io/integrations/climate/) (en anglais)
- [Cover](https://www.home-assistant.io/integrations/cover/) (en anglais)
- [Fan](https://www.home-assistant.io/integrations/fan/) (en anglais) (prend en charge marche/arrêt et réglage de la vitesse)
- [Group](https://www.home-assistant.io/integrations/group/) (en anglais)
- [Input boolean](https://www.home-assistant.io/integrations/input_boolean/) (en anglais)
- [Light](https://www.home-assistant.io/integrations/light/) (en anglais)
- [Lock](https://www.home-assistant.io/integrations/lock/) (en anglais) (verrouiller et déverrouiller, mais le déverrouillage n'est pas testé, Amazon ayant désactivé le déverrouillage pour le moment)
- [Media player](https://www.home-assistant.io/integrations/media_player/) (en anglais) (lecture, pause, arrêt, réglage du volume, ajustement du volume, piste suivante et précédente)
- [Scene](https://www.home-assistant.io/integrations/scene/) (en anglais)
- [Script](https://www.home-assistant.io/integrations/script/) (en anglais) (activer/désactiver)
- [Sensor](https://www.home-assistant.io/integrations/sensor/) (en anglais)
- [Switch](https://www.home-assistant.io/integrations/switch/) (en anglais)

## Configuration manuelle

Vous pouvez utiliser le fichier [`configuration.yaml`](https://www.home-assistant.io/docs/configuration/) (en anglais) pour configurer les entités présentées à Alexa et la manière dont elles sont exposées.

Si vous utilisez des filtres, comme dans l'exemple ci-dessous, les entités ne peuvent plus être exposées via l'interface utilisateur. Elles restent listées sous [**Paramètres** > **Assistant vocal**](https://my.home-assistant.io/redirect/voice_assistants/) > **Exposer**, mais apparaissent grisées.

```yml
# Example configuration.yaml entry configuring Alexa

cloud:
  alexa:
    filter:
      include_entities:
        - alarm_control_panel.house
        - light.kitchen
        - light.kitchen_left
      include_domains:
        - switch
        - alarm_control_panel
      exclude_entities:
        - switch.outside
    entity_config:
      light.kitchen:
        name: Custom Name for Alexa
        description: The light in the kitchen
      switch.stairs:
        display_categories: LIGHT
```

## Liste des variables de configuration

<pre>
<b>alexa:</b>
  (map) (Facultatif) Options de configuration pour l'intégration Amazon Alexa.

  <b>filter:</b>
    (map) (Facultatif) description : filtres pour les entités à inclure/exclure d'Alexa.
    <b>include_entities:</b>
      (list) (Facultatif) description : ID des entités à inclure.
    <b>include_domains:</b>
      (list) (Facultatif) Domaines à inclure.
    <b>exclude_entities:</b>
      (list) (Facultatif) ID des entités à exclure.
    <b>exclude_domains:</b>
      (list) (Facultatif) Domaines à exclure.

  <b>entity_config:</b>
    (map) (Facultatif) Configuration spécifique aux entités pour Alexa.
    <i>ENTITY_ID</i>:</b>
      (map) (Facultatif) Entité à configurer.
      <b>name:</b>
        (string) (Facultatif) Nom de l'entité à afficher dans Alexa.
      <b>description:</b>
        (string) (Facultatif) Description de l'entité à afficher dans Alexa.
      <b>display_categories:</b>
        (string) (Facultatif) Catégorie d'affichage à utiliser dans Alexa. <a href="https://developer.amazon.com/docs/device-apis/alexa-discovery.html#display-categories">Catégories disponibles</a>
</pre>

## Sujets connexes

- [Intégration Alexa](https://www.home-assistant.io/integrations/alexa/) (en anglais)
- [Skill Home Assistant Smart Home](https://www.home-assistant.io/integrations/alexa.smart_home/) (en anglais)
- [Configurer Home Assistant Cloud](/hc/fr/articles/25649130769949)
