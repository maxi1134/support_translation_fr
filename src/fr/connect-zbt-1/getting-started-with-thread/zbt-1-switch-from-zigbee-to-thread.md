---
zendesk:
  article_id: 26124710072861
  name: Passer de la prise en charge Zigbee à Thread sur Home Assistant Connect ZBT-1
  position: 10
  labels: connect-zbt-1, thread
productName: "Home Assistant Connect&nbsp;ZBT-1"
---

Ce guide vous montre comment utiliser le {{ productName }} comme adaptateur Thread dédié lorsque vous l'avez précédemment utilisé pour Zigbee. L'adaptateur Thread vous permet de connecter des appareils Thread, tels que des appareils Matter-over-Thread, à votre réseau.

## Prérequis

{% steps %}
{% prereq %}
{% image "/static/img/connect-zbt-1/connect-zbt-1-zha-setup.png" "Capture d'écran montrant la page d'intégration Zigbee" %}
{% stepContent %}

- {{ productName }} connecté.
- [Installation de Home Assistant Operating System](https://www.home-assistant.io/docs/glossary/#home-assistant-operating-system) (en anglais).
- Vous utilisez actuellement {{ productName }} comme adaptateur Zigbee, mais souhaitez désormais l'utiliser comme adaptateur Thread.
- Le mode Multiprotocole n'est pas activé. S'il l'est, désactivez-le en suivant la procédure de [désactivation de la prise en charge multiprotocole](/hc/fr/articles/26124969612445).
- **Important :** ce guide installe un firmware qui ne prend en charge que Thread ! Vous ne pourrez plus contrôler vos appareils Zigbee avec cet adaptateur après l'installation du firmware Thread. Selon que vous souhaitez conserver votre réseau Zigbee (sur un autre appareil) ou non, suivez les étapes de l'un des scénarios suivants :
  - **Scénario 1 : vous souhaitez conserver le réseau Zigbee** : si vous utilisez votre {{ productName }} existant pour exploiter un réseau Zigbee, [migrez votre réseau Zigbee](/hc/fr/articles/26123655295261) vers un autre contrôleur. Sinon, si vous supprimez le réseau Zigbee, même en le reconfigurant, toutes vos personnalisations d'entités seront perdues.
  - **Scénario 2 : vous n'avez plus besoin du réseau Zigbee** : si vous utilisez votre {{ productName }} existant pour exploiter un réseau Zigbee et que vous n'en avez plus besoin, suivez ces étapes pour retirer ZHA de la liste des intégrations :

    1. Accédez à [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/).
    2. Sélectionnez la carte d'intégration **Zigbee Home Assistant**.
    3. Sélectionnez le menu à trois points derrière **{{ productName }}** et choisissez **Supprimer**.

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Pour passer de la prise en charge Zigbee à Thread

{% steps %}
{% step "Sélectionner le firmware Thread" %}
{% image "/static/img/connect-zbt-1/zbt-switch-to-thread.png" "Sélectionner le firmware Thread" %}
{% stepContent %}

1. Accédez à [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/).
2. Sélectionnez la carte d'intégration **{{ productName }}**.
3. Sélectionnez la roue dentée derrière **{{ productName }}**.
4. Sélectionnez **Use as Thread adapter**.
   - **Résultat** : cela installe l'application **OpenThread Border Router** qui vous permet de connecter des appareils Matter-over-Thread.

{% endstepContent %}
{% endstep %}

{% step "Ajouter l'adaptateur à une zone" %}
{% image "/static/img/connect-zbt-1/zbt-thread-add-to-area.png" "Sélectionner le firmware Thread" %}
{% stepContent %}

1. Lorsque vous y êtes invité, ajoutez l'adaptateur à une zone.
2. Ensuite, sélectionnez **Finish**.

{% endstepContent %}
{% endstep %}

{% step "Visualiser les réseaux Thread" %}
{% image "/static/img/connect-zbt-1/zbt-thread-network.png" "Repérer les intégrations Thread" %}
{% stepContent %}

1. Accédez à [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/).
   - Vous devriez maintenant voir les intégrations **OpenThread Border Router** et **Thread**.
2. Sélectionnez l'intégration **Thread**, puis sélectionnez la roue dentée.
   - Vous verrez maintenant un **Home Assistant OpenThread Border Router**.
   - Vous pouvez également voir d'autres réseaux Thread provenant d'autres routeurs de bordure dans votre domicile.
   - Consultez la documentation Thread pour en savoir plus [sur les différents réseaux Thread](https://www.home-assistant.io/integrations/thread/#about-different-thread-networks) (en anglais) ou [sur les routeurs de bordure Thread](https://www.home-assistant.io/integrations/thread/#about-thread-border-routers) (en anglais).
   - Vous pouvez maintenant [ajouter vos appareils Thread à Home Assistant](https://www.home-assistant.io/integrations/thread/#adding-a-thread-based-device-to-home-assistant) (en anglais).

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Désactiver la prise en charge multiprotocole](/hc/fr/articles/26124969612445)
- [Migrer votre réseau Zigbee](/hc/fr/articles/26123655295261)
