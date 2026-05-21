---
zendesk:
  article_id: 26125034371357
  name: Message d'erreur "Connection failed" sur Home Assistant Connect ZBT-1
  position: 30
  labels: connect-zbt-1, troubleshooting
---

## Symptôme

J'essaie de mettre à jour le firmware du Connect&nbsp;ZBT-1 à l'aide d'Ubuntu et de Chromium. J'obtiens un message indiquant que la connexion a échoué.

## Résolution

1. Assurez-vous que la prise en charge du branchement à chaud est activée, [comme décrit dans cette publication du forum Ubuntu](https://forum.snapcraft.io/t/chromium-cant-open-serial-port-on-ubuntu-22-04/31139/6)
2. Assurez-vous que votre utilisateur est ajouté au groupe `dialout` : `sudo adduser [username] dialout`
3. Redémarrez votre système.
4. Réessayez.

## Sujets connexes

- [Publication du forum Ubuntu sur l'activation du branchement à chaud](https://forum.snapcraft.io/t/chromium-cant-open-serial-port-on-ubuntu-22-04/31139/6)
