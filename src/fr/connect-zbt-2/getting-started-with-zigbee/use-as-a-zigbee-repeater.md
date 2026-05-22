---
zendesk:
  article_id: 34864625886493
  name: Utiliser votre Connect ZBT-2 comme répéteur Zigbee (routeur)
  position: 50
  labels: connect-zbt-2, getting-started
productName: Home Assistant Connect&nbsp;ZBT-2
---

Si vous cherchez un moyen de renforcer la connexion vers des appareils éloignés chez vous, vous pouvez utiliser un firmware expérimental pour transformer un Connect&nbsp;ZBT-2 en répéteur Zigbee (également appelé routeur Zigbee). Ce firmware nécessite davantage de tests : si vous recherchez une stabilité maximale, ne l'utilisez pas.

**Note importante** : si vous utilisez votre Connect&nbsp;ZBT-2 comme coordinateur Zigbee (c'est-à-dire comme adaptateur Zigbee connecté à votre système), vous ne devez pas utiliser ce firmware. Lorsqu'un Connect&nbsp;ZBT-2 est converti en routeur, il ne fonctionnera plus comme coordinateur Zigbee tant qu'il ne sera pas reflashé avec le firmware d'adaptateur d'origine via le site [Open Home Foundation's Toolbox](https://toolbox.openhomefoundation.org/) (en anglais).

## Étapes pour flasher le firmware répéteur (routeur)

1. Avec un PC, un Mac ou un appareil Linux et un navigateur web moderne (Chrome est connu pour donner de meilleurs résultats sur davantage de systèmes), accédez à la [page Toolbox du Connect&nbsp;ZBT-2 de l'Open Home Foundation](https://toolbox.openhomefoundation.org/home-assistant-connect-zbt-2/) (en anglais).
2. Branchez le Connect&nbsp;ZBT-2 au système via le câble USB inclus.
3. Sélectionnez « Install Firmware », puis cliquez sur le bouton « Install Firmware ».
4. Une fenêtre contextuelle devrait apparaître pour vous demander quel appareil série choisir, soit le JTAG, soit le ZBT-2.
5. Dans la boîte de dialogue suivante, choisissez le firmware « Repeater (router) » marqué comme expérimental.
6. Attendez la fin du processus de flashage et ne déconnectez pas l'appareil tant qu'on ne vous y invite pas.
7. Une fois terminé, placez l'appareil à l'endroit où vous souhaitez l'utiliser. Utilisez ensuite un chargeur USB (fournissant 5&nbsp;V 1&nbsp;A ou plus) pour alimenter le Connect&nbsp;ZBT-2.
8. Home Assistant devrait le détecter immédiatement [lorsque vous recherchez de nouveaux appareils](https://www.home-assistant.io/integrations/zha/#adding-devices) (en anglais). S'il n'est pas détecté, vous pouvez lancer l'appairage en utilisant un outil d'éjection de carte SIM pour appuyer sur le [bouton de réinitialisation](/hc/fr/articles/31369010717213).

### Comprendre le mode répéteur

En mode répéteur, le Connect&nbsp;ZBT-2 fonctionne comme un appareil routeur Zigbee. Il ne nécessite pas de Wi-Fi ni d'autre connexion réseau à votre Home Assistant ; il a uniquement besoin d'une connexion au maillage Zigbee de votre contrôleur et d'une source d'alimentation USB. Le Connect&nbsp;ZBT-2 fonctionne avec toutes les marques de coordinateurs Zigbee et opère comme un appareil Zigbee standard. Cela vous permet de combler les zones non couvertes de votre réseau et d'ajouter à votre réseau Zigbee des appareils plus éloignés via ce répéteur. Il est possible d'ajouter des appareils via le répéteur [en suivant ces étapes](https://www.home-assistant.io/integrations/zha/#using-router-devices-to-add-more-devices) (en anglais).
