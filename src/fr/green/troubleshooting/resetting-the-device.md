---
zendesk:
  article_id: 25161225495837
  name: Réinitialiser le Home Assistant Green
  position: 30
  labels: green, troubleshooting
---

La procédure de réinitialisation efface le disque de données de votre appareil. Sauf si vous avez créé une sauvegarde, vous perdrez toutes les données et tous les paramètres de configuration.

Effectuez cette procédure si vous disposez de Home Assistant 13.1 ou d'une version ultérieure et que vous souhaitez effectuer une réinitialisation d'usine.

Si vous avez un appareil neuf, vous disposez probablement d'une version antérieure de Home Assistant Operating System (antérieure à 13.1). Dans ce cas, [réinitialisez l'appareil à l'aide d'une carte SD](/hc/fr/articles/25162566451485). Pour connaître votre version, accédez à [**Paramètres** > **À propos**](https://my.home-assistant.io/redirect/info/).

Effectuer une réinitialisation d'usine de votre appareil est une mesure extrême qui n'est généralement pas nécessaire et doit être effectuée avec précaution.

## Points à considérer avant de lancer une réinitialisation

Le processus de réinitialisation nécessite une connexion Internet fonctionnelle.

- Si votre Green ne peut pas accéder à Internet, la réinitialisation échouera, vous laissant dans une situation pire qu'au départ.

### Problèmes courants ne nécessitant pas de réinitialisation

- Vous ne vous souvenez plus de votre mot de passe : [réinitialisez votre mot de passe propriétaire](https://www.home-assistant.io/docs/locked_out/) (en anglais).
- Vous ne trouvez pas votre appareil sur le réseau : vérifiez la liste des appareils de votre routeur pour connaître l'adresse IP actuelle.
- L'appareil semble ne pas répondre : redémarrez-le et attendez 5 minutes pour un démarrage complet.

Si vous n'êtes pas sûr de la cause du problème, pensez à demander de l'aide à la [Communauté Home Assistant](https://community.home-assistant.io/) (en anglais) avant de réinitialiser votre appareil.

## Prérequis

{% steps %}
{% prereq %}
{% image "/static/img/green/green_without_sd_card.png" "Image montrant un Green sans carte SD" %}
{% stepContent %}

- Home Assistant Green
- Home Assistant Operating System 13.1 ou ultérieur installé.
  - Pour connaître votre version, accédez à [**Paramètres** > **À propos**](https://my.home-assistant.io/redirect/info/).
- PC avec accès Internet
- Vous avez [créé une sauvegarde](/hc/fr/articles/25154828325917) et l'avez stockée sur un autre système.

{% endstepContent %}
{% endprereq %}
{% endsteps %}

{% include 'about-device-reset.md' %}

## Pour réinitialiser l'appareil

{% steps %}
{% step "Éteindre le système" %}
{% image "/static/img/green/shutdown_system.png" "Éteindre le système" %}
{% stepContent %}

   1. Dans l'interface utilisateur de Home Assistant, accédez à **Paramètres** > **Système** et, en haut à droite, sélectionnez le menu à trois points. Sélectionnez **Redémarrer Home Assistant**.
      - Ensuite, sélectionnez **Éteindre le système**.
      - **Patientez** jusqu'à ce que toutes les LED soient éteintes.
      - **Important** : il est important d'attendre que toutes les LED soient éteintes, ce qui indique que l'extinction est terminée. Sinon, la réinitialisation échouera.
   2. Si l'extinction depuis l'interface ne fonctionne pas :
      - Pour un arrêt en douceur, maintenez le bouton d'alimentation enfoncé pendant 6 secondes.
      - Pour un arrêt forcé (à n'utiliser qu'en dernier recours), maintenez le bouton d'alimentation enfoncé pendant 12 secondes.
      - **Patientez** jusqu'à ce que toutes les LED soient éteintes.
   3. Débranchez le câble d'alimentation pour couper l'alimentation du système.

{% endstepContent %}
{% endstep %}

{% step "Mettre le système sous tension" %}
{% image "/static/img/green/green_reset.webp" "Mise sous tension du système" %}
{% stepContent %}

   1. Maintenez le bouton enfoncé.
      - Rebranchez l'alimentation et assurez-vous que le système dispose d'une connexion Internet.
      - Gardez le bouton enfoncé jusqu'à ce que la LED jaune s'allume en continu.
      - **Dépannage** : la LED jaune clignote au lieu de s'allumer en continu. Cela signifie que vous n'avez pas la version de HAOS requise pour effectuer cette procédure. Dans ce cas, [réinitialisez l'appareil à l'aide d'une carte SD](/hc/fr/articles/25162566451485)
   2. Relâchez le bouton.
      - Les LED commencent à clignoter.
      - Home Assistant Operating System télécharge alors la dernière version de Home Assistant Supervisor et de Home Assistant Core.
      - En raison des téléchargements, Home Assistant peut mettre un certain temps à être de nouveau accessible.

{% endstepContent %}
{% endstep %}

{% step "Démarrer avec Home Assistant" %}
{% image "/static/img/green/getting_started_04.png" "Démarrer avec Home Assistant" %}
{% stepContent %}

- **Info** : le démarrage initial peut prendre un moment, en fonction de votre connexion Internet.

   1. Installer l'application.
      - Pour accéder à Home Assistant depuis votre appareil mobile, utilisez le code QR pour trouver l'application dans la boutique d'applications.
   2. Sélectionner votre serveur Home Assistant.
      - **Mobile** : confirmez l'adresse IP détectée par l'application. Par exemple `http://192.168.1.196:8123`
      - **Bureau** : rendez-vous sur [http://homeassistant.local:8123](http://homeassistant.local:8123) pour accéder à l'interface utilisateur de Home Assistant.
   3. L'interface utilisateur de Home Assistant vous guide tout au long de la configuration initiale.

      - **Info** : pour plus d'informations, consultez les instructions.
   4. **Dépannage** : si, après le démarrage, vous ne voyez pas l'écran de configuration initiale mais l'interface utilisateur « normale », la réinitialisation a échoué.
      - Une cause probable est que vous n'avez pas attendu suffisamment longtemps la fin de l'extinction. Recommencez la procédure.
      - Une autre cause possible est que le Green fonctionne avec OS 13.1 ou une version antérieure. Dans ce cas, la réinitialisation avec cette procédure ne fonctionne pas. Utilisez plutôt la procédure [Réinitialiser l'appareil à l'aide d'une carte SD](/hc/fr/articles/25162566451485).

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Créer une sauvegarde](/hc/fr/articles/25154828325917)
- [Configuration initiale](https://www.home-assistant.io/getting-started/onboarding/) (en anglais)
- [Je n'arrive pas à accéder à homeassistant.local:8123](/hc/fr/articles/25140903526301)
