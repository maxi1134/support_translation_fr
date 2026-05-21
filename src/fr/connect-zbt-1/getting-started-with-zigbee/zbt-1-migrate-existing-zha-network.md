---
zendesk:
  article_id: 26123655295261
  name: Migrer un réseau Zigbee Home Automation (ZHA) existant vers Home Assistant Connect ZBT-1
  position: 20
  labels: connect-zbt-1, getting started, migrate, migration
productName: "Home Assistant Connect&nbsp;ZBT-1"
---

Suivez ce guide si vous disposez déjà d'un réseau Zigbee Home Assistant (ZHA) en fonctionnement et souhaitez migrer vers {{ productName }}.

## Prérequis

- Home Assistant Core 2025.11 ou plus récent.
- Un réseau Zigbee Home Assistant (ZHA) en fonctionnement avec un adaptateur Zigbee.
- Un {{ productName }}.
- Un port USB libre pour votre nouvel adaptateur. Si vous n'avez pas de port libre, vous pouvez utiliser un hub USB.

## Pour migrer un réseau ZHA existant vers Connect&nbsp;ZBT-1

{% steps %}

{% include "connect-zbt-1/getting-started/plug-in-zbt-1-and-extension-cable.md" %}

{% step "Repérer l'intégration Home Assistant Connect&nbsp;ZBT-1" %}
{% image "/static/img/connect-zbt-1/connect-zbt-1-add.png" "Repérer l'intégration Connect ZBT-1" %}
{% stepContent %}

- Accédez à [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/).
- Le Connect ZBT-1 devrait maintenant être détecté.
- Sélectionnez **Ajouter**.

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

- **Option 1** : si vous souhaitez simplement migrer, sélectionnez **Recommended installation**.
  - Cela ajoute l'appareil à Home Assistant, sauvegarde votre ancien adaptateur et déplace ces paramètres réseau vers le Connect ZBT-1.
- **Option 2** : si vous utilisez une solution Zigbee différente, par exemple Zigbee2MQTT, sélectionnez **Custom**.
  - Cela ajoute l'appareil à Home Assistant, mais vous devrez configurer manuellement le logiciel de votre choix.
  - Ces étapes personnalisées ne sont pas couvertes dans cette documentation.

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
