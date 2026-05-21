---
zendesk:
  article_id: 25162566451485
  name: Réinitialiser le Home Assistant Green à l'aide d'une carte SD
  position: 40
  labels: green, troubleshooting
---

La procédure de réinitialisation efface le disque de données de votre appareil. Sauf si vous avez créé une sauvegarde, vous perdrez toutes les données et tous les paramètres de configuration.

Effectuer une réinitialisation d'usine de votre appareil est une mesure extrême qui n'est généralement pas nécessaire et doit être effectuée avec précaution.

## Points à considérer avant de lancer une réinitialisation

Le processus de réinitialisation nécessite une connexion Internet fonctionnelle.

- Si votre Green ne peut pas accéder à Internet, la réinitialisation échouera, vous laissant dans une situation pire qu'au départ.

### Problèmes courants ne nécessitant pas de réinitialisation

- Vous ne vous souvenez plus de votre mot de passe : [réinitialisez votre mot de passe propriétaire](https://www.home-assistant.io/docs/locked_out/) (en anglais).
- Vous ne trouvez pas votre appareil sur le réseau : vérifiez la liste des appareils de votre routeur pour connaître l'adresse IP actuelle.
- L'appareil semble ne pas répondre : redémarrez-le et attendez 5 minutes pour un démarrage complet.

Si vous n'êtes pas sûr de la cause du problème, pensez à demander de l'aide à la [Communauté Home Assistant](https://community.home-assistant.io/) (en anglais) avant de réinitialiser votre appareil.

Effectuez cette procédure si vous souhaitez effectuer une réinitialisation d'usine de votre appareil.

## Prérequis

{% steps %}
{% prereq %}
{% image "/static/img/green/green_without_sd_card.png" "Image montrant un Home Assistant Green sans carte SD" %}
{% stepContent %}

- Home Assistant Green
- Carte microSD
- Lecteur de carte mémoire pour microSD (votre ordinateur peut disposer d'un lecteur intégré, sinon utilisez-en un externe)
- Ordinateur avec accès Internet
- Vous avez [créé une sauvegarde](/hc/fr/articles/25154828325917) et l'avez stockée sur un autre système

{% endstepContent %}
{% endprereq %}
{% endsteps %}

{% hazard "notice" %}

**Risque de perte de votre configuration**

Ce processus efface le disque de données de votre Green. Sauf si vous [créez une sauvegarde](https://www.home-assistant.io/common-tasks/general/#backups) (en anglais), vous perdrez toutes les données et tous les paramètres de configuration.

- Une réinitialisation de l'appareil efface la partition de données de votre appareil. Elle supprime toutes les données utilisateur ainsi que Home Assistant Core, Supervisor et toutes les applications installées. Home Assistant Operating System reste sur le système.
- Une fois l'effacement de l'appareil lancé, la partition de données est marquée pour être effacée au démarrage. Le système réinstalle ensuite la dernière version de tous les composants Home Assistant.
- Pour éviter la perte de données et de paramètres de configuration, [créez une sauvegarde](https://www.home-assistant.io/common-tasks/general/#backups) (en anglais) et [définissez un emplacement de sauvegarde](https://www.home-assistant.io/common-tasks/general/#defining-backup-locations) (en anglais) en dehors de votre Home Assistant.

{% endhazard %}

## Pour copier Home Assistant Green OS sur la carte SD

{% steps %}
{% step "Télécharger le programme d'installation Home Assistant Green OS" %}
{% image "/static/img/green/download-circle-outline.svg" "Téléchargement du logiciel requis" %}
{% stepContent %}

1. Téléchargez le programme d'installation Home Assistant Green OS : [green-installer-20240410.img.xz](https://github.com/NabuCasa/buildroot-installer/releases/download/green-installer-20240410/green-installer-20240410.img.xz)
   - Ce fichier est hébergé sur la [page des versions buildroot-installer de NabuCasa](https://github.com/NabuCasa/buildroot-installer/releases/tag/green-installer-20240410) sur GitHub.
2. Téléchargez et lancez [Balena Etcher](https://www.balena.io/etcher).
   - Il peut être nécessaire de l'exécuter avec les privilèges administrateur sous Windows.

{% endstepContent %}
{% endstep %}

{% step "Sélectionner l'image" %}
{% image "/static/img/green/etcher1_file.png" "Sélection de l'image" %}
{% stepContent %}

- Choisissez **Flash from file**, puis sélectionnez l'image que vous venez de télécharger.

{% endstepContent %}
{% endstep %}

{% step "Sélectionner la cible" %}
{% image "/static/img/green/etcher3.png" "Sélection de la cible" %}
{% stepContent %}

- Pour sélectionner la cible, insérez la carte SD dans votre ordinateur.
  - **Select target**, puis choisissez la carte SD comme cible.

{% endstepContent %}
{% endstep %}

{% step "Écrire l'image" %}
{% image "/static/img/green/etcher5.png" "Écriture de l'image" %}
{% stepContent %}

- Pour démarrer l'écriture de l'image sur la carte SD, sélectionnez **Flash!**.

{% endstepContent %}
{% endstep %}

{% step "Flash terminé" %}
{% image "/static/img/green/etcher6.png" "Flash terminé" %}
{% stepContent %}

- Une fois que Balena Etcher a terminé l'écriture de l'image, vous verrez une confirmation.
- Vous pouvez maintenant retirer la carte SD.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Pour réinitialiser l'appareil à l'aide d'une carte SD

{% steps %}
{% step "Éteindre le système" %}
{% image "/static/img/green/shutdown_system.png" "Extinction du système" %}
{% stepContent %}

1. Dans l'interface utilisateur de Home Assistant, accédez à **Paramètres** > **Système** et, en haut à droite, sélectionnez le menu à trois points. Sélectionnez **Redémarrer Home Assistant**.
   - Ensuite, sélectionnez **Éteindre le système**.
   - Patientez jusqu'à ce que toutes les LED soient éteintes.
2. Si l'extinction depuis l'interface ne fonctionne pas :
   - Pour un arrêt en douceur, maintenez le bouton d'alimentation enfoncé pendant 6 secondes.
   - Pour un arrêt forcé (à n'utiliser qu'en dernier recours), maintenez le bouton d'alimentation enfoncé pendant 12 secondes.
3. Débranchez le câble d'alimentation pour couper l'alimentation du système.

{% endstepContent %}
{% endstep %}

{% step "Insérer la carte SD" %}
{% image "/static/img/green/green_reset_insert_sd.webp" "Insertion de la carte SD" %}
{% stepContent %}

- Insérez la carte SD contenant le programme d'installation Home Assistant Green OS. Enfoncez-la jusqu'à entendre un clic — l'emplacement est à ressort et la carte doit être complètement insérée.
- Assurez-vous que le Home Assistant Green est connecté à Internet.

{% endstepContent %}
{% endstep %}

{% step "Mettre le système sous tension" %}
{% image "/static/img/green/green_reset_power-up_after_sd-insert.webp" "Mise sous tension du système" %}
{% stepContent %}

- Appuyez sur le bouton d'alimentation.
- Le système d'exploitation est en cours d'écriture sur l'eMMC.
- Pendant cette phase, la LED jaune clignote rapidement.
- Patientez jusqu'à ce que les LED s'éteignent.

{% endstepContent %}
{% endstep %}

{% step "Retirer la carte SD" %}
{% image "/static/img/green/green_reset_remove_sd-card.webp" "Retrait de la carte SD" %}
{% stepContent %}

- Lorsque les LED s'éteignent, cela signifie que le système d'exploitation a été écrit sur l'eMMC.
- Retirez la carte SD.

{% endstepContent %}
{% endstep %}

{% step "Mettre le système sous tension" %}
{% image "/static/img/green/green_reset_power-up_heartbeat.webp" "Mise sous tension du système" %}
{% stepContent %}

- Appuyez sur le bouton d'alimentation.
- Une fois que la LED jaune clignote selon un motif de battement de cœur, le système est prêt.

{% endstepContent %}
{% endstep %}

{% step "Démarrer avec Home Assistant" %}
{% image "/static/img/green/getting_started_04.png" "Démarrer avec Home Assistant" %}
{% stepContent %}

- **Info** : le démarrage initial peut prendre un moment, en fonction de votre connexion Internet.

1. Installez l'application : pour accéder à Home Assistant depuis votre appareil mobile, utilisez le code QR pour trouver l'application dans la boutique d'applications.
2. Sélectionnez votre serveur Home Assistant :
   - **Mobile** : confirmez l'adresse IP détectée par l'application. Par exemple `http://192.168.1.196:8123`.
   - **Bureau** : rendez-vous sur [http://homeassistant.local:8123](http://homeassistant.local:8123) pour accéder à l'interface utilisateur de Home Assistant.
3. L'interface utilisateur de Home Assistant vous guide tout au long de la configuration initiale.
   - **Info** : pour plus d'informations, consultez les instructions fournies.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Créer une sauvegarde](/hc/fr/articles/25154828325917)
- [Configuration initiale](https://www.home-assistant.io/getting-started/onboarding/) (en anglais)
- [Je n'arrive pas à accéder à homeassistant.local:8123](/hc/fr/articles/25140903526301)
- [Réinitialiser l'appareil sans carte SD (OS version 13.1 et ultérieures)](/hc/fr/articles/25161225495837)
