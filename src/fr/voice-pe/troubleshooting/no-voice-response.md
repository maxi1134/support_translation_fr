---
zendesk:
  article_id: 25800392162717
  name: Je n'obtiens pas de réponse vocale du Home Assistant Voice Preview Edition
  position: 60
  labels: voice pe, troubleshooting, no response
---

## Symptôme

Mon assistant vocal me comprend et traite la commande, mais je n'obtiens pas de réponse vocale.

## Description

La réponse vocale est générée dans Home Assistant par l'un de nos moteurs de synthèse vocale (TTS) pris en charge. L'appareil assistant vocal récupère ensuite le fichier audio depuis Home Assistant et le lit. Ce processus de récupération ne fonctionne que si Home Assistant peut communiquer sa propre URL à l'appareil. Si vous avez une configuration réseau complexe, ou si vous avez modifié ce paramètre par le passé, l'URL communiquée pourrait être incorrecte.

## Résolution

Pour résoudre ce problème, suivez les étapes ci-dessous.

### Conditions préalables

- Vous avez besoin des droits d'administrateur sur Home Assistant.

### Pour dépanner la connexion à l'appareil assistant vocal

1. Assurez-vous que l'appareil assistant vocal peut joindre Home Assistant via l'URL locale Home Assistant (depuis l'intérieur de votre réseau, pas via l'URL externe que vous utilisez pour accéder à Home Assistant depuis l'extérieur).
   1. Allez dans votre [profil utilisateur](https://my.home-assistant.io/redirect/profile/) et activez le **Mode avancé**.
   2. Allez dans [**Paramètres** > **Système** > **Réseau**](https://my.home-assistant.io/redirect/network/).
   3. Modifiez votre URL Home Assistant **Réseau local** vers une URL accessible localement qui pointe vers Home Assistant.
   4. Pour la plupart des utilisateurs, l'option **Automatique** fonctionne et est recommandée.

   ![Capture d'écran des paramètres réseau](/static/img/voice-pe/local_network_automatic.png)

2. Une autre raison de l'échec de la connexion peut être l'utilisation d'un [certificat SSL configuré directement dans Home Assistant](https://www.home-assistant.io/integrations/http/) (en anglais).
   - L'appareil assistant vocal rejette les certificats SSL invalides.
   - Si le certificat est expiré, votre navigateur vous le signalera.
   - Créez un nouveau certificat SSL.
