---
zendesk:
  article_id: 28685765309853
  position: 30
  name: Créer un nouveau réseau Z-Wave avec Home Assistant Connect ZWA-2
  labels: connect zwa-2
---

Avant de pouvoir utiliser le Home Assistant Connect ZWA-2 avec Home Assistant, vous devez le connecter à un hub de domotique exécutant Home Assistant. Les étapes suivantes vous montrent comment procéder.

## Conditions préalables

{% steps %}
{% prereq %}
{% image "/static/img/connect-zwa-2/zwa-2-connect-to-green.png" "Image montrant le Connect ZWA-2 avec le câble USB et un Home Assistant Green" %}
{% stepContent %}

- Un hub de domotique Home Assistant avec un port USB 2.0, par exemple un Home Assistant Green.
  - Si Home Assistant n'est pas encore installé sur le hub, [suivez ces étapes](https://www.home-assistant.io/installation/) (en anglais).
- Home Assistant 2025.8 ou plus récent installé sur votre hub de domotique.
- Home Assistant Connect ZWA-2 avec un câble USB-C vers USB-A (inclus dans la boîte).

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Pour créer un nouveau réseau Z-Wave

{% steps %}
{% include 'connect-zwa-2/assemble-and-install.md' %}

{% step "Connecter le Home Assistant Connect ZWA-2 à Home Assistant" %}
{% image "/static/img/connect-zwa-2/zwa-2-follow-z-wave-integration-docs.png" "Capture d'écran de la documentation de l'intégration Z-Wave" %}
{% stepContent %}

- Suivez la documentation de l'intégration Z-Wave sur [la connexion du Home Assistant Connect ZWA-2 à Home Assistant](https://www.home-assistant.io/integrations/zwave_js/#setting-up-a-z-wave-js-server) (en anglais).

{% endstepContent %}
{% endstep %}

{% step "Vérifier les interférences" %}
{% image "/static/img/connect-zwa-2/zwa-2-signal-and-noise.png" "Capture d'écran de la documentation de l'intégration Z-Wave" %}
{% stepContent %}

- Tout est configuré, le Home Assistant Connect ZWA-2 est connecté à Home Assistant.
- Pour vous assurer que votre appareil est à un bon emplacement, suivez les étapes décrites dans [Vérifier la distance par rapport aux autres émetteurs pour éviter les interférences](/hc/fr/articles/28670741134365).

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Vue d'ensemble de l'appareil](/hc/fr/articles/28670192316189)
- [À propos de Home Assistant Connect ZWA-2](/hc/fr/articles/29190222644509)
- [Migrer un réseau Z-Wave existant vers Home Assistant Connect ZWA-2](/hc/fr/articles/29529265751965)

### Conditions préalables

- [Trouver un emplacement d'installation](/hc/fr/articles/28670284336925)
- [Installer le Home Assistant Connect ZWA-2](/hc/fr/articles/28685750450205)
- [Documentation d'installation Home Assistant pour différents hubs](https://www.home-assistant.io/installation/) (en anglais)

### Documentation de l'intégration Z-Wave

- [Connecter le Home Assistant Connect ZWA-2 à Home Assistant (configurer un nouveau serveur Z-Wave JS)](https://www.home-assistant.io/integrations/zwave_js/#setting-up-a-z-wave-js-server) (en anglais)
