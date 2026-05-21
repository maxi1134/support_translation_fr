---
zendesk:
  article_id: 34864561522845
  name: Utiliser votre Connect ZWA-2 comme répéteur Z-Wave
  position: 90
  labels: connect zwa-2, getting started
---

Si vous devez renforcer la connexion du maillage Z-Wave vers des nœuds éloignés de votre maison connectée, vous pouvez utiliser le firmware expérimental pour transformer un Connect ZWA-2 en répéteur Z-Wave dédié.

**Note importante :** si vous utilisez actuellement votre Connect ZWA-2 comme contrôleur Z-Wave principal (l'interface connectée à votre Home Assistant ou hub de domotique), n'utilisez pas ce firmware. Si vous souhaitez utiliser votre Connect ZWA-2 comme coordinateur mais placé à l'écart de votre système Home Assistant, consultez la [documentation Portable Z-Wave](https://www.home-assistant.io/blog/2025/10/13/portable-z-wave-with-wifi-and-poe/) (en anglais). Une fois converti en répéteur, l'appareil ne fonctionnera plus comme contrôleur tant qu'il ne sera pas reflashé avec le firmware d'origine via le site [Open Home Foundation's Toolbox](https://toolbox.openhomefoundation.org/) (en anglais).

## Étapes pour flasher le firmware répéteur

1. Avec un PC, un Mac ou un appareil Linux et un navigateur web moderne (Chrome est recommandé pour la meilleure prise en charge de la communication série), accédez à la [page Toolbox du Connect ZWA-2 de l'Open Home Foundation](https://toolbox.openhomefoundation.org/home-assistant-connect-zwa-2/) (en anglais).
2. Branchez le Connect ZWA-2 à votre ordinateur à l'aide du câble USB inclus.
3. Sélectionnez « Install Repeater Firmware » et suivez l'assistant.
4. Une fenêtre contextuelle s'affichera pour vous demander de choisir un appareil série. Choisissez l'entrée correspondant à votre Connect ZWA-2.
5. Dans la boîte de dialogue suivante, sélectionnez le firmware « Repeater » (marqué comme expérimental).
6. Attendez la fin du processus de flashage. Ne déconnectez pas l'appareil tant que le navigateur n'a pas indiqué que le processus est terminé.
7. Une fois terminé, débranchez l'appareil et placez-le à l'endroit où vous souhaitez étendre votre portée. Utilisez un adaptateur d'alimentation USB standard (fournissant 5&nbsp;V 1&nbsp;A ou plus) pour alimenter le Connect ZWA-2.
8. Pour que votre répéteur Connect ZWA-2 soit détecté, vous devez activer le mode d'inclusion sur votre contrôleur, puis utiliser un outil d'éjection de carte SIM pour appuyer sur le bouton de réinitialisation du ZWA-2 afin de le mettre en mode appairage.

### Comprendre le mode répéteur

En mode répéteur, le Connect ZWA-2 fonctionne comme un nœud de routage. Il ne nécessite pas de Wi-Fi ni d'autre connexion réseau à votre Home Assistant ; il a uniquement besoin d'une connexion au maillage Z-Wave de votre contrôleur et d'une source d'alimentation USB. Cela vous permet de combler les zones non couvertes de votre réseau et d'ajouter à votre réseau Z-Wave des appareils plus éloignés via ce répéteur. Le Connect ZWA-2 fonctionne avec toutes les marques de contrôleurs Z-Wave et opère comme un appareil Z-Wave standard.

Comme Z-Wave Long Range n'est pas une norme maillée, il ne peut pas tirer parti des répéteurs. Si vous souhaitez plutôt déplacer votre Connect ZWA-2 à un meilleur emplacement chez vous pour mieux atteindre les appareils Long Range, consultez la [solution Portable Z-Wave](https://www.home-assistant.io/blog/2025/10/13/portable-z-wave-with-wifi-and-poe/) (en anglais).
