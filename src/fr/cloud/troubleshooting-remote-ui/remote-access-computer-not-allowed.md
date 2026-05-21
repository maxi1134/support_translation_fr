---
zendesk:
  article_id: 26205125179549
  name: Accès à distance - Ordinateur non autorisé
  position: 30
  labels: cloud
---

## Connexion avec des réseaux de confiance : votre ordinateur n'est pas autorisé

### Symptôme

Lorsque vous essayez d'accéder à l'interface utilisateur de Home Assistant, vous voyez le message :

- **You're about to give `https://somekey.ui.nabu.casa/` access to your Home Assistant instance. Logging in with Trusted Networks. Login aborted: Your computer is not allowed.**

    <img src="/static/img/cloud/login-trusted-networks-01.png" alt="Impossible de se connecter à Home Assistant Cloud">

### Cause

Ce message indique que vous avez configuré des [réseaux de confiance](https://www.home-assistant.io/docs/authentication/providers/#trusted-networks) (en anglais) dans le fichier `configuration.yaml`. En raison de la manière dont [l'accès à distance est configuré](/hc/fr/articles/25619268678557), vous ne pouvez pas utiliser `trusted_networks` via l'URL cloud.

### Résolution

Il existe deux façons de résoudre ce problème. L'option 1 consiste à ne pas utiliser de réseaux de confiance du tout. L'option 2 consiste à utiliser les réseaux de confiance, mais uniquement en local.

#### Option 1 : ne pas utiliser `trusted_networks`

1. Ouvrez votre fichier `configuration.yaml`.
2. Supprimez l'intégralité de la section `type: trusted_networks`.

   ```yaml
   homeassistant:
   auth_providers:
     - type: trusted_networks
       trusted_networks:
         - 192.168.0.0/24
   ```

3. Si vous le souhaitez, [configurez l'authentification multifacteur](https://www.home-assistant.io/docs/authentication/multi-factor-auth/) (en anglais).
4. Pour appliquer les nouveaux paramètres réseau, redémarrez Home Assistant.
5. Connectez-vous avec vos identifiants et l'authentification multifacteur.

#### Option 2 : continuer à utiliser `trusted_networks`, mais uniquement en local

1. Ouvrez votre fichier `configuration.yaml`.
2. Assurez-vous qu'en plus de `type: trusted_networks`, vous avez également une section `type: homeassistant`.

   ```yaml
   homeassistant:
   auth_providers:
     - type: homeassistant
     - type: trusted_networks
       trusted_networks:
         - 192.168.0.0/24
   ```

3. Si vous le souhaitez, [configurez l'authentification multifacteur](https://www.home-assistant.io/docs/authentication/multi-factor-auth/) (en anglais).
4. Pour appliquer les nouveaux paramètres réseau, redémarrez Home Assistant.
5. Sur l'écran de connexion, choisissez **Home Assistant Local**.
   - Connectez-vous avec vos identifiants et l'authentification multifacteur.
