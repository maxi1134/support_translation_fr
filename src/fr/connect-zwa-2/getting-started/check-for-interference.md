---
zendesk:
  article_id: 28670741134365
  name: Home Assistant Connect ZWA-2 - Vérifier les interférences ou le blocage du signal
  position: 110
  labels: connect zwa-2
---

Comme décrit dans la section [Trouver un emplacement d'installation](/hc/fr/articles/28670284336925), certains appareils peuvent provoquer des interférences. Pour vérifier que votre Home Assistant Connect ZWA-2 est suffisamment éloigné d'autres émetteurs sans fil ou objets pour éviter les interférences ou le blocage du signal, suivez ces étapes.

## Conditions préalables

{% steps %}
{% prereq %}
{% image "/static/img/connect-zwa-2/zwa-2-connect-to-green.png" "Image montrant le Assistant Connect ZWA-2 avec le câble USB et un Home Assistant Green" %}
{% stepContent %}

- Avoir le Home Assistant Connect ZWA-2 connecté à Home Assistant.
- Droits d'administrateur sur Home Assistant.

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Pour vérifier les interférences ou le blocage du signal

{% steps %}
{% step "Ouvrir la page de l'intégration Z-Wave" %}
{% image "/static/img/connect-zwa-2/zwa-2-select-adapter.png" "Ouvrir la page de l'intégration Z-Wave" %}
{% stepContent %}

1. Allez dans [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/) et sélectionnez la carte de l'intégration **Z-Wave**.
2. Dans la liste, sélectionnez l'adaptateur.

{% endstepContent %}
{% endstep %}

{% step "Activer les entités de bruit du signal" %}
{% image "/static/img/connect-zwa-2/zwa-2-enable-entities.png" "Activer les entités" %}
{% stepContent %}

1. Sous **Diagnostic**, pour chaque entité **Bruit moyen du signal** et **Bruit du signal**, sélectionnez l'entité et, dans la boîte de dialogue, sélectionnez la roue dentée.
   - Puis activez le bouton **Activer**.
2. Il faut un certain temps pour que les entités deviennent actives.

{% endstepContent %}
{% endstep %}

{% step "Vérifier les valeurs de bruit du signal et déplacer l'appareil si nécessaire" %}
{% image "/static/img/connect-zwa-2/zwa-2-signal-and-noise.png" "Valeurs de bruit moyen du signal et de bruit du signal sous Diagnostic" %}
{% stepContent %}

1. Sous **Diagnostic**, vérifiez les valeurs de **Bruit moyen du signal** et de **Bruit du signal**.
   - Le **Bruit moyen du signal** est la valeur du **bruit du signal** moyennée sur une plus longue période.
   - La première donne une indication de la qualité générale de l'emplacement, la seconde peut révéler de brèves pointes de bruit.
   - Les valeurs de **Bruit moyen du signal** doivent être comprises entre -100 et -110 dBm, idéalement plus proches de -110 dBm.
   - Une valeur de bruit du signal plus élevée est moins bonne qu'une valeur plus faible en termes d'interférences. Par exemple, -90 est moins bon que -110.
2. Si la valeur n'est pas bonne, déplacez l'appareil jusqu'à trouver un bon emplacement.
   - Pour voir si vous allez dans la bonne direction, vérifiez la valeur de **Bruit du signal**.
   - Déplacez-vous lentement, car la valeur de **Bruit du signal** met environ 30&nbsp;s à se mettre à jour.
   - Le **Bruit moyen du signal** met beaucoup plus de temps à se mettre à jour. Il faut plusieurs minutes avant de voir un changement de ces valeurs.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Trouver un emplacement d'installation](/hc/fr/articles/28670284336925)
- [Installer l'appareil](/hc/fr/articles/28685750450205)
