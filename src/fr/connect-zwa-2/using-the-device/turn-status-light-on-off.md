---
zendesk:
  article_id: 29060874688285
  name: Activer ou désactiver le voyant d'état (LED) du Home Assistant Connect ZWA-2
  position: 20
  labels: connect zwa-2
---


Si vous le souhaitez, vous pouvez désactiver le voyant d'état (LED).

{% steps %}
{% step "Ouvrir la page de l'intégration Z-Wave" %}
{% image "/static/img/connect-zwa-2/zwa-2-select-adapter.png" "Capture d'écran de la page de l'intégration Z-Wave" %}
{% stepContent %}

1. Allez dans [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/) et sélectionnez la carte de l'intégration **Z-Wave**.
2. Dans la liste, à côté du Home Assistant Connect ZWA-2, sélectionnez le bouton fléché.

{% endstepContent %}
{% endstep %}

{% step "Activer ou désactiver le voyant" %}
{% image "/static/img/connect-zwa-2/zwa-2-led-toggle.png" "Capture d'écran montrant le bouton de bascule de la LED" %}
{% stepContent %}

1. Sous **Configuration**, basculez le voyant.

   - **Résultat** : la LED est éteinte. Toutefois, elle n'indique plus l'état.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Couleurs d'état (LED)](/hc/fr/articles/28670086157853)
- [Désactiver la LED indicateur d'inclinaison](/hc/fr/articles/28670788982941)
- [Vue d'ensemble de l'appareil](/hc/fr/articles/28670192316189)
