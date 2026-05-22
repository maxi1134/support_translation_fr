---
zendesk:
  article_id: 25764604971421
  name: Couleurs d'état des LED (LED d'état) sur Home Assistant Voice Preview Edition
  position: 20
  labels: voice pe, about-the-device, status colors
---

{% steps %}
{% step "La LED la plus proche du haut-parleur est rouge." "1 LED rouge" %}
{% image "/static/img/voice-pe/status_silent.png" "1 LED rouge" %}
{% stepContent %}

**Silencieux**

Si le volume du lecteur multimédia est réglé sur 0, la LED la plus proche du haut-parleur est rouge, indiquant que l'appareil ne peut pas produire de son.

{% endstepContent %}
{% endstep %}

{% step "Les deux LED les plus proches des microphones sont rouges." "2 LED rouges" %}
{% image "/static/img/voice-pe/status_muted.png" "2 LED rouges" %}
{% stepContent %}

**Microphones coupés**

Les microphones sont désactivés.

{% endstepContent %}
{% endstep %}

{% step "Erreur fatale" "4 LED rouges" %}
{% image "/static/img/voice-pe/status-fatal-error.png" "4 LED rouges" %}
{% stepContent %}

**Erreur fatale**

L'appareil a rencontré une erreur fatale. Contactez le revendeur auprès duquel l'appareil a été commandé pour organiser un retour (RMA, Return Merchandise Authorization).

{% endstepContent %}
{% endstep %}

{% step "Déconnecté" "Scintillement rouge" %}
{% image "/static/img/voice-pe/status_red_twinkle.gif" "Scintillement rouge" %}
{% stepContent %}

**Déconnecté**

L'appareil est déconnecté de Home Assistant. C'est fréquent lors d'une mise à jour de Home Assistant. Si cela se produit en dehors des mises à jour, cela signifie généralement qu'un problème réseau empêche l'appareil d'atteindre Home Assistant.

{% endstepContent %}
{% endstep %}

{% step "Erreur" "Rouge clignotant" %}
{% image "/static/img/voice-pe/status_red_flashing.png" "Rouge clignotant" %}
{% stepContent %}

**Erreur**

L'assistant vocal a rencontré une erreur.

{% endstepContent %}
{% endstep %}

{% step "Aucun identifiant Wi-Fi" "Scintillement blanc" %}
{% image "/static/img/voice-pe/status_white_twinkle.gif" "Scintillement blanc" %}
{% stepContent %}

**Aucun identifiant Wi-Fi**

Aucun identifiant Wi-Fi n'est stocké sur l'appareil. Utilisez votre téléphone pour transmettre les identifiants Wi-Fi via Bluetooth à l'aide de l'application Home Assistant Companion.

{% endstepContent %}
{% endstep %}

{% step "Initialisation de la connexion Wi-Fi" "Blanc fixe" %}
{% image "/static/img/voice-pe/status_white.png" "Blanc fixe" %}
{% stepContent %}

**Initialisation de la connexion Wi-Fi**

Les identifiants Wi-Fi sont stockés sur l'appareil. Le matériel et la connexion Wi-Fi s'initialisent.

{% endstepContent %}
{% endstep %}

{% step "En attente de connexion" "Scintillement bleu" %}
{% image "/static/img/voice-pe/status_blue.gif" "Scintillement bleu" %}
{% stepContent %}

**En attente de connexion**

En attente d'une connexion depuis Home Assistant.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [À propos de Home Assistant Voice Preview Edition](/hc/fr/articles/25764286546717)
- [Vue d'ensemble de l'appareil et des interfaces](/hc/fr/articles/25764488568605)
