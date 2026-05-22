---
zendesk:
  article_id: 25455230601501
  name: Puis-je réinstaller Home Assistant OS sur CM4 avec la clé USB de l'installateur Home Assistant OS pour Yellow ?
  position: 140
  labels: yellow, troubleshooting
---


Par défaut, le Raspberry Pi Compute Module 4 (CM4) essaie de démarrer depuis l'eMMC interne avant d'essayer de démarrer depuis la clé USB. Par conséquent, l'installateur Home Assistant OS pour Yellow ne se lancera que si le CM4 est vide.

Si vous avez un Raspberry Pi Compute Module 4 (CM4) et Home Assistant OS 8.5 ou une version plus récente :

1. Pour effacer les fichiers de démarrage de l'eMMC interne du CM4, maintenez enfoncés simultanément les boutons rouge et bleu au démarrage.
2. Maintenez les deux boutons enfoncés pendant au moins 15 secondes.
   - Le système devrait maintenant à nouveau démarrer depuis la clé USB.

Si vous avez un Raspberry Pi Compute Module 5 (CM5) : vous ne pouvez pas utiliser l'installateur Home Assistant OS depuis une clé USB.

1. Suivez plutôt les étapes spécifiques au CM5 dans [Réinitialiser l'appareil](/hc/fr/articles/25463622043165).
2. Suivez ensuite les étapes de [Réinstaller le système d'exploitation sur un CM5](/hc/fr/articles/25485061432093).

## Sujets connexes

- [Réinitialiser l'appareil](/hc/fr/articles/25463622043165)
- [Réinstaller le système d'exploitation sur un CM5](/hc/fr/articles/25485061432093)
