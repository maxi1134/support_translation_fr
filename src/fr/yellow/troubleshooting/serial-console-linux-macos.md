---
zendesk:
  article_id: 25454972435357
  name: Utiliser la console série du Home Assistant Yellow pour le débogage (Linux/macOS)
  position: 40
  labels: yellow, troubleshooting
---

Se connecter au Yellow via la console série peut être utile pour le dépannage. Par exemple, si vous devez exporter un fichier journal.

## Pour connecter la console série du Yellow à une machine Linux ou macOS

1. Assurez-vous que *GNU Screen* est installé sur votre système.
   - Sur Linux, utilisez le gestionnaire de paquets de votre distribution (par exemple `sudo apt install screen`).
   - Sur macOS, utilisez [Homebrew](https://formulae.brew.sh/formula/screen) (en anglais) : `brew install screen`.
2. Sur votre ordinateur de bureau/portable, ouvrez un terminal.
3. Listez les numéros de port USB :
   - Sur Linux, utilisez `ls /dev/ttyUSB*`
   - Sur macOS, utilisez `ls /dev/cu.*`. Si le pilote Silicon Labs CP2102N est installé, vous verrez à la fois `/dev/cu.SLAB_USBtoUART` et `/dev/cu.usbserial-110` (`/dev/cu.usbserial-210`, selon le port sur lequel le Yellow est branché).
4. Connectez le Yellow en USB-C à votre ordinateur.

   **Note :** si le Yellow n'est pas encore sous tension, il est normal qu'aucun voyant ne soit allumé.
5. Listez à nouveau les numéros de port USB (voir l'étape précédente). La nouvelle entrée correspond au Yellow.

   **Dépannage** : si aucune nouvelle entrée n'apparaît, assurez-vous que le JP1 est dans la bonne position (UART) et que votre câble USB-C prend en charge au moins les signaux USB 2.0 (essayez un autre câble USB-C en cas de doute).
      - Si toujours aucune entrée n'apparaît, éteignez votre Yellow avant de le connecter à votre ordinateur.
6. Démarrez GNU Screen et faites-le pointer vers ce port USB. Par exemple :

   ```sh
   screen /dev/ttyUSB0 115200
   ```

   **Dépannage :** si votre compte n'a pas la permission d'accéder aux ports série, vous devrez peut-être exécuter la commande avec `sudo`. Si Screen affiche immédiatement `[screen is terminating]`, c'est probablement la cause.

   **Note :** Screen n'affiche généralement rien au démarrage. Vous voyez seulement le curseur dans le coin supérieur gauche de la fenêtre.
7. **Dépannage :** si l'appareil n'apparaît pas, vérifiez que le cavalier JP1 est dans la bonne position. Il doit être réglé sur UART :
   1. Mettez le Yellow hors tension et débranchez-le. [Ouvrez le boîtier](/hc/fr/articles/25298668266269).
   2. Assurez-vous que le JP1 est réglé sur UART.
   3. [Refermez le boîtier](/hc/fr/articles/25298668266269).
   4. Reconnectez le Yellow à votre routeur via Ethernet et assurez-vous qu'il y a une connexion Internet.
   5. Remettez le Yellow sous tension avec l'adaptateur DC ou par Power over Ethernet (si pris en charge).
8. Appuyez sur **Entrée** jusqu'à ce que les identifiants vous soient demandés.
   - Homeassistant login : `root`
   - Aucun mot de passe n'est requis. Appuyez sur **Entrée**.
9. La console propose l'interface en ligne de commande Home Assistant via la commande `ha`. La commande permet d'obtenir des informations sur l'état du système.
    Les commandes habituellement utiles sont :
    - Pour afficher les journaux du superviseur, tapez :

      ```sh
      ha supervisor logs
      ```

    - Pour afficher les informations réseau, tapez :

      ```sh
      ha network info
      ```

10. Pour enregistrer le journal de démarrage dans un fichier, suivez ces étapes :
    1. Redémarrez le Yellow :

       ```sh
        reboot
        ```

    2. Pour enregistrer les journaux de démarrage, appuyez sur `Ctrl`+`A` puis tapez :

        ```sh
        :hardcopy -h /tmp/boot.log
        ```

11. Pour quitter GNU Screen, appuyez sur `Ctrl`+`A` puis `D`.
