---
zendesk:
  article_id: 25410366475165
  name: À propos des LED du Home Assistant Yellow
  position: 20
  labels: yellow, about-the-device, status
---

Le Home Assistant Yellow dispose de 4 LED :

- LED rouge (D4) : LED d'alimentation
- LED verte (D5) : LED d'activité
- LED jaune (D6) : LED d'état système du Home Assistant Yellow
- LED bleue (D2) : LED radio. Indique le trafic réseau sur la radio. La radio peut être utilisée pour Zigbee ou Thread. Le comportement de la LED est le même dans les deux cas.

<img src="/static/img/yellow/yellow_heartbeat_yellow_led.webp" alt="Clip montrant 3 LED. La rouge est allumée en continu, la verte clignote et la LED jaune clignote selon un motif de battement de cœur" width="350">

- Le comportement des LED rouge et verte est similaire à celui des LED rouge et verte d'un Raspberry Pi.
- La LED jaune est spécifique au Home Assistant Yellow. Elle indique des informations propres à Home Assistant.

## LED d'alimentation (rouge)

La LED d'alimentation indique si le CM4 est alimenté. Si la LED est éteinte, vérifiez l'alimentation. Si la LED reste éteinte, débranchez l'alimentation et vérifiez que le CM4 est correctement positionné sur le PCB du Yellow.

## LED d'activité (verte)

La LED d'activité indique différents états du firmware et du bootloader au démarrage. Si le CM4 ne démarre pas, le motif indique la raison. Consultez le tableau des codes de clignotement d'avertissement de la LED dans la documentation Raspberry Pi. Une fois Home Assistant OS démarré, la LED verte indique l'activité. L'activité est définie comme l'utilisation du disque (eMMC/NVMe) ou la charge CPU.

## LED d'état système (jaune)

### Home Assistant OS

| Motif                                                                                           | Description                                          |
| ----------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| Éteinte                                                                                         | Le système est en mode firmware EEPROM ou bootloader. |
| Battement de cœur                                                                                       |
| <img src="/static/img/yellow/yellow_heartbeat_yellow_led.webp" alt="LED en battement de cœur" width="350"> | Home Assistant OS est en cours d'exécution.       |

## Installateur Home Assistant OS pour Yellow sur CM4 : motifs LED lors de l'installation

Ces motifs LED ne s'appliquent que lorsque vous exécutez l'installateur Home Assistant OS sur un Raspberry Pi Compute Module 4 (CM4). Ils ne s'appliquent pas lors du fonctionnement normal.

Comme l'installateur Home Assistant OS n'est pas utilisé pour le Raspberry Pi Compute Module 5, cette section ne s'applique pas à l'installation sur CM5.

| Motif LED jaune                                                                                   | Signification                                                                                                                       |
| ------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Éteinte                                                                                           | Le système est en mode firmware EEPROM ou bootloader.                                                                               |
| Clignotement régulier (~30 s) ![Clignotement régulier](/static/img/yellow/led-pattern-blink-steady.webp) | L'installateur démarre.                                                                                                       |
| Allumée en continu (5 s)                                                                          | L'installateur a démarré avec succès et s'est connecté à Internet.                                                                  |
| Allumée en continu (plus de 5 s)                                                                  | Indique un problème réseau si elle ne passe pas en clignotement rapide après le clignotement régulier.                              |
| Clignotement rapide (~3-5 min) ![Clignotement rapide](/static/img/yellow/led-pattern-install-blink-fast.webp) | Téléchargement et installation de Home Assistant OS.                                                                            |
| Éteinte                                                                                           | L'installateur a terminé. La LED verte clignote quelques fois avant de s'éteindre. Seule la LED rouge reste allumée.                |

## Sujets connexes

- [Désactiver les voyants d'état du Home Assistant Yellow](/hc/fr/articles/28604930148637)
- [Activer les voyants d'état du Home Assistant Yellow](/hc/fr/articles/28604934687261)
