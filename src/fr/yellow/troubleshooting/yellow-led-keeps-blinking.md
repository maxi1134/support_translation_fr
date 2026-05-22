---
zendesk:
  article_id: 26709825280797
  name: Installation sur Yellow Kit - La LED jaune continue à clignoter
  description: Étapes de dépannage si la LED jaune continue à clignoter lors de l'installation de Home Assistant sur Yellow Kit.
  position: 80
  labels: yellow, setup, troubleshooting
---

## Symptôme

Lors de l'installation sur un Yellow Kit, la LED jaune continue à clignoter régulièrement.

## Cause

Si ce motif LED persiste pendant l'installation et que la LED ne passe jamais à un état fixe, cela indique un problème avec l'installateur. Il peut ne pas être en mesure de se connecter à Internet.

## Résolution

Vous pouvez installer Home Assistant OS directement sur l'eMMC interne en utilisant la méthode de démarrage `rpiboot`. Suivez ces étapes :

1. Téléchargez le système d'exploitation Yellow :
   - Allez sur la [page des versions du dépôt du système d'exploitation](https://github.com/home-assistant/operating-system/releases) (en anglais) sur GitHub et téléchargez la dernière version stable du fichier `haos_yellow-xx.x.img.xz`.

2. Installez `rpiboot` sur votre ordinateur :
   - Avec l'[installateur Windows](https://github.com/raspberrypi/usbboot/raw/master/win32/rpiboot_setup.exe) (en anglais)
   - Depuis le [code source](https://www.raspberrypi.com/documentation/computers/compute-module.html#building-rpiboot-on-your-host-system-cygwinlinux) (en anglais)

3. Réinstallez le système d'exploitation sur le Yellow :
   - Ouvrez la procédure sur [comment réinstaller le système d'exploitation](/hc/fr/articles/25484982657309).
   - Suivez la procédure **Option 2 : réinstaller Home Assistant OS avec rpiboot** jusqu'à l'étape 8.
   - Pour installer le Home Assistant Operating System directement, suivez ces étapes :
     1. Exécutez [les étapes 1 à 5](/hc/fr/articles/25298668266269) de la procédure **Installer le logiciel Home Assistant sur le kit**.
     2. À l'étape 3, utilisez l'image que vous venez de télécharger, au lieu de l'image fournie par Raspberry Pi Imager.
     3. Windows peut afficher un message demandant d'insérer un disque. Fermez ce message.
     4. Ignorez l'invite de Raspberry Pi Imager demandant de retirer la carte SD.
     5. Sélectionnez **Continuer** et fermez Raspberry Pi Installer.

4. Débranchez l'alimentation de la carte.

5. Réglez JP1 sur UART.

6. Mettez votre carte sous tension.
   - **Résultat** : votre système devrait maintenant démarrer.
   - Suivez les étapes décrites dans [Démarrer avec Home Assistant](/hc/fr/articles/25298668266269).

## Sujets connexes

- [Page des versions du dépôt du système d'exploitation](https://github.com/home-assistant/operating-system/releases) (en anglais)
- [Installateur Windows](https://github.com/raspberrypi/usbboot/raw/master/win32/rpiboot_setup.exe) (en anglais)
- [Code source](https://www.raspberrypi.com/documentation/computers/compute-module.html#building-rpiboot-on-your-host-system-cygwinlinux) (en anglais)
- [Réinstaller le système d'exploitation](/hc/fr/articles/25484982657309)
- [Démarrer avec Home Assistant](/hc/fr/articles/25298668266269)
