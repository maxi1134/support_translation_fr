---
zendesk:
  article_id: 29751691427741
  name: Utiliser un appareil proxy pour connecter Home Assistant Connect ZWA-2
  position: 80
  labels: connect-zwa-2
---

Si vous devez placer le Connect ZWA-2 loin de votre système Home Assistant, vous pouvez exécuter Z-Wave JS sur un autre système et connecter celui-ci à Home Assistant.

Cela vous permet de brancher le Home Assistant Connect ZWA-2 à un endroit plus proche de vos appareils.

## Conditions préalables

- Un système qui peut servir de proxy et remplit les conditions suivantes :
  - dispose d'une connexion Ethernet à votre réseau (le Wi-Fi sera moins fiable).
  - dispose d'un port USB-A libre.
  - peut exécuter des conteneurs (par exemple, un système Raspberry Pi avec Docker installé).
  - est situé dans un endroit où il y a de la place pour placer le Connect ZWA-2 de manière à ce que l'antenne soit en position verticale.
- Un hub de domotique Home Assistant, par exemple un Home Assistant Green.
  - Si Home Assistant n'est pas encore installé sur le hub, [suivez ces étapes](https://www.home-assistant.io/installation/) (en anglais).
- Home Assistant 2025.8 ou plus récent installé sur votre hub de domotique.
- Home Assistant Connect ZWA-2 avec un câble USB-C vers USB-A (inclus dans la boîte).

## Pour connecter le Home Assistant ZWA-2 via un appareil proxy

1. [Trouvez un bon emplacement](/hc/fr/articles/28670284336925) pour le Home Assistant Connect ZWA-2.
2. [Assemblez-le](/hc/fr/articles/28685750450205).
3. Branchez votre Connect ZWA-2 à ce système via USB.
4. [Installez le conteneur Z-Wave JS UI](https://zwave-js.github.io/zwave-js-ui/#/getting-started/docker) (en anglais) sur ce système.
5. [Configurez ce système Z-Wave JS UI](https://zwave-js.github.io/zwave-js-ui/#/usage/setup?id=setup) (en anglais) :
   1. Activez les options **WS Server** et **mDNS**.
   2. Notez l'adresse IP de ce système et le port du serveur (par défaut : 3000).
6. **Option** : il est également possible de migrer votre réseau Z-Wave existant vers ce nouveau système [via les paramètres](https://community.home-assistant.io/t/switching-z-wave-js-addons-with-minimal-downtime-z-wave-js-official-to-z-wave-js-ui-community/409904) (en anglais).
7. **Résultat** : le système Z-Wave JS UI devrait maintenant être détecté par Home Assistant.
   - **Dépannage** : s'il n'est pas détecté, vous pouvez le configurer manuellement.
     - Sur votre système Home Assistant, allez dans [**Paramètres** > **Appareils et services**](https://my.home-assistant.io/redirect/integrations/).
     - Ajoutez un hub Z-Wave en utilisant une **Méthode d'installation personnalisée**.
     - Veillez à *décocher* l'option **Utiliser l'application Z-Wave Supervisor**.
     - Renseignez l'adresse IP du système Z-Wave JS UI (par exemple `ws://IP-ADDRESS:3000`).

## Sujets connexes

- [Trouver un bon emplacement d'installation](/hc/fr/articles/28670284336925)
- [Assembler le Connect ZWA-2](/hc/fr/articles/28685750450205)
- [Installer un conteneur Z-Wave JS UI](https://zwave-js.github.io/zwave-js-ui/#/getting-started/docker) (en anglais)
- [Configurer un système Z-Wave JS UI](https://zwave-js.github.io/zwave-js-ui/#/usage/setup?id=setup) (en anglais)
- [Paramètres Z-Wave JS](https://community.home-assistant.io/t/switching-z-wave-js-addons-with-minimal-downtime-z-wave-js-official-to-z-wave-js-ui-community/409904) (en anglais)
