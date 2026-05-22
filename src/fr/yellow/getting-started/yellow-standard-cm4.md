---
zendesk:
  article_id: 25294047501341
  name: Home Assistant Yellow Standard (avec CM4 préinstallé)
  description: Home Assistant Yellow Standard avec un Raspberry Pi Compute Module 4 préinstallé. Cette variante n'est plus fabriquée.
  position: 30
  labels: yellow, getting started, standard, CM4 pre-installed, CM4
---

{% callout "note" %}

- Bien que cette variante ne soit plus fabriquée, elle continuera à recevoir le même support que les modèles kit.
- Si vous recherchez plus une expérience plug-and-play, consultez le [Home Assistant Green](https://www.home-assistant.io/green) (en anglais).

{% endcallout %}

## Conditions préalables

{% steps %}
{% prereq %}
{% image "/static/img/yellow/yellow-standard-unboxed.jpeg" "Home Assistant Yellow avec câble Ethernet et alimentation" %}
{% stepContent %}

- Home Assistant Yellow
- Câble Ethernet
- Alimentation

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Pour démarrer avec Home Assistant Yellow

{% steps %}
{% step "Connecter l'appareil à Internet" %}
{% image "/static/img/yellow/yellow-standard-unboxed.jpeg" "Home Assistant Yellow avec alimentation" %}
{% stepContent %}

- Branchez votre câble Ethernet et assurez-vous qu'il est bien verrouillé.
- L'autre extrémité du câble Ethernet doit être connectée à votre routeur ou commutateur et reliée à Internet.
- **Note** : Internet est requis car le Home Assistant OS nouvellement installé ne contient pas encore tous les composants de Home Assistant. Il télécharge la dernière version de Home Assistant Core au premier démarrage.

{% endstepContent %}
{% endstep %}

{% step "Mettre sous tension" %}
{% image "/static/img/yellow/plug-ethernet-power.jpeg" "Connexion du câble d'alimentation à l'appareil" %}
{% stepContent %}

- Branchez l'alimentation à la prise électrique, puis au Home Assistant Yellow.

{% endstepContent %}
{% endstep %}

{% step "Démarrer avec Home Assistant" %}
{% image "/static/img/green/getting_started_04.png" "Interface utilisateur Home Assistant sur un écran" %}
{% stepContent %}

1. Le démarrage initial peut prendre un certain temps, selon votre connexion Internet.
2. Installez l'application.

   - Pour accéder à Home Assistant depuis votre appareil mobile, utilisez le QR code pour localiser l'application dans la boutique.

3. Sélectionnez votre serveur Home Assistant.

  **Mobile** : confirmez l'adresse IP détectée par l'application. Par exemple `http://192.168.1.196:8123`.

  **Bureau** : rendez-vous sur [http://homeassistant.local:8123](http://homeassistant.local:8123) pour accéder à l'interface utilisateur Home Assistant.

4. L'interface utilisateur Home Assistant vous guide tout au long de la configuration initiale.

5. Pour plus d'informations, consultez les instructions fournies sur [https://www.home-assistant.io/getting-started/onboarding/](https://www.home-assistant.io/getting-started/onboarding/) (en anglais).

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Premiers pas avec Home Assistant](https://www.home-assistant.io/getting-started/onboarding/) (en anglais)
- [Home Assistant Green](https://www.home-assistant.io/green) (en anglais)
