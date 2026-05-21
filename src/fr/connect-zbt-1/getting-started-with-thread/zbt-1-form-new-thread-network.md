---
zendesk:
  article_id: 30589636469533
  name: Créer un nouveau réseau Thread avec Home Assistant Connect ZBT-1
  position: 20
  labels: connect-zbt-1, thread
productName: "Home Assistant Connect&nbsp;ZBT-1"
---

Ce guide vous montre comment utiliser le {{ productName }} comme adaptateur Thread dédié. L'adaptateur Thread vous permet de connecter des appareils Thread, tels que des appareils Matter-over-Thread, à votre réseau.

## Prérequis

{% steps %}
{% prereq %}
{% image "/static/img/connect-zbt-1/connect-zbt-1-boxed-01.jpg" "Home Assistant Connect ZBT-1 avec câble d'extension USB dans l'emballage" %}
{% stepContent %}

- [Home Assistant Operating System](https://www.home-assistant.io/docs/glossary/#home-assistant-operating-system) (en anglais) installé sur votre hub de domotique. Par exemple :
  - sur un Home Assistant Green, où Home Assistant OS est préinstallé
  - sur un Home Assistant Yellow ou sur un Raspberry Pi
- Dernières mises à jour installées
- Adaptateur {{ productName }} et un câble d'extension USB
- Appareils Thread

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Pour activer la prise en charge Thread dédiée

{% steps %}

{% include "connect-zbt-1/getting-started/plug-in-zbt-1-and-extension-cable.md" %}

{% step "Repérer l'intégration Home Assistant Connect&nbsp;ZBT-1" %}
{% image "/static/img/connect-zbt-1/connect-zbt-1-add.png" "Repérer l'intégration Connect ZBT-1" %}
{% stepContent %}

- Accédez à [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/).
- {{ productName }} devrait maintenant être détecté.
- Sélectionnez **Ajouter**.

{% endstepContent %}
{% endstep %}

{% step "Sélectionner le firmware Thread" %}
{% image "/static/img/connect-zbt-1/connect-zbt-1_pick_firmware.png" "Sélectionner le firmware Thread" %}
{% stepContent %}

- Sélectionnez **Use as Thread adapter**.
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

- [Ajouter vos appareils Thread à Home Assistant](https://www.home-assistant.io/integrations/thread/#adding-a-thread-based-device-to-home-assistant) (en anglais)
- [À propos des différents réseaux Thread](https://www.home-assistant.io/integrations/thread/#about-different-thread-networks) (en anglais)
- [À propos des routeurs de bordure Thread](https://www.home-assistant.io/integrations/thread/#about-thread-border-routers) (en anglais)
