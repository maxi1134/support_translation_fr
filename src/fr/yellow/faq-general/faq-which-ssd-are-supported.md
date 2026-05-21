---
zendesk:
  article_id: 25592245613213
  name: Quels SSD sont pris en charge par Home Assistant Yellow ?
  position: 20
  labels: yellow, faq, general
---

Le Yellow dispose d'un connecteur **M.2 M-Key** qui prend en charge les **SSD NVMe** au format M-Keying et de longueur **2230**, **2242**, **2260** ou **2280**.

Le Raspberry Pi CM4 dispose d'une seule voie PCIe 2.0 (Gen 2.0 x1). PCIe est rétrocompatible.
Les SSD NVMe prenant en charge une génération PCIe plus récente ou davantage de voies devraient généralement fonctionner (par exemple, le Samsung 970 EVO Plus MZ-V7S500BW avec une interface PCIe Gen 3.0 x4 est connu pour fonctionner).
Un NVMe haut de gamme n'est pas nécessaire, car l'interface PCIe du CM4 n'est que Gen 2.0 x1.
Un NVMe d'entrée de gamme est généralement suffisant.

Consultez la [liste des modèles connus pour NE PAS fonctionner](/hc/fr/articles/25592268332445).

## Sujets connexes

- [Liste des modèles connus pour NE PAS fonctionner](/hc/fr/articles/25592268332445)
