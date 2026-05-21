---
zendesk:
  article_id: 31347105826077
  name: Créer un nouveau réseau Thread avec Home Assistant Connect ZBT-2
  position: 10
  labels: connect-zbt-2, getting-started
productName: "Home Assistant Connect&nbsp;ZBT-2"
---

Ce guide vous montre comment utiliser le {{ productName }} comme adaptateur Thread dédié. L'adaptateur Thread vous permet de connecter à votre réseau des appareils basés sur Thread, tels que les appareils Matter-over-Thread.

## Conditions préalables

{% steps %}
{% prereq %}
{% image "/static/img/connect-zbt-2/connect-zbt-2-unboxed-02.png" "{{ productName }} avec son câble d'extension USB dans l'emballage" %}
{% stepContent %}

- [Home Assistant Operating System](https://www.home-assistant.io/docs/glossary/#home-assistant-operating-system) (en anglais) installé sur votre hub de domotique. Par exemple :
  - sur un Home Assistant Green, où Home Assistant OS est préinstallé
  - sur un Home Assistant Yellow ou un Raspberry Pi
- Dernières mises à jour installées
- Adaptateur {{ productName }} et un câble d'extension USB
- Appareils Thread

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Pour activer la prise en charge Thread dédiée

{% steps %}

{% include 'connect-zbt-2/getting-started/zbt-2-assemble-and-install.md' %}

{% include "connect-zbt-2/getting-started/plug-in-zbt-2-and-extension-cable.md" %}

{% step "Ajouter l'intégration Home Assistant Connect ZBT-2" %}
{% image "/static/img/connect-zbt-2/connect-zbt-2-add.png" "Ajout de l'intégration Home Assistant Connect ZBT-2" %}
{% stepContent %}

- Allez dans [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/).
- Le {{ productName }} devrait maintenant être détecté.
- Sélectionnez **Ajouter**.

{% endstepContent %}
{% endstep %}

{% step "Sélectionner le firmware Thread" %}
{% image "/static/img/connect-zbt-2/connect-zbt-2-pick-thread-firmware.png" "Sélectionner le firmware Thread" %}
{% stepContent %}

- Sélectionnez **Use as Thread adapter** (Utiliser comme adaptateur Thread).
  - **Résultat** : cette action installe l'application **OpenThread Border Router**, qui vous permet de connecter des appareils Matter-over-Thread.

{% endstepContent %}
{% endstep %}

{% step "Ajouter l'adaptateur à une zone" %}
{% image "/static/img/connect-zbt-2/zbt-2-thread-add-to-area.png" "Sélectionner le firmware Thread" %}
{% stepContent %}

1. Lorsque vous y êtes invité, ajoutez l'adaptateur à une zone.
2. Ensuite, sélectionnez **Skip and finish** (Passer et terminer).

{% endstepContent %}
{% endstep %}

{% step "Consulter les réseaux Thread" %}
{% image "/static/img/connect-zbt-1/zbt-thread-network.png" "Localiser les intégrations Thread" %}
{% stepContent %}

1. Allez dans [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/).
   - Vous voyez maintenant les intégrations **OpenThread Border Router** et **Thread**.
2. Sélectionnez l'intégration **Thread**, puis la roue dentée.
   - Vous verrez maintenant un **Home Assistant OpenThread Border Router**.
   - Vous pourriez aussi voir d'autres réseaux Thread provenant d'autres routeurs de bordure chez vous.

3. Avant d'ajouter des appareils Thread, vous devez vous assurer que vos identifiants Thread sont correctement configurés :
   1. Assurez-vous que le réseau est le [réseau préféré](https://www.home-assistant.io/integrations/thread/#to-make-home-assistant-your-first-thread-network) (en anglais).
   2. Assurez-vous d'avoir importé les identifiants du réseau Thread sur votre téléphone mobile. Consultez la documentation Thread pour en savoir plus [sur les différents réseaux Thread](https://www.home-assistant.io/integrations/thread/#about-different-thread-networks) (en anglais) ou [sur les routeurs de bordure Thread](https://www.home-assistant.io/integrations/thread/#about-thread-border-routers) (en anglais).
4. Vous pouvez maintenant [ajouter vos appareils Thread à Home Assistant](https://www.home-assistant.io/integrations/thread/#adding-a-thread-based-device-to-home-assistant) (en anglais).

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Ajouter vos appareils Thread à Home Assistant](https://www.home-assistant.io/integrations/thread/#adding-a-thread-based-device-to-home-assistant) (en anglais)
- [À propos des différents réseaux Thread](https://www.home-assistant.io/integrations/thread/#about-different-thread-networks) (en anglais)
- [À propos des routeurs de bordure Thread](https://www.home-assistant.io/integrations/thread/#about-thread-border-routers) (en anglais)
- [Faire de Home Assistant votre premier réseau Thread](https://www.home-assistant.io/integrations/thread/#to-make-home-assistant-your-first-thread-network) (en anglais)
