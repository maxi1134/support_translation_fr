---
zendesk:
  article_id: 25938342327581
  name: À propos des broches GPIO internes du Home Assistant Voice Preview Edition
  position: 50
  labels: voice pe, customizing
---

Si vous ouvrez l'appareil, vous pouvez accéder à 2 ensembles de broches GPIO. L'image ci-dessous montre les groupes de broches 1 et 2, situés sur la carte. Cette page décrit également les broches du [port Grove](/hc/fr/articles/25938245892765) accessibles depuis l'extérieur de l'appareil.

 ![Image montrant l'emplacement des groupes de broches 1 et 2 sur la carte](/static/img/voice-pe/voice_pe_internal_pin_headers.jpg)

{% hazard "notice" %}

**Risque de dommage à l'équipement**

- Ouvrir l'appareil et se connecter aux broches GPIO annule la garantie.

{% endhazard %}

{% steps %}
{% step "Connecteur dans le coin" "Groupe de broches GPIO 1" %}
{% image "/static/img/voice-pe/voice_pe_internal_pin_group_01.jpg" "Image montrant l'emplacement du groupe de broches 1 sur la carte" %}
{% stepContent %}

Les broches du groupe 2 se trouvent au centre de la carte. Vous devez [démonter l'appareil](/hc/fr/articles/25938306296605) pour y accéder.

{% hazard "notice" %}

**Risque d'endommagement des composants en raison d'un courant élevé.**

Le courant tiré des broches GPIO doit être limité à 20 milliampères (mA), sinon des dommages à l'ESP32-S3 peuvent survenir.

{% endhazard %}

### Affectation des broches

- `IO47`, `GND`
- `IO42`, `RGBOUT`
- `IO41`, `RGBIN`
- `IO40`, `IO48`

### Broches RGBIN/RGBOUT

- Les broches `RGBIN/RGBOUT` sont connectées aux LED de l'anneau LED supérieur.
- Elles peuvent être utilisées pour connecter des LED supplémentaires de type WS2812.
- `RGBIN` est connectée à l'entrée de la première LED de l'anneau.
- `RGBOUT` est connectée à la sortie de la dernière LED de l'anneau.

{% endstepContent %}
{% endstep %}

{% step "Connecteur au centre de la carte" "Groupe de broches GPIO 2" %}
{% image "/static/img/voice-pe/voice_pe_internal_pin_group_02_center.jpg" "Image montrant l'emplacement du groupe de broches 2 au centre de la carte" %}
{% stepContent %}

Les broches du groupe 2 se trouvent au centre de la carte. Vous devez [démonter l'appareil](/hc/fr/articles/25938306296605) pour y accéder.

### Affectation des broches

- `+3,3 V`, `+5 V`
- `IO02`, `IO39`
- `IO01`, `IO38`
- `RXD`, `TXD`

### Broches d'alimentation (+5 V, +3,3 V)

{% hazard "notice" %}

**Risque d'endommagement des composants en raison d'un courant élevé.**

**Attention aux limites d'alimentation**

- La puissance que vous pouvez tirer des broches d'alimentation (+5&nbsp;V, +3,3&nbsp;V) de ces connecteurs dépend des capacités de l'alimentation utilisée ; la plupart des alimentations USB courantes peuvent fournir 1, 2 ou 3&nbsp;ampères.
- Les alimentations de marques réputées sont étiquetées avec leurs capacités (tension, courant).
- Quelle que soit l'alimentation, n'essayez pas de tirer plus de 2&nbsp;ampères (au total) des broches +5&nbsp;V et +3,3&nbsp;V. Tirer plus de courant que cela depuis ces broches peut endommager des composants du Voice Preview Edition et le faire cesser de fonctionner.
- Si vous essayez de tirer plus de courant que votre alimentation USB ne peut en fournir, elle peut devenir très chaude et/ou s'éteindre brusquement.
- Veillez à ne pas dépasser les capacités de votre alimentation/port USB.

{% endhazard %}

### Broches TXD et RXD de l'ESP32-S3

- Les broches `U0TXD` et `U0RXD` (série/UART) de l'ESP32-S3 ne sont pas utilisées par le firmware livré avec le Home Assistant Voice Preview Edition.
- Si vous souhaitez consulter les journaux et/ou réinstaller l'ESP32-S3, utilisez le port USB intégré.

{% endstepContent %}
{% endstep %}

{% step "Port Grove" "Groupe de broches GPIO 3" %}
{% image "/static/img/voice-pe/voice_pe_internal_pin_group_03_grove_port.jpg" "Image montrant l'emplacement du port Grove" %}
{% stepContent %}

Les broches du port Grove sont accessibles depuis l'extérieur de l'appareil.

{% hazard "notice" %}

**Risque de dommage aux composants en raison d'un courant élevé.**

- Le courant tiré des broches GPIO doit être limité à 20&nbsp;milliampères (mA), sinon des dommages à l'ESP32-S3 peuvent survenir.

{% endhazard %}

### Affectation des broches

- `SCL`, `SDA`, `5V`, `GND`

### Commutation d'alimentation de la broche +5V

- Le port d'extension Grove dispose d'un « commutateur de charge » sur sa broche +5&nbsp;V.
- Il est contrôlé par la broche GPIO&nbsp;46 de l'ESP32-S3.
- L'alimentation n'est pas disponible sur la broche +5&nbsp;V du port Grove tant que cette broche GPIO n'est pas activée (haut).

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Démonter l'appareil](/hc/fr/articles/25938306296605)
- [Remonter l'appareil](/hc/fr/articles/25938314528285)
- [Connecter un capteur au port Grove](/hc/fr/articles/25938245892765)
- [Qu'est-ce que l'écosystème Grove de Seeed](https://wiki.seeedstudio.com/Grove_System/) (en anglais)
