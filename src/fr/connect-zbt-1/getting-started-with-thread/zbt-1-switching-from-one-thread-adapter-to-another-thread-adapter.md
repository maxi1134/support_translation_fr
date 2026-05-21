---
zendesk:
  article_id: 32589711910813
  name: Migrer d'un autre adaptateur Thread vers Home Assistant Connect ZBT-1
  position: 50
  labels: connect-zbt-1, getting-started
productName: "Home Assistant Connect&nbsp;ZBT-1"
---

Si vous disposez déjà d'un adaptateur Thread en fonctionnement mais souhaitez basculer vers un {{ productName }}, suivez ces étapes :

## Prérequis

{% steps %}
{% prereq %}
{% image "/static/img/connect-zbt-1/connect-zbt-1-boxed-01.jpg" "{{ productName }} avec câble d'extension USB dans l'emballage" %}
{% stepContent %}

- [Home Assistant Operating System](https://www.home-assistant.io/docs/glossary/#home-assistant-operating-system) (en anglais) installé sur votre hub de domotique. Par exemple :
  - sur un Home Assistant Green, où Home Assistant OS est préinstallé
  - sur un Home Assistant Yellow ou sur un Raspberry Pi
- Adaptateur Thread existant connecté à votre hub Home Assistant
- Dernières mises à jour installées
- Adaptateur {{ productName }} et un câble d'extension USB
- Appareils Thread

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Pour migrer un réseau Thread existant vers Connect&nbsp;ZBT-1

{% steps %}

{% include "connect-zbt-1/getting-started/plug-in-zbt-1-and-extension-cable.md" %}

{% step "Ajouter l'intégration Home Assistant Connect ZBT-1" %}
{% image "/static/img/connect-zbt-1/connect-zbt-1-add.png" "ajout de l'intégration Home Assistant Connect ZBT-1" %}
{% stepContent %}

- Accédez à [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/).
- {{ productName }} devrait maintenant être détecté.
- Sélectionnez **Ajouter**.

{% endstepContent %}
{% endstep %}

{% step "Migrer vers un nouvel adaptateur" %}
{% image "/static/img/connect-zbt-1/connect-zbt-1-pick-thread-firmware.png" "Sélectionner le firmware Thread" %}
{% stepContent %}

1. Sélectionnez **Migrate Thread to a new adapter**.
   - **Info** : votre réseau Thread est géré par Home Assistant. Il n'est pas stocké sur l'adaptateur. Migrer l'adaptateur signifie que Home Assistant utilisera la radio du {{ productName }} à la place de l'ancien.
   - **Résultat** : une fois l'assistant de migration terminé, votre nouveau {{ productName }} est utilisé comme adaptateur Thread.
2. Vous pouvez maintenant débrancher l'ancien adaptateur.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Ajouter vos appareils Thread à Home Assistant](https://www.home-assistant.io/integrations/thread/#adding-a-thread-based-device-to-home-assistant) (en anglais)
- [À propos des différents réseaux Thread](https://www.home-assistant.io/integrations/thread/#about-different-thread-networks) (en anglais)
- [À propos des routeurs de bordure Thread](https://www.home-assistant.io/integrations/thread/#about-thread-border-routers) (en anglais)
- [Faire de Home Assistant votre premier réseau Thread](https://www.home-assistant.io/integrations/thread/#to-make-home-assistant-your-first-thread-network) (en anglais)
