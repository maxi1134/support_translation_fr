---
zendesk:
  article_id: 28670788982941
  name: Désactiver l'indicateur d'inclinaison (arrêter le clignotement rapide) sur Home Assistant Connect ZWA-2
  position: 20
  labels: connect zwa-2
---

Pour une transmission de signal optimale, l'antenne doit être placée en position verticale. Si l'antenne n'est pas en position verticale, la LED clignote rapidement.

Il n'est pas recommandé de le faire, mais si vous souhaitez monter l'appareil horizontalement ou incliné, vous pouvez désactiver cet indicateur d'inclinaison.

{% steps %}
{% step "Ouvrir la page de l'intégration Z-Wave" %}
{% image "/static/img/connect-zwa-2/zwa-2-select-adapter.png" "Capture d'écran de la page de l'intégration Z-Wave" %}
{% stepContent %}

1. Allez dans [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/) et sélectionnez la carte de l'intégration **Z-Wave**.
2. Dans la liste, à côté du Home Assistant Connect ZWA-2, sélectionnez le bouton fléché.

{% endstepContent %}
{% endstep %}

{% step "Activer l'entité indicateur d'inclinaison" %}
{% image "/static/img/connect-zwa-2/zwa-2-enable-tilt-indicator-entity.png" "Capture d'écran de la section configuration et de l'entité inactive de l'indicateur d'inclinaison" %}
{% stepContent %}

1. Sous **Configuration**, sélectionnez **enableTiltIndicator**.
   - Dans la boîte de dialogue, sélectionnez la roue dentée et **Activez** l'entité.
2. Il faut un certain temps pour que l'entité devienne active.

{% endstepContent %}
{% endstep %}

{% step "Désactiver l'indicateur d'inclinaison" %}
{% image "/static/img/connect-zwa-2/zwa-2-enable-tilt-indicator.png" "Capture d'écran de la section configuration et du sélecteur permettant d'activer l'indicateur d'inclinaison" %}
{% stepContent %}

Une fois l'entité activée, vous pouvez maintenant désactiver l'indicateur d'inclinaison.

**Résultat** : la LED ne clignote plus rapidement lorsque l'appareil est incliné.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Couleurs d'état (LED)](/hc/fr/articles/28670086157853)
- [Trouver un emplacement d'installation](/hc/fr/articles/28670284336925)
- [Installer l'appareil](/hc/fr/articles/28685750450205)
