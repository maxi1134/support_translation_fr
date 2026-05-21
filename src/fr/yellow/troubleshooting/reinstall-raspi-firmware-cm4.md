---
zendesk:
  article_id: 25455063533853
  name: La LED verte du Home Assistant Yellow clignote 4 fois court et 5 fois long
  position: 20
  labels: yellow, troubleshooting
---

## Symptôme

Vous avez un Home Assistant Yellow avec un Compute Module 4 et la LED verte clignote 4 fois court et 5 fois long.

## Cause : erreur de firmware

Ce motif LED indique une erreur de firmware sur le Compute Module 4 (CM4).

## Résolution

Pour résoudre ce problème, vous devez réinstaller le bootloader Raspberry Pi sur le CM4.

### Pour réinstaller le firmware EEPROM Raspberry Pi sur le CM4

1. Ouvrez la procédure de [réinstallation du système d'exploitation sur CM4](/hc/fr/articles/25484982657309).
2. Suivez les étapes 1 à 7 de la section **Option 2 : réinstaller Home Assistant OS avec rpiboot**.
3. Sous Windows, ouvrez la fenêtre Invite de commandes (cmd).
4. Exécutez les commandes suivantes :

    ```text
    cd \
    cd "Program Files (x86)"
    cd "Raspberry Pi"
    rpiboot.exe -d recovery
    ```

    **Résultat** : la LED verte s'allume en continu, puis se met à clignoter.

5. Attendez environ 1 minute.
6. Puis, depuis le Home Assistant Yellow, débranchez le câble d'alimentation.
7. Assurez-vous que le JP1 est réglé sur UART.
8. Sur le Home Assistant Yellow, rebranchez le câble d'alimentation.
   - **Résultat** : le motif de clignotement d'erreur ne devrait plus apparaître.
     - Le motif LED dépend de ce qui est déjà installé sur le Yellow.
     - En principe, le système devrait maintenant démarrer.
     - Si Home Assistant OS est installé, la LED jaune devrait afficher un motif de battement de cœur après environ 5 secondes.

       ![Clip montrant la LED jaune clignotant selon un motif de battement de cœur](/static/img/yellow/yellow_heartbeat_yellow_led.webp)

## Sujets connexes

- [Réinstaller le système d'exploitation sur CM4](/hc/fr/articles/25484982657309)
