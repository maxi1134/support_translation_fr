---
zendesk:
  article_id: 25800488193949
  name: Impossible de se connecter au Wi-Fi lors de la configuration du Home Assistant Voice Preview Edition
  position: 80
  labels: voice pe, troubleshooting, Wi-Fi
---

## Symptôme

Lors de la configuration de l'appareil, vous ne pouvez pas connecter l'appareil à votre Wi-Fi.

## Résolution

Essayez les étapes suivantes :

1. Sur votre téléphone, assurez-vous que le Bluetooth est activé.
2. Assurez-vous que l'application Home Assistant Companion a la permission Bluetooth :
   - Sur iPhone, allez dans **Réglages** > **Confidentialité et sécurité** et activez **Bluetooth** pour Home Assistant.
   - Si vous utilisez un téléphone Android, assurez-vous que la localisation précise est activée.
     - Allez dans **Paramètres** > **Applications** > **Home Assistant** > **Autorisations** et activez **Localisation**, **Toujours autoriser** et **Utiliser la localisation précise**.
3. Si vous avez des SSID (noms de Wi-Fi) différents pour les réseaux Wi-Fi 2,4&nbsp;GHz et 5&nbsp;GHz, veillez à utiliser les identifiants du réseau 2,4&nbsp;GHz.
4. Si vous utilisez un proxy Bluetooth :
   - Assurez-vous que le proxy est proche de l'appareil et du serveur Home Assistant.
   - Si cela ne fonctionne toujours pas, essayez un autre proxy Bluetooth.
