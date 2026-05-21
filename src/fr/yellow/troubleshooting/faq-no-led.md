---
zendesk:
  article_id: 25455205167517
  name: Mon Home Assistant Yellow semble en panne, aucune LED ne s'allume.
  position: 150
  labels: yellow, troubleshooting
---


Le Compute Module 4 ou 5 n'est peut-être pas correctement positionné.

1. [Ouvrez le boîtier du Yellow](/hc/fr/articles/25298668266269) et vérifiez si le PCB vert (CM4 ou CM5) est parallèle au PCB du Yellow.

![Image montrant une vue de côté en gros plan de l'alignement du Compute Module sur la carte Yellow](/static/img/yellow/faq-unseated-side-view.jpeg)

2. Si ce n'est pas le cas, vérifiez si le Compute Module est bien aligné avec le contour blanc sur le PCB du Yellow.
   - Si le module **n'est pas aligné**, alignez-le d'abord avant d'appuyer sur le dissipateur thermique.
     - Pour cela, vous devrez d'abord retirer le dissipateur thermique.
   - Si le PCB vert **est aligné**, appuyez sur le dissipateur thermique aux deux endroits marqués (centrés au-dessus du CPU/SoC) pour enclencher le Compute Module vert en place.

![Image montrant où appuyer sur le dissipateur thermique pour l'enclencher](/static/img/yellow/faq-unseated-cm4-heat-sink-press.jpeg)
