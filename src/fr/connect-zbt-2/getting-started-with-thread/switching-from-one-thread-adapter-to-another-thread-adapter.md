---
zendesk:
  article_id: 32087461954589
  name: Migrer d'un autre adaptateur Thread vers Home Assistant Connect ZBT-2
  position: 30
  labels: connect-zbt-2, getting-started
productName: "Home Assistant Connect&nbsp;ZBT-2"
---

Si vous utilisez déjà un adaptateur Thread mais souhaitez passer au {{ productName }}, suivez ces étapes :

## Conditions préalables

{% steps %}
{% prereq %}
{% image "/static/img/connect-zbt-2/connect-zbt-2-unboxed-02.png" "{{ productName }} avec son câble d'extension USB dans l'emballage" %}
{% stepContent %}

- [Home Assistant Operating System](https://www.home-assistant.io/docs/glossary/#home-assistant-operating-system) (en anglais) installé sur votre hub de domotique. Par exemple :
  - sur un Home Assistant Green, où Home Assistant OS est préinstallé
  - sur un Home Assistant Yellow ou un Raspberry Pi
- Adaptateur Thread existant connecté à votre hub Home Assistant
- Dernières mises à jour installées
- Adaptateur {{ productName }} et un câble d'extension USB
- Appareils Thread

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Pour migrer un réseau Thread existant vers le Connect&nbsp;ZBT-2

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

{% step "Migrer vers un nouvel adaptateur" %}
{% image "/static/img/connect-zbt-2/migrate-thread-to-new-adapter.png" "Sélectionner le firmware Thread" %}
{% stepContent %}

- Sélectionnez **Migrate Thread to a new adapter** (Migrer Thread vers un nouvel adaptateur).
  - **Info** : votre réseau Thread est géré par Home Assistant. Il n'est pas stocké sur l'adaptateur. Migrer l'adaptateur signifie que Home Assistant commencera à utiliser la radio du {{ productName }} au lieu de l'ancien.
  - **Résultat** : une fois l'assistant de migration terminé, votre nouveau {{ productName }} est utilisé comme adaptateur Thread.

{% endstepContent %}
{% endstep %}

{% step "Supprimer l'ancienne intégration" %}
{% image "/static/img/connect-zbt-2/zbt-1-delete.png" "Sélectionner le firmware Thread" %}
{% stepContent %}

Si vous ne souhaitez plus utiliser l'ancien adaptateur, vous pouvez supprimer l'ancienne intégration matérielle.

1. Allez dans [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/) et sélectionnez l'intégration.
2. Sélectionnez le menu à trois points et choisissez **Supprimer**.
3. Vous pouvez maintenant débrancher l'ancien adaptateur.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Ajouter vos appareils Thread à Home Assistant](https://www.home-assistant.io/integrations/thread/#adding-a-thread-based-device-to-home-assistant) (en anglais)
- [À propos des différents réseaux Thread](https://www.home-assistant.io/integrations/thread/#about-different-thread-networks) (en anglais)
- [À propos des routeurs de bordure Thread](https://www.home-assistant.io/integrations/thread/#about-thread-border-routers) (en anglais)
- [Faire de Home Assistant votre premier réseau Thread](https://www.home-assistant.io/integrations/thread/#to-make-home-assistant-your-first-thread-network) (en anglais)
