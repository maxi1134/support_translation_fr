---
zendesk:
  article_id: 26124035750173
  name: Migrer un réseau deCONZ vers Home Assistant Connect ZBT-1 en utilisant Zigbee Home Automation (ZHA)
  position: 40
  labels: connect-zbt-1, getting started, migrate, migration
productName: "Home Assistant Connect&nbsp;ZBT-1"
type: "zbt1"
---

Suivez ce guide si vous disposez d'un réseau deCONZ en fonctionnement avec un ConBee III, un ConBee II ou un RaspBee II et souhaitez migrer vers {{ productName }} et l'intégration **Zigbee Home Automation**.

{% callout "note" %}

{% include 'fragments/zbt-1-2-not-possible-to-migrate-all.md' %}

{% endcallout %}

Cette migration comprend les étapes suivantes :

1. [Prérequis](#prerequisites).
2. [Migrer le réseau deCONZ de l'ancien adaptateur vers ZHA](#to-migrate-a-deconz-network-from-the-old-adapter-to-zha).
3. [Migrer ce réseau ZHA vers {{ productName }}](#to-migrate-the-zha-network-to-connectzbt-1).

## Prérequis

{% include "fragments/zbt-1-2-migrate-deconz-prereqs.md" %}

### Mettre à jour l'adaptateur deCONZ

{% include "connect-zbt-1/getting-started/zbt1-2-updating-deconz-adapter.md" %}

## Pour migrer un réseau deCONZ de l'ancien adaptateur vers ZHA

{% include "connect-zbt-1/getting-started/zbt-1-2-migrate-deconz-to-zha.md" %}

## Pour migrer le réseau ZHA vers Connect&nbsp;ZBT-1

{% steps %}

{% include "connect-zbt-1/getting-started/plug-in-zbt-1-and-extension-cable.md" %}

{% step "Repérer l'intégration Home Assistant Connect&nbsp;ZBT-1" %}
{% image "/static/img/connect-zbt-1/connect-zbt-1-add.png" "Repérer l'intégration Connect ZBT-1" %}
{% stepContent %}

1. Accédez à [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/).
   - {{ productName }} devrait maintenant être détecté.
2. Sélectionnez **Ajouter**.

{% endstepContent %}
{% endstep %}

{% step "Choisir votre protocole" %}
{% image "/static/img/connect-zbt-1/zbt-migrate-zigbee-to-new-adapter.png" "Choisir votre firmware" %}
{% stepContent %}

- Dans la boîte de dialogue, sélectionnez **Migrate Zigbee to a new adapter**.
- Cela transférera le réseau Zigbee vers votre nouvel adaptateur.

{% endstepContent %}
{% endstep %}

{% step "Choisir le type d'installation" %}
{% image "/static/img/connect-zbt-1/zbt-select-installation-method.png" "Choisir votre firmware" %}
{% stepContent %}

- Sélectionnez **Recommended installation**.
  - Cela ajoute l'appareil à Home Assistant, sauvegarde votre ancien adaptateur et déplace ces paramètres réseau vers {{ productName }}.

{% endstepContent %}
{% endstep %}

{% step "Migration terminée !" %}
{% image "/static/img/connect-zbt-1/z2m-migrate-zha-12.png" "Capture d'écran montrant la boîte de dialogue de succès" %}
{% stepContent %}

- Le processus de migration est maintenant terminé.
- **Info** : vous ne pourrez pas contrôler les appareils tant qu'ils n'auront pas rejoint le réseau.
  - Normalement, ils rejoignent le réseau dans l'heure.
  - Vous pouvez accélérer ce processus en redémarrant les appareils.
- Vous pouvez maintenant retirer l'ancien adaptateur Zigbee.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Problèmes de connectivité liés aux interférences](/hc/fr/articles/26124431414557)
