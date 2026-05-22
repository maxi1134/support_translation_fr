---
zendesk:
  article_id: 25484982657309
  name: Réinstaller Home Assistant Operating System sur Raspberry Pi CM4
  position: 60
  labels: yellow, troubleshooting
---

Note : il est très peu probable qu'il soit nécessaire de réinstaller Home Assistant Operating System. Avant de suivre cette procédure, assurez-vous d'avoir [réinitialisé l'appareil](/hc/fr/articles/25463622043165).

Pour réinstaller [Home Assistant Operating System](https://www.home-assistant.io/docs/glossary/#home-assistant-operating-system) (en anglais) sur un CM4, il faut utiliser l'**Installateur Home Assistant OS pour Yellow** flashé sur une clé USB. Cependant, le Raspberry Pi Compute Module 4 a un ordre de démarrage fixe : **eMMC** -> **SSD NVMe** -> **clé USB**.

Il existe actuellement 2 options pour réinstaller Home Assistant OS :

- L'**option 1** désactive le démarrage de Home Assistant OS (depuis l'eMMC ou le SSD NVMe), ce qui permet de relancer l'installateur depuis une clé USB. Cette option ne fonctionne que si Home Assistant OS est actuellement installé !
- L'**option 2** utilise rpiboot. Utilisez cette option si l'option 1 ne fonctionne pas pour vous.

## Option 1 (recommandée) : réinstaller Home Assistant OS sur CM4 avec les boutons rouge et bleu

1. Assurez-vous qu'aucun périphérique USB n'est branché sur l'appareil. Débranchez l'alimentation de votre système.
2. Mettez le système sous tension.
3. Dans les 3 secondes (ou dès le démarrage), maintenez simultanément enfoncés les boutons rouge et bleu à l'arrière de l'appareil.
4. Maintenez les deux boutons enfoncés pendant environ 10 secondes. La LED jaune ne doit pas commencer à clignoter !
5. Débranchez l'alimentation de votre système.
6. Suivez les instructions pour [installer le logiciel Home Assistant sur le kit](/hc/fr/articles/25298668266269) avec l'**Installateur Home Assistant OS pour Yellow** depuis une clé USB.

## Option 2 : réinstaller Home Assistant OS avec rpiboot

1. Installez rpiboot sur votre ordinateur.
   - Avec l'[installateur Windows](https://github.com/raspberrypi/usbboot/raw/master/win32/rpiboot_setup.exe) (en anglais)
   - [Depuis le code source](https://github.com/raspberrypi/usbboot?tab=readme-ov-file#building) (en anglais)
2. [Ouvrez](/hc/fr/articles/25298668266269) le boîtier du Home Assistant Yellow pour accéder aux cavaliers sur le PCB.
3. Réglez JP1 sur USB.
4. Branchez un câble USB-C au Home Assistant Yellow et connectez-le à votre PC.
5. Maintenez enfoncé le bouton-poussoir **USB-C Recvry**. Anciennes versions du Home Assistant Yellow : pontez JP2 (USB-C Rcvry).
6. Mettez la carte sous tension en branchant le connecteur 12&nbsp;V DC ou le câble Ethernet (si le PoE est utilisé). Seule la LED rouge doit être allumée à ce stade (fixe, sans clignoter).
7. Relâchez le bouton-poussoir **USB-C Recvry**. Anciennes versions du Home Assistant Yellow : retirez le pont JP2.
8. Lancez rpiboot sur votre PC et laissez-le se dérouler.
   - Sous Windows, il peut vous demander si vous voulez reformater le disque. Sélectionnez **Annuler** à chaque fois.
   - Ensuite, la LED verte devrait être allumée.
9. Pour flasher l'**Installateur Home Assistant OS pour Yellow** sur l'eMMC (« RPi-MSD »), exécutez Raspberry Pi Imager.
   - Suivez les [étapes 1 à 5](/hc/fr/articles/25298668266269) de la procédure **Installer le logiciel Home Assistant sur le kit**.
   - Windows peut afficher un message demandant d'insérer un disque. Fermez ce message.
   - Ignorez l'invite de Raspberry Pi Imager demandant de retirer la carte SD.
   - Sélectionnez **Continuer** et fermez Raspberry Pi Installer.
10. Débranchez l'alimentation de la carte.
11. Réglez JP1 sur UART.
12. Pour connecter l'Ethernet et l'alimentation, suivez les instructions [à partir de l'étape 8](/hc/fr/articles/25298668266269) de la procédure **Installer le logiciel Home Assistant sur le kit**. Notez que comme l'installateur est maintenant installé sur l'eMMC, aucune clé USB n'est requise.

## Sujets connexes

- [Réinitialiser l'appareil](/hc/fr/articles/25463622043165)
- [Installateur Windows](https://github.com/raspberrypi/usbboot/raw/master/win32/rpiboot_setup.exe) (en anglais)
- [Rpiboot depuis le code source](https://github.com/raspberrypi/usbboot?tab=readme-ov-file#building) (en anglais)
- [Installer le logiciel Home Assistant sur le kit](/hc/fr/articles/25298668266269)
