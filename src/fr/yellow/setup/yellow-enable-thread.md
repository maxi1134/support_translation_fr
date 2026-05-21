---
zendesk:
  article_id: 25742476767517
  name: Passer de Zigbee à Thread
  description: Comment passer de Zigbee à Thread sur Home Assistant Yellow
  position: 40
  labels: yellow, setup, Thread
---

Instructions pas à pas pour configurer le Home Assistant Yellow pour la prise en charge Thread alors que vous l'utilisiez précédemment pour Zigbee. L'adaptateur Thread vous permet de connecter à votre réseau des appareils basés sur Thread, tels que les appareils Matter-over-Thread.

Ce guide concerne le passage de Zigbee à Thread sur la puce radio intégrée du Yellow. Si votre objectif est de continuer à utiliser Zigbee tout en ajoutant Thread, vous pouvez utiliser un adaptateur externe pour Thread, comme le [Home Assistant Connect&nbsp;ZBT-1](https://www.home-assistant.io/connectzbt1) (en anglais).

## Conditions préalables

Ce guide suppose que vous disposez de la configuration suivante :

{% steps %}
{% prereq %}
{% image "/static/img/yellow/yellow-zha-setup.png" "Capture d'écran de la carte d'intégration Zigbee" %}
{% stepContent %}

- Home Assistant Yellow en fonctionnement.
- Installation Home Assistant OS.
- Prise en charge multiprotocole désactivée : consultez la procédure [Désactiver la prise en charge multiprotocole](/hc/fr/articles/25744235797661).
- **Important :** ce guide installe un firmware qui ne prend en charge que Thread ! Vous ne pourrez plus contrôler vos appareils Zigbee avec cet adaptateur après l'installation du firmware Thread. Selon que vous souhaitez conserver votre réseau Zigbee (sur un autre appareil) ou non, suivez les étapes de l'un des scénarios suivants :
  - **Scénario 1 : vous souhaitez conserver le réseau Zigbee** : si vous utilisez votre Yellow pour faire fonctionner un réseau Zigbee, [migrez votre réseau Zigbee](https://www.home-assistant.io/integrations/zha/#migrating-to-a-new-zigbee-coordinator-adapter-inside-zha) (en anglais) vers un autre adaptateur. Sinon, si vous supprimez le réseau Zigbee, même en le reconfigurant, toutes les personnalisations de vos entités seront perdues.
  - **Scénario 2 : vous n'avez plus besoin du réseau Zigbee** : si vous utilisez votre Yellow pour faire fonctionner un réseau Zigbee dont vous n'avez plus besoin, suivez ces étapes pour retirer ZHA de la liste des intégrations :

    1. Allez dans [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/).
    2. Sélectionnez la carte de l'intégration **Zigbee Home Assistant**.
    3. Sélectionnez le menu à trois points en regard de **Home Assistant Yellow** et choisissez **Supprimer**.

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Activer la prise en charge Thread dédiée

{% steps %}

{% step "Configurer le Yellow pour la prise en charge Thread" %}
{% image "/static/img/yellow/configure_yellow.png" "Configurer le Yellow pour la prise en charge Thread sur la page matériel du Yellow" %}
{% stepContent %}

1. Allez dans [**Paramètres** > **Système** > **Matériel**](https://my.home-assistant.io/redirect/hardware/).
2. Sélectionnez **Configurer**.
3. Sélectionnez **Basculer entre les firmwares Zigbee et Thread**.

{% endstepContent %}
{% endstep %}

{% step "Sélectionner le firmware Thread" %}
{% image "/static/img/yellow/pick_firmware_thread.png" "Boîte de dialogue pour choisir le firmware" %}
{% stepContent %}

1. Sous **Choisir votre protocole**, sélectionnez **Use as Thread adapter** (Utiliser comme adaptateur Thread).
   - **Résultat** : l'application **OpenThread Border Router** est installée.
   - La boîte de dialogue vous informe que votre Yellow agit maintenant comme un routeur de bordure OpenThread. Sélectionnez **Soumettre**.
2. Ensuite, sélectionnez **Finish** (Terminer).

{% endstepContent %}
{% endstep %}

{% step "Localiser l'intégration Thread" %}
{% image "/static/img/yellow/otbr_thread_integrations.png" "Cartes d'intégration OpenThread Border Router et Thread sur la page des intégrations" %}
{% stepContent %}

- Allez dans [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/).
- Vous devriez maintenant voir les intégrations **OpenThread Border Router** et **Thread**.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Home Assistant Connect&nbsp;ZBT-1](https://www.home-assistant.io/connectzbt1) (en anglais)
- [Documentation de l'intégration Thread](https://www.home-assistant.io/integrations/thread/) (en anglais)
- [À propos des options de firmware](/hc/fr/articles/25616122309405)
- [Désactiver la prise en charge multiprotocole](/hc/fr/articles/25744235797661)
- [Migrer votre réseau Zigbee](https://www.home-assistant.io/integrations/zha/#migrating-to-a-new-zigbee-coordinator-adapter-inside-zha) (en anglais)
