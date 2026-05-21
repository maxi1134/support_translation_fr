---
zendesk:
  article_id: 25454894609693
  name: Utiliser la console série du Home Assistant Yellow pour le débogage (Windows)
  position: 30
  labels: yellow, troubleshooting
---

Se connecter au Yellow via la console série peut être utile pour le dépannage. Par exemple, si vous devez exporter un fichier journal.

## Pour connecter la console série du Yellow à une machine Windows

1. Sur Windows, installez [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) (en anglais).
2. Ouvrez le **Gestionnaire de périphériques**.
     - Vérifiez s'il existe une entrée sous **Ports**.
     ![Gestionnaire de périphériques : ports](/static/img/yellow/win-device-manager.png)
3. Configurez une connexion USB :
   - Yellow : USB-C, PC : USB Type-A.
4. Le **Gestionnaire de périphériques** doit s'actualiser et lister une nouvelle entrée sous **Ports**.
   - À la fin de l'entrée, vous voyez **COM#**. C'est le port que le Yellow utilise.
     ![Gestionnaire de périphériques : ports avec le Yellow](/static/img/yellow/win-device-manager-2.png)
   - **Dépannage** : si l'appareil n'apparaît pas dans le Gestionnaire de périphériques, vérifiez que le cavalier JP1 est réglé sur UART :
        1. Mettez le Yellow hors tension et débranchez-le. [Ouvrez le boîtier](/hc/fr/articles/25298668266269).
        2. Assurez-vous que le JP1 est réglé sur UART.
        3. [Refermez le boîtier](/hc/fr/articles/25298668266269).
        4. Reconnectez le Yellow à votre routeur via Ethernet et assurez-vous qu'il y a une connexion Internet.
        5. Rebranchez l'alimentation.
5. Lancez PuTTY.
    - Sous **Connection type**, sélectionnez le bouton **Serial**.
    - Sous **Serial line**, saisissez le port utilisé par le Yellow, par exemple **COM3**.
    - Sous **Speed**, saisissez **115200**.
    - Si vous souhaitez réutiliser ces paramètres plus tard, vous pouvez enregistrer la session.
    ![Paramètres de session dans PuTTY](/static/img/yellow/win-putty-session-settings.png)
6. **Optionnel** : configurer la journalisation PuTTY.
    - Sous **Category**, sélectionnez **Logging**.
    - Sélectionnez le bouton radio **Printable output**.
    - Sous **Log file name**, saisissez le chemin et le nom du fichier où vous souhaitez stocker les journaux.
    ![Paramètres de journalisation dans PuTTY](/static/img/yellow/win-putty-logging-settings.png)
7. Démarrer la session PuTTY
    - Pour vous connecter à la console série, sélectionnez **Open**.
    - **Résultat** : la console série s'ouvre.
    - En général, la console n'affiche rien au démarrage.
    ![PuTTY : connexion série établie](/static/img/yellow/win-putty-2.png)
8. Appuyez sur **Entrée** jusqu'à ce que les identifiants vous soient demandés.
    - Lorsque **homeassistant login:** apparaît, saisissez `root`.
    - Aucun mot de passe n'est requis. Appuyez sur **Entrée**.
9. La console propose l'interface en ligne de commande Home Assistant via la commande `ha`.
    - La commande permet d'obtenir des informations sur l'état du système. Les commandes habituellement utiles sont :
      - Pour afficher les journaux du superviseur, tapez `ha supervisor logs`.
      - Pour afficher les informations réseau, tapez `ha network info`.
10. Redémarrer le Yellow :
    - Dans PuTTY, saisissez `reboot` et appuyez sur **Entrée**.
    - **Résultat** : le système redémarre et vous pouvez observer les journaux de démarrage dès le début.
    - Si la journalisation a été activée, le processus de démarrage est également enregistré dans le fichier journal configuré.

## Sujets connexes

- [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) (en anglais)
- [Ouvrir et fermer le boîtier](/hc/fr/articles/25298668266269)
