---
zendesk:
  article_id: 31373831675933
  name: Passer de la prise en charge Thread à Zigbee sur Home Assistant Connect ZBT-1
  position: 60
  labels: connect-zbt-1, thread
productName: Home Assistant Connect&nbsp;ZBT-1
---

Ce guide vous montre comment utiliser le {{ productName }} comme adaptateur Zigbee dédié lorsque vous l'avez précédemment utilisé pour Thread.

## Prérequis

{% steps %}
{% prereq %}
{% image "/static/img/connect-zbt-1/zbt-thread-preferred-network.png" "Capture d'écran montrant la page du réseau Thread" %}
{% stepContent %}

- {{ productName }} connecté.
- [Installation de Home Assistant Operating System](https://www.home-assistant.io/docs/glossary/#home-assistant-operating-system) (en anglais).
- Vous utilisez actuellement {{ productName }} comme adaptateur Thread, mais souhaitez désormais l'utiliser comme adaptateur Zigbee.

- **Important :** en suivant ce guide, vous installerez un firmware qui ne prend en charge que Zigbee ! Vous ne pourrez plus contrôler vos appareils Thread avec cet adaptateur après l'installation du firmware Zigbee. Selon que vous souhaitez conserver votre réseau Thread (sur un autre appareil) ou non, suivez les étapes de l'un des scénarios suivants :
  - **Scénario 1 : vous souhaitez conserver le réseau Thread** : si vous utilisez votre {{ productName }} existant comme routeur de bordure pour exploiter un réseau Thread, ajoutez un autre routeur de bordure. Sinon, vous perdrez votre réseau Thread.
  - **Scénario 2 : vous n'avez plus besoin du réseau Thread** : si vous utilisez votre {{ productName }} existant comme routeur de bordure pour exploiter un réseau Thread et que vous n'en avez plus besoin, suivez ces étapes pour désinstaller l'application **OpenThread Border Router** :

    1. Accédez à **Paramètres** > **Applications**.
    2. Sélectionnez l'application **OpenThread Border Router** et choisissez **Désinstaller**.

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Pour passer de la prise en charge Thread à Zigbee

{% steps %}
{% step "Sélectionner le firmware Zigbee" %}
{% image "/static/img/connect-zbt-1/zbt-use-as-zigbee-adapter.png" "Sélectionner Utiliser comme adaptateur Zigbee" %}
{% stepContent %}

1. Accédez à [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/).
2. Sélectionnez la carte d'intégration **{{ productName }}**.
3. Sélectionnez la roue dentée derrière **{{ productName }}**.
4. Sélectionnez **Use as Zigbee adapter**.
   - Sélectionnez ensuite **Recommended installation**.

{% endstepContent %}
{% endstep %}

{% step "Ajouter l'adaptateur à une zone" %}
{% image "/static/img/connect-zbt-1/zbt-thread-add-to-area.png" "Ajouter à une zone" %}
{% stepContent %}

1. Lorsque vous y êtes invité, ajoutez l'adaptateur à une zone.
2. Ensuite, sélectionnez **Finish**.

{% endstepContent %}
{% endstep %}

{% step "Visualiser l'intégration Zigbee" %}
{% image "/static/img/connect-zbt-1/zbt-1-zha-discovered.png" "Repérer les intégrations Zigbee" %}
{% stepContent %}

1. Accédez à [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/).
   - Vous devriez maintenant voir l'intégration **Zigbee Home Automation**.
2. Vous pouvez maintenant [ajouter vos appareils Zigbee à Home Assistant](https://www.home-assistant.io/integrations/zha/#adding-devices) (en anglais).

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Désactiver la prise en charge multiprotocole](/hc/fr/articles/26124969612445)
- [Ajouter des appareils Zigbee à Home Assistant](https://www.home-assistant.io/integrations/zha/#adding-devices) (en anglais)
