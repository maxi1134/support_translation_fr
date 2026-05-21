---
zendesk:
  article_id: 25209783508125
  name: Démarrer le Home Assistant Green
  position: 40
  labels: green, getting started
---

Il existe 2 procédures de démarrage différentes, selon l'état actuel de votre système.

- [Prérequis](#prerequisites)
- [Démarrer le système s'il est toujours connecté à l'Ethernet et à l'alimentation](#starting-up-the-system-if-it-is-still-connected-to-ethernet-and-power)
- [Démarrer le système s'il a été déconnecté](#starting-up-the-system-if-it-has-been-disconnected)
- [Sujets connexes](#related-topics)

## Prérequis

{% steps %}
{% prereq %}
{% image "/static/img/green/green_getting-started_prereq.png" "Image montrant le Home Assistant Green avec son bloc d'alimentation et son câble Ethernet" %}
{% stepContent %}

- Home Assistant Green avec son câble d'alimentation et son câble Ethernet
- Home Assistant Green a déjà été configuré, mais a été éteint temporairement
- Vous disposez de vos identifiants Home Assistant
- Si ces conditions ne sont pas remplies, ou s'il s'agit de votre première utilisation du Home Assistant Green, suivez plutôt la procédure de [premiers pas](/hc/fr/articles/24737667232413-Getting-started-with-Home-Assistant-Green).

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Démarrer le système s'il est toujours connecté à l'Ethernet et à l'alimentation

{% steps %}
{% step "Mettre le système sous tension" %}
{% image "/static/img/green/green_connect_ethernet.webp" "Animation montrant comment brancher le câble Ethernet" %}
{% stepContent %}

 - Appuyez sur le bouton d'alimentation.
 - Une fois que la LED jaune clignote selon un motif de battement de cœur, le système est prêt.

{% endstepContent %}
{% endstep %}

{% step "Se connecter à Home Assistant" %}
{% image "/static/img/green/lovelace.png" "Capture d'écran montrant un tableau de bord Home Assistant" %}
{% stepContent %}

   - Sélectionnez votre serveur Home Assistant :
      - **Mobile** : confirmez l'adresse IP détectée par l'application. Par exemple `http://192.168.1.196:8123`
      - **Bureau** : rendez-vous sur [http://homeassistant.local:8123](http://homeassistant.local:8123) pour accéder à l'interface utilisateur de Home Assistant.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Démarrer le système s'il a été déconnecté

Suivez ces étapes pour démarrer le système après qu'il a été éteint.

{% steps %}
{% step "Connecter l'appareil à Internet" %}
{% image "/static/img/green/green_reset_power-up_heartbeat.webp" "Animation montrant où appuyer sur le bouton de l'appareil" %}
{% stepContent %}

   - Branchez votre câble Ethernet et assurez-vous qu'il est bien enclenché.
   - Connectez l'autre extrémité du câble Ethernet à votre routeur ou commutateur.

{% endstepContent %}
{% endstep %}

{% step "Brancher l'alimentation" %}
{% image "/static/img/green/green_connect_power.webp" "Animation montrant où appuyer sur le bouton de l'appareil" %}
{% stepContent %}

- Branchez le câble d'alimentation à la prise électrique, puis au Home Assistant Green.

{% endstepContent %}
{% endstep %}

{% step "Se connecter à Home Assistant" %}
{% image "/static/img/green/lovelace.png" "Capture d'écran montrant un tableau de bord Home Assistant" %}
{% stepContent %}

   - Sélectionnez votre serveur Home Assistant :
      - **Mobile** : confirmez l'adresse IP détectée par l'application. Par exemple `http://192.168.1.196:8123`.
      - **Bureau** : rendez-vous sur [http://homeassistant.local:8123](http://homeassistant.local:8123) pour accéder à l'interface utilisateur de Home Assistant.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Premiers pas](/hc/fr/articles/24737667232413)
- [Éteindre l'appareil](/hc/fr/articles/25207565119133)
- [À propos des LED](/hc/fr/articles/25210352599197)
