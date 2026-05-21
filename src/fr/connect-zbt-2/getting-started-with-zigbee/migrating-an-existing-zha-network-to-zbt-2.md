---
zendesk:
  article_id: 29400665034397
  name: Migrer un réseau Zigbee Home Automation (ZHA) existant vers Home Assistant Connect ZBT-2
  labels: connect-zbt-2, getting-started
productName: "Home Assistant Connect&nbsp;ZBT-2"
---

Suivez ce guide si vous disposez déjà d'un réseau Zigbee Home Automation (ZHA) opérationnel et souhaitez migrer vers le {{ productName }}.

## Conditions préalables

- Home Assistant 2025.11 ou plus récent.
- Un réseau Zigbee Home Automation (ZHA) opérationnel avec un adaptateur Zigbee.
- Un {{ productName }}.
- Un port USB libre pour votre nouvel adaptateur. Si vous n'avez pas de port libre, vous pouvez utiliser un hub USB.

## Pour migrer un réseau ZHA existant vers le Connect&nbsp;ZBT-2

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

- **Option 1** : si vous souhaitez simplement migrer, sélectionnez **Recommended installation** (Installation recommandée).
  - Cette option ajoute l'appareil à Home Assistant, sauvegarde votre ancien adaptateur et transfère ces paramètres réseau vers le {{ productName }}.
- **Option 2** : si vous utilisez une autre solution Zigbee, par exemple Zigbee2MQTT, sélectionnez **Custom** (Personnalisé).
  - Cette option ajoute l'appareil à Home Assistant, mais vous devrez configurer manuellement le logiciel de votre choix.
  - Ces étapes personnalisées ne sont pas couvertes par cette documentation.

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

- [Problèmes de connectivité dus aux interférences](/hc/fr/articles/31347207026845)
