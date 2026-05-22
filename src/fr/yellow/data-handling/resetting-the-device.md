---
zendesk:
  article_id: 25463622043165
  name: Réinitialiser Home Assistant Yellow
  position: 30
  labels: yellow, handling data
---


## À propos de la réinitialisation de l'appareil

{% include 'about-device-reset.md' %}

## Réinitialiser l'appareil

Les étapes pour effacer le disque de données diffèrent selon que vous utilisez un Raspberry Pi Compute Module 4 ou 5 avec votre Home Assistant Yellow.

### Conditions préalables

- Pendant cette procédure, Home Assistant a besoin d'une connexion Internet.
- Vous avez besoin des droits d'administrateur pour effectuer cette procédure.

## Pour réinitialiser un appareil avec un CM5

Si vous utilisez le Home Assistant Yellow avec un Raspberry Pi Compute Module 5, le bouton rouge ne peut pas être utilisé pour une réinitialisation d'usine. Suivez plutôt ces étapes :

1. Assurez-vous de ne pas perdre vos automatisations et paramètres de configuration : [Créez une sauvegarde](/hc/fr/articles/25454640981533).
2. [Connectez-vous via la console série depuis Windows](/hc/fr/articles/25454894609693) ou [connectez-vous via la console série depuis Linux ou Mac](/hc/fr/articles/25454972435357).
3. Suivez les étapes pour [effacer le disque de données en ligne de commande](https://www.home-assistant.io/common-tasks/os/#wiping-the-data-disk-from-the-command-line) (en anglais).

## Pour réinitialiser un appareil avec un CM4

Si vous utilisez le Home Assistant Yellow avec un Raspberry Pi Compute Module 4, suivez ces étapes pour effacer toutes les données utilisateur et réinstaller la dernière version des composants Home Assistant.

1. Assurez-vous de ne pas perdre vos automatisations et paramètres de configuration : [Créez une sauvegarde](/hc/fr/articles/25454640981533).
2. Arrêtez le système.
    - Allez dans [**Paramètres** > **Système**](https://my.home-assistant.io/redirect/system_dashboard/), et dans le coin supérieur droit, sélectionnez l'icône d'arrêt. Sélectionnez **Arrêter le système**.
    - Attendez que les LED s'éteignent, sauf la LED rouge d'alimentation.
    - Débranchez l'alimentation du système.
3. Mettez le système sous tension :
    - Assurez-vous que le système dispose d'une connexion Internet.
    - **Maintenez** le bouton rouge enfoncé et rebranchez l'alimentation.
    - Maintenez le bouton rouge enfoncé jusqu'à ce que la LED jaune s'allume ou commence à clignoter.
    - **Relâchez** le bouton rouge.
      - Les LED verte et jaune commencent à clignoter.
      - Le [Home Assistant Operating System](https://www.home-assistant.io/docs/glossary/#home-assistant-operating-system) (en anglais) télécharge maintenant la dernière version de [Home Assistant Supervisor](https://www.home-assistant.io/docs/glossary/#home-assistant-supervisor) (en anglais) et de [Home Assistant Core](https://www.home-assistant.io/docs/glossary/#home-assistant-core) (en anglais).
      - En raison des téléchargements, il peut s'écouler un certain temps avant que Home Assistant ne soit à nouveau accessible.

## Sujets connexes

- [Créer une sauvegarde](/hc/fr/articles/25454640981533)
- [Effacer le disque de données en ligne de commande](https://www.home-assistant.io/common-tasks/os/#wiping-the-data-disk-from-the-command-line) (en anglais)
