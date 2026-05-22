---
zendesk:
  article_id: 25800178374557
  name: Réinitialiser Home Assistant Voice Preview Edition
  position: 20
  labels: voice pe, troubleshooting, reset
---

Une réinitialisation supprime les éléments suivants du Home Assistant Voice :

- les identifiants Wi-Fi
- la clé de chiffrement utilisée pour chiffrer la communication entre le Home Assistant Voice Preview Edition et votre hub Home Assistant
- les réglages de lumière

L'appareil ne stocke aucune autre donnée utilisateur. Après une réinitialisation, l'appareil est prêt pour un nouveau processus de configuration. Cela peut être nécessaire, par exemple, lorsque vous souhaitez donner l'appareil à quelqu'un d'autre ou l'utiliser dans un nouvel environnement avec des identifiants Wi-Fi différents.

## Pour réinitialiser l'appareil

{% steps %}
{% step "Retirer l'appareil de Home Assistant" %}
{% image "/static/img/voice-pe/voice_delete_integration_instance.png" "Capture d'écran montrant où supprimer l'intégration" %}
{% stepContent %}

- Dans la documentation Home Assistant, suivez les étapes pour [supprimer une instance d'intégration](https://www.home-assistant.io/common-tasks/general/#removing-an-integration-instance) (en anglais).

{% endstepContent %}
{% endstep %}

{% step "Appuyer sur le bouton jusqu'à ce qu'il s'allume en rouge (22 secondes)" %}
{% image "/static/img/voice-pe/voice_reset_v2_480.webp" "Clip montrant comment lancer la réinitialisation en appuyant sur le bouton central" %}
{% stepContent %}

- Maintenez le bouton enfoncé jusqu'à ce que le cercle rouge soit complet et que l'appareil vous demande de relâcher le bouton.

  - {% stepResult "Toutes les données sont effacées de l'appareil." %}

  - **Info** : si vous relâchez le bouton avant que le voyant rouge n'ait complété le cercle, le processus de réinitialisation est annulé.

  - **Info** : une fois la réinitialisation terminée, l'appareil redémarre. Le scintillement blanc indique qu'il est prêt à être connecté.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Supprimer une instance d'intégration](https://www.home-assistant.io/common-tasks/general/#removing-an-integration-instance) (en anglais)
