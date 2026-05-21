---
zendesk:
  article_id: 25455225584541
  name: Mon Home Assistant Yellow n'allume que la LED rouge.
  position: 160
  labels: yellow, troubleshooting
---


**Note** : la résolution décrite ci-dessous ne s'applique qu'à la révision 1.2 et antérieures. À partir de la révision 1.3, il n'y a plus de cavalier JP2 pouvant causer ce problème.

Il est très probable que votre Compute Module soit en mode USB boot. Assurez-vous que le cavalier JP2 n'est pas connecté. Cela signifie que le cavalier ne touche qu'une seule des broches, et non les deux.

![Image montrant l'emplacement du cavalier JP2 sur une carte Yellow version 1.2](/static/img/yellow/faq-check-jp2.jpeg)
