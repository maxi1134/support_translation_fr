---
zendesk:
  article_id: 31369193447325
  name: Réinitialiser Home Assistant Connect ZBT-2
  position: 20
  labels: connect-zbt-2, data-handling
productName: "Home Assistant Connect&nbsp;ZBT-2"
---

Si vous utilisez Zigbee sur le {{ productName }}, une réinitialisation efface complètement la NVRAM de l'appareil. Cela signifie que les données de l'appareil sont entièrement effacées, tous les réglages, sous quelque forme que ce soit, sont supprimés, y compris les informations du réseau Zigbee. Vous pouvez le transmettre à quelqu'un d'autre en toute sécurité.

Si vous utilisez Thread sur le {{ productName }}, vous ne pouvez pas réinitialiser l'appareil, car les informations du réseau Thread sont uniquement stockées dans Home Assistant. Appuyer sur le bouton n'aura alors aucun effet.

## Conditions préalables

- Si nécessaire, migrez le réseau vers un autre adaptateur avant de réinitialiser le {{ productName }}.
- Supprimez l'intégration **{{ productName }}** de Home Assistant.
- Un objet pointu, comme la broche d'éjection d'un tiroir SIM.

## Pour réinitialiser votre {{ productName }}

{% steps %}
{% step "Appuyer sur le bouton de réinitialisation" %}
{% image "/static/img/connect-zbt-2/zbt2-reset-01.png" "Sélectionner « Use as Zigbee adapter »" %}
{% stepContent %}

1. Pour réinitialiser l'appareil, maintenez le bouton enfoncé.
   - Le voyant LED de l'appareil commence à clignoter en orange 4 fois.
   - Si vous relâchez le bouton pendant cette période, la réinitialisation n'est pas lancée.

{% endstepContent %}
{% endstep %}

{% step "Attendre que le voyant commence à clignoter en bleu" %}
{% image "/static/img/connect-zbt-2/zbt2-reset-02.png" "Sélectionner « Use as Zigbee adapter »" %}
{% stepContent %}

1. Patientez.
   - Lorsque le voyant LED commence à clignoter en rouge, le firmware est en cours de réinitialisation.
   - Après la réinitialisation, l'appareil redémarre automatiquement.
2. Attendez que le voyant clignote en bleu.
   - Le voyant bleu pulsant indique que l'appareil redémarre et est prêt à se connecter à nouveau à un hub.

{% endstepContent %}
{% endstep %}
{% endsteps %}
