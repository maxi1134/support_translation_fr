---
zendesk:
  article_id: 31347057208989
  name: Passer de Zigbee à Thread sur Home Assistant Connect ZBT-2
  position: 20
  labels: connect-zbt-2, getting-started
productName: "Home Assistant Connect&nbsp;ZBT-2"
---

Ce guide vous montre comment utiliser le {{ productName }} comme adaptateur Thread dédié alors que vous l'utilisiez auparavant pour Zigbee. L'adaptateur Thread vous permet de connecter à votre réseau des appareils basés sur Thread, tels que les appareils Matter-over-Thread.

## Conditions préalables

{% steps %}
{% prereq %}
{% image "/static/img/connect-zbt-2/connect-zbt-2-zha-setup.png" "Capture d'écran de la page de l'intégration Zigbee" %}
{% stepContent %}

- {{ productName }} connecté.
- Installation [Home Assistant Operating System](https://www.home-assistant.io/docs/glossary/#home-assistant-operating-system) (en anglais).
- Vous utilisez actuellement le {{ productName }} comme adaptateur Zigbee, mais souhaitez désormais l'utiliser comme adaptateur Thread.
- **Important :** ce guide installe un firmware qui ne prend en charge que Thread ! Vous ne pourrez plus contrôler vos appareils Zigbee avec cet adaptateur après l'installation du firmware Thread. Selon que vous souhaitez conserver votre réseau Zigbee (sur un autre appareil) ou non, suivez les étapes de l'un des scénarios suivants :
  - **Scénario 1 : vous souhaitez conserver le réseau Zigbee** : si vous utilisez votre {{ productName }} existant pour exécuter un réseau Zigbee, [migrez votre réseau Zigbee](/hc/fr/articles/26123655295261) vers un autre contrôleur. Sinon, si vous supprimez le réseau Zigbee, même en le reconfigurant, toutes les personnalisations de vos entités seront perdues.
  - **Scénario 2 : vous n'avez plus besoin du réseau Zigbee** : si vous utilisez votre {{ productName }} existant pour exécuter un réseau Zigbee dont vous n'avez plus besoin, suivez ces étapes pour retirer ZHA de la liste des intégrations :

    1. Allez dans [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/).
    2. Sélectionnez la carte de l'intégration **Zigbee Home Assistant**.
    3. Sélectionnez le menu à trois points en regard de **{{ productName }}** et choisissez **Supprimer**.

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Pour passer de la prise en charge Zigbee à la prise en charge Thread

{% steps %}
{% step "Sélectionner le firmware Thread" %}
{% image "/static/img/connect-zbt-2/zbt-2-switch-to-thread.png" "Sélectionner le firmware Thread" %}
{% stepContent %}

1. Allez dans [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/).
2. Sélectionnez la carte de l'intégration **{{ productName }}**.
3. Sélectionnez la roue dentée à droite de **{{ productName }}**.
4. Sélectionnez **Use as Thread adapter** (Utiliser comme adaptateur Thread).
   - **Résultat** : cette action installe l'application **OpenThread Border Router**, qui vous permet de connecter des appareils Matter-over-Thread.
5. Lorsque vous y êtes invité, sélectionnez **Finish** (Terminer).
   - L'installation du firmware est maintenant terminée.

{% endstepContent %}
{% endstep %}

{% step "Consulter les réseaux Thread" %}
{% image "/static/img/connect-zbt-1/zbt-thread-network.png" "Localiser les intégrations Thread" %}
{% stepContent %}

1. Allez dans [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/).
   - Vous voyez maintenant les intégrations **OpenThread Border Router** et **Thread**.
2. Sélectionnez l'intégration **Thread**, puis la roue dentée.
   - Vous voyez maintenant un **Home Assistant OpenThread Border Router**.
   - Vous pourriez aussi voir d'autres réseaux Thread provenant d'autres routeurs de bordure chez vous.
   - Consultez la documentation Thread pour en savoir plus [sur les différents réseaux Thread](https://www.home-assistant.io/integrations/thread/#about-different-thread-networks) (en anglais) ou [sur les routeurs de bordure Thread](https://www.home-assistant.io/integrations/thread/#about-thread-border-routers) (en anglais).
   - Vous pouvez maintenant [ajouter vos appareils Thread à Home Assistant](https://www.home-assistant.io/integrations/thread/#adding-a-thread-based-device-to-home-assistant) (en anglais).

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Ajouter vos appareils Thread à Home Assistant](https://www.home-assistant.io/integrations/thread/#adding-a-thread-based-device-to-home-assistant) (en anglais)
- [À propos des différents réseaux Thread](https://www.home-assistant.io/integrations/thread/#about-different-thread-networks) (en anglais)
- [À propos des routeurs de bordure Thread](https://www.home-assistant.io/integrations/thread/#about-thread-border-routers) (en anglais)
- [Faire de Home Assistant votre premier réseau Thread](https://www.home-assistant.io/integrations/thread/#to-make-home-assistant-your-first-thread-network) (en anglais)
