---
zendesk:
  article_id: 24737667232413
  name: Premiers pas avec Home Assistant Green
  position: 20
---

Cette section vous montre comment configurer votre appareil et démarrer avec Home Assistant.

 <div class='videoWrapper'>
    <iframe width="560" height="315" src="https://www.youtube.com/embed/u8sk6B8_Qkc?start=33" videotitle="Getting started with Home Assistant Green" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" controls>
    </iframe>
  </div>

## Prérequis

{% steps %}
{% prereq %}
{% image "/static/img/green/green-box-contents.webp" "Home Assistant Green avec bloc d'alimentation" %}
{% stepContent %}

- Home Assistant Green
- Connexion Ethernet à votre réseau local et accès Internet
- Navigateur web, tablette ou téléphone (Android ou iOS)
- Prise électrique

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Pour démarrer avec Home Assistant Green

{% steps %}
{% step "Brancher le câble Ethernet" %}
{% image "/static/img/green/green_connect_ethernet.webp" "Branchement du câble Ethernet à l'appareil" %}
{% stepContent %}

   1. Branchez votre câble Ethernet et assurez-vous qu'il est bien enclenché.
   2. Connectez l'autre extrémité du câble Ethernet à votre routeur ou commutateur.

{% endstepContent %}
{% endstep %}

{% step "Mise sous tension" %}
{% image "/static/img/green/green_connect_power.webp" "Branchement du câble d'alimentation à l'appareil" %}
{% stepContent %}

   - Branchez le câble d'alimentation à la prise électrique, puis au Home Assistant Green.

{% endstepContent %}
{% endstep %}

{% step "Vérifier le voyant d'état" %}
{% image "/static/img/green/green_yellow_heartbeat.webp" "Voyant d'état jaune clignotant selon un motif de battement de cœur" %}
{% stepContent %}

   - Patientez quelques minutes jusqu'à ce que le voyant jaune commence à clignoter selon un motif de battement de cœur.

{% endstepContent %}
{% endstep %}

{% step "Démarrer avec Home Assistant" %}
{% image "/static/img/green/getting_started_04.png" "Interface utilisateur de Home Assistant à l'écran" %}
{% stepContent %}

   1. Le démarrage initial peut prendre un moment, en fonction de votre connexion Internet.
   2. Installez l'application.

      Pour accéder à Home Assistant depuis votre appareil mobile, utilisez le code QR pour trouver l'application dans la boutique d'applications.

   3. Sélectionnez votre serveur Home Assistant.

      **Mobile** : confirmez l'adresse IP détectée par l'application. Par exemple `http://192.168.1.196:8123`

      **Bureau** : rendez-vous sur [http://homeassistant.local:8123](http://homeassistant.local:8123) pour accéder à l'interface utilisateur de Home Assistant.

   4. L'interface utilisateur de Home Assistant vous guide tout au long de la configuration initiale.

   5. Pour plus d'informations, consultez les instructions disponibles sur [https://www.home-assistant.io/getting-started/onboarding/](https://www.home-assistant.io/getting-started/onboarding/) (en anglais).

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Configuration initiale de Home Assistant](https://www.home-assistant.io/getting-started/onboarding/) (en anglais)
- [À propos des LED](/hc/fr/articles/25210352599197)
- [Je n'arrive pas à accéder au système via http://homeassistant.local:8123](/hc/fr/articles/25140903526301)
