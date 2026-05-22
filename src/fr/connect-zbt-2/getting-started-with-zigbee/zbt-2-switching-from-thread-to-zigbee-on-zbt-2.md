---
zendesk:
  article_id: 31494482596125
  name: Passer de Thread à Zigbee sur Home Assistant Connect ZBT-2
  position: 50
  labels: connect-zbt-2, getting-started
productName: Home Assistant Connect&nbsp;ZBT-2
---

Ce guide vous montre comment utiliser le {{ productName }} comme adaptateur Zigbee dédié alors que vous l'utilisiez auparavant pour Thread.

## Conditions préalables

{% steps %}
{% prereq %}
{% image "/static/img/connect-zbt-1/zbt-thread-preferred-network.png" "Capture d'écran montrant la page du réseau Thread" %}
{% stepContent %}

- {{ productName }} connecté.
- Installation [Home Assistant Operating System](https://www.home-assistant.io/docs/glossary/#home-assistant-operating-system) (en anglais).
- Vous utilisez actuellement le {{ productName }} comme adaptateur Thread, mais souhaitez désormais l'utiliser comme adaptateur Zigbee.

- **Important :** en suivant ce guide, vous installerez un firmware qui ne prend en charge que Zigbee ! Vous ne pourrez plus contrôler vos appareils Thread avec cet adaptateur après l'installation du firmware Zigbee. Selon que vous souhaitez conserver votre réseau Thread (sur un autre appareil) ou non, suivez les étapes de l'un des scénarios suivants :
  - **Scénario 1 : vous souhaitez conserver le réseau Thread** : si vous utilisez votre {{ productName }} existant comme routeur de bordure pour faire fonctionner un réseau Thread, ajoutez un autre routeur de bordure. Sinon, vous perdrez votre réseau Thread.
  - **Scénario 2 : vous n'avez plus besoin du réseau Thread** : si vous utilisez votre {{ productName }} existant comme routeur de bordure pour faire fonctionner un réseau Thread dont vous n'avez plus besoin, suivez ces étapes pour désinstaller l'application **OpenThread Border Router** :

    1. Allez dans **Paramètres** > **Modules complémentaires**.
    2. Sélectionnez l'application **OpenThread Border Router** et choisissez **Désinstaller**.

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Pour passer de la prise en charge Thread à la prise en charge Zigbee

{% steps %}
{% step "Sélectionner le firmware Zigbee" %}
{% image "/static/img/connect-zbt-2/zbt-2-use-as-zigbee-adapter.png" "Sélectionner « Use as Zigbee adapter »" %}
{% stepContent %}

1. Allez dans [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/).
2. Sélectionnez la carte de l'intégration **{{ productName }}**.
3. Sélectionnez la roue dentée à droite de **{{ productName }}**.
4. Sélectionnez **Use as Zigbee adapter** (Utiliser comme adaptateur Zigbee).
   - Puis sélectionnez **Recommended installation** (Installation recommandée).
5. Une fois l'installation du firmware terminée, sélectionnez **Finish** (Terminer).

{% endstepContent %}
{% endstep %}

{% step "Ajouter l'intégration Zigbee" %}
{% image "/static/img/connect-zbt-2/zbt-2-zha-add-integration.png" "Localiser les intégrations Zigbee" %}
{% stepContent %}

1. Allez dans [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/).
2. Dans la section **Découverts**, trouvez l'intégration **Zigbee Home Automation** et sélectionnez **Ajouter**.
3. Vous pouvez maintenant [ajouter vos appareils Zigbee à Home Assistant](https://www.home-assistant.io/integrations/zha/#adding-devices) (en anglais).

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Ajouter des appareils Zigbee à Home Assistant](https://www.home-assistant.io/integrations/zha/#adding-devices) (en anglais)
