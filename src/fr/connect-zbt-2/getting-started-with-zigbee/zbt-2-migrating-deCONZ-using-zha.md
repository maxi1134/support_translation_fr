---
zendesk:
  article_id: 29400714818973
  name: Migrer un réseau deCONZ vers Home Assistant Connect ZBT-2 avec Zigbee Home Automation (ZHA)
  position: 30
  labels: connect-zbt-2, getting-started
productName: "Home Assistant Connect&nbsp;ZBT-2"
type: "zbt2"
---

Suivez ce guide si vous avez un réseau deCONZ fonctionnant avec un ConBee III, un ConBee II ou un RaspBee II et souhaitez migrer vers le {{ productName }} et l'intégration **Zigbee Home Automation**.

{% callout "note" %}

{% include 'fragments/zbt-1-2-not-possible-to-migrate-all.md' %}

{% endcallout %}

Cette migration comprend les étapes suivantes :

1. [Conditions préalables](#conditions-prealables).
2. [Migrer le réseau deCONZ depuis l'ancien adaptateur vers ZHA](#pour-migrer-un-reseau-deconz-de-lancien-adaptateur-vers-zha).
3. [Migrer ce réseau ZHA vers le {{ productName }}](#pour-migrer-le-reseau-zha-vers-connectnbspzbt-2).

## Conditions préalables

{% include "fragments/zbt-1-2-migrate-deconz-prereqs.md" %}

### Mettre à jour l'adaptateur deCONZ

{% include "connect-zbt-1/getting-started/zbt1-2-updating-deconz-adapter.md" %}

## Pour migrer un réseau deCONZ de l'ancien adaptateur vers ZHA

{% include "connect-zbt-1/getting-started/zbt-1-2-migrate-deconz-to-zha.md" %}

## Pour migrer le réseau ZHA vers Connect&nbsp;ZBT-2

{% steps %}

{% include "connect-zbt-2/getting-started/plug-in-zbt-2-and-extension-cable.md" %}

{% step "Ajouter l'intégration Home Assistant Connect ZBT-2" %}
{% image "/static/img/connect-zbt-2/connect-zbt-2-add.png" "Localiser l'intégration Connect ZBT-2" %}
{% stepContent %}

1. Allez dans [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/).
   - Le {{ productName }} devrait maintenant être détecté.
2. Sélectionnez **Ajouter**.

{% endstepContent %}
{% endstep %}

{% step "Choisir votre protocole" %}
{% image "/static/img/connect-zbt-2/zbt-2-migrate-zigbee-to-new-adapter.png" "Choisir votre firmware" %}
{% stepContent %}

- Dans la boîte de dialogue, sélectionnez **Migrate Zigbee to a new adapter** (Migrer Zigbee vers un nouvel adaptateur).
- Cela transférera le réseau Zigbee vers votre nouvel adaptateur.

{% endstepContent %}
{% endstep %}

{% step "Sélectionner le type d'installation" %}
{% image "/static/img/connect-zbt-1/zbt-select-installation-method.png" "Choisir votre firmware" %}
{% stepContent %}

- Sélectionnez **Recommended installation** (Installation recommandée).
  - Cette option ajoute l'appareil à Home Assistant, sauvegarde votre ancien adaptateur et transfère ces paramètres réseau vers le {{ productName }}.

{% endstepContent %}
{% endstep %}

{% step "Migration terminée !" %}
{% image "/static/img/connect-zbt-1/z2m-migrate-zha-12.png" "Capture d'écran montrant la boîte de dialogue de succès" %}
{% stepContent %}

- Le processus de migration est maintenant terminé.
- **Info** : vous ne pourrez pas contrôler les appareils tant qu'ils n'auront pas rejoint le réseau.
  - Normalement, ils rejoignent dans l'heure qui suit.
  - Vous pouvez accélérer ce processus en redémarrant les appareils.
- Vous pouvez maintenant retirer l'ancien adaptateur Zigbee.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Problèmes de connectivité dus aux interférences](/hc/fr/articles/26124431414557)
