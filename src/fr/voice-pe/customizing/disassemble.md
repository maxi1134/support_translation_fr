---
zendesk:
  article_id: 25938306296605
  name: Démonter le boîtier du Home Assistant Voice Preview Edition
  position: 30
  labels: voice pe, customizing
---

Suivez ces étapes si vous avez imprimé en 3D vos propres pièces de boîtier et que vous souhaitez maintenant démonter l'appareil pour utiliser vos propres pièces.

{% hazard "notice" %}

**Risque de dommage à l'équipement**

- Le démontage du boîtier peut annuler la garantie.

{% endhazard %}

## Conditions préalables

{% steps %}
{% prereq %}
{% image "/static/img/voice-pe/voice_disassembly_prereq_small.jpg" "Home Assistant Voice Preview Edition et tournevis" %}
{% stepContent %}

- Home Assistant Voice Preview Edition
- Tournevis cruciforme n°&nbsp;1 et n°&nbsp;2
- Tournevis plat n°&nbsp;4

{% endstepContent %}
{% endprereq %}
{% endsteps %}

## Démonter le boîtier de l'appareil

{% steps %}
{% step "Retirer les patins en caoutchouc et les vis" %}
{% image "/static/img/voice-pe/01_remove_pads_small.png" "Image montrant l'arrière de l'appareil et l'emplacement des patins en caoutchouc" %}
{% stepContent %}

   1. Retirez les 4 patins en caoutchouc (ils ne sont pas collés).
   2. Prenez le tournevis cruciforme et dévissez les 4 vis.

{% endstepContent %}
{% endstep %}

{% step "Retirer le boîtier supérieur" %}
{% image "/static/img/voice-pe/02_remove_top_enclosure_small.png" "Image montrant l'appareil avec le couvercle supérieur retiré" %}
{% stepContent %}

   1. Soulevez le boîtier supérieur.
   2. Si vous souhaitez uniquement remplacer le couvercle supérieur, votre travail est terminé.
      - Vous pouvez maintenant [remonter le boîtier](/hc/fr/articles/25938314528285) avec vos propres pièces.

{% endstepContent %}
{% endstep %}

{% step "Retirer le PCB" %}
{% image "/static/img/voice-pe/03_remove_pcb_screws_small.png" "Image montrant l'emplacement des vis sur le PCB" %}
{% stepContent %}

   - Dévissez les 4 vis qui maintiennent le PCB.

{% endstepContent %}
{% endstep %}

{% step "Retirer le haut-parleur" %}
{% image "/static/img/voice-pe/05_remove_speaker_small.png" "Image montrant l'emplacement des vis sur le haut-parleur" %}
{% stepContent %}

   1. Dévissez les 2 vis qui maintiennent le haut-parleur.
   2. Rangez ces vis séparément ; elles sont plus petites que celles du PCB.
   3. Si vous souhaitez uniquement remplacer le boîtier supérieur et le boîtier inférieur, votre travail est terminé.
      - Vous pouvez maintenant [remonter le boîtier](/hc/fr/articles/25938314528285) avec vos propres pièces.

{% endstepContent %}
{% endstep %}

{% step "Retirer l'interrupteur de coupure du micro" %}
{% image "/static/img/voice-pe/voice_remove_mute_switch_480.webp" "Clip montrant comment retirer l'interrupteur de coupure du micro" %}
{% stepContent %}

   - Tirez doucement sur l'interrupteur de coupure du micro et retirez-le.

{% endstepContent %}
{% endstep %}

{% step "Retirer l'anneau diffuseur LED" %}
{% image "/static/img/voice-pe/voice_remove_diffuser_480.webp" "Clip montrant comment retirer l'anneau diffuseur LED" %}
{% stepContent %}

   1. Glissez le tournevis plat sous l'anneau diffuseur LED.
   2. Faites tourner légèrement le tournevis pour détacher l'anneau diffuseur LED.

{% endstepContent %}
{% endstep %}

{% step "Retirer la molette et le bouton central" %}
{% image "/static/img/voice-pe/voice_remove_dial_480.webp" "Clip montrant comment retirer la molette et le bouton central" %}
{% stepContent %}

   1. Repérez la fente à l'arrière du PCB.
   2. Maintenez votre doigt sur le bouton central pour éviter que l'encodeur rotatif situé sous le bouton ne se démonte accidentellement.
   3. Continuez à maintenir le bouton et poussez doucement la pointe du tournevis plat à travers la fente.
   4. Procédez avec précaution et n'appliquez pas trop de force.
   5. Poussez le bouton hors de l'anneau LED.

{% endstepContent %}
{% endstep %}

{% step "Tout est fait !" %}
{% image "/static/img/voice-pe/07_bis_fully_disassembled_small.png" "Image montrant l'appareil entièrement démonté" %}
{% stepContent %}

   - Félicitations ! Vous avez démonté le boîtier de l'appareil.
   - Vous pouvez maintenant [le remonter](/hc/fr/articles/25938314528285) avec vos propres pièces imprimées en 3D.

{% endstepContent %}
{% endstep %}
{% endsteps %}

## Sujets connexes

- [Remonter le boîtier](/hc/fr/articles/25938314528285)
- [Boîtier sur Printables](https://www.printables.com/model/1110526) (en anglais)
- [Boîtier sur Makerworld](https://makerworld.com/models/885769) (en anglais)
