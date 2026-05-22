---
zendesk:
  article_id: 25774403768477
  name: Couper le micro de Home Assistant Voice Preview Edition
  position: 30
  labels: voice pe, operation, using the device, mute
---

Si vous ne souhaitez pas que l'appareil écoute pendant un moment, vous pouvez couper le microphone.

{% steps %}
{% step "Utiliser l'interrupteur matériel de coupure du micro" "Option 1" %}
{% image "/static/img/voice-pe/voice_mute_device.webp" "Clip montrant comment déplacer l'interrupteur matériel de coupure du micro" %}
{% stepContent %}

- Sur l'appareil, déplacez l'interrupteur pour faire apparaître la couleur rouge.
  - **Résultat** : le voyant devient rouge, indiquant que le microphone est coupé.
- **Info** : lorsque l'interrupteur est dans cette position, vous ne pouvez pas réactiver le micro depuis l'interface.

{% endstepContent %}
{% endstep %}

{% step "Utiliser le bouton logiciel" "Option 2" %}
{% image "/static/img/voice-pe/voice_mute.png" "Capture d'écran montrant le bouton logiciel de coupure du micro" %}
{% stepContent %}

- Pour utiliser la fonction de coupure du micro dans l'interface, sous **Configuration**, basculez l'interrupteur **Muet**.
- **Info** : le bouton de l'interface ne fonctionne pas lorsque l'interrupteur physique est en position muet.

{% endstepContent %}
{% endstep %}

{% step "Vérifier le voyant d'état" "Étape 2" %}
{% image "/static/img/voice-pe/status_muted.png" "Image montrant le voyant d'état rouge" %}
{% stepContent %}

1. Le voyant d'état rouge indique que le micro de l'appareil est coupé.
   - Si vous avez coupé le micro, les LED les plus proches des microphones deviennent rouges pour indiquer que le micro est coupé.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Activer ou désactiver le son d'activation](/hc/fr/articles/25774481113629)
- [Modifier le volume](/hc/fr/articles/25773395022237)
- [Couleurs d'état](/hc/fr/articles/25764604971421)
