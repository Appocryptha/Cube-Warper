---
navigation:
    parent: epp_intro/epp_intro-index.md
    title: ME Threshold Level Emitter
    icon: expatternprovider:threshold_level_emitter
categories:
- extended devices
item_ids:
- expatternprovider:threshold_level_emitter
---

# ME Threshold Level Emitter

<GameScene zoom="8" background="transparent">
  <ImportStructure src="../structure/cable_threshold_level_emitter.snbt"></ImportStructure>
</GameScene>

Він працює як тригер із установленням і скиданням. Він вимикає редстоун-сигнал, коли кількість предмета в мережі менша за
нижній поріг, і вмикає його, коли кількість перевищує верхній поріг.

Наприклад, нехай нижній поріг дорівнює 100, а верхній — 150.

Спочатку мережа порожня, тож випромінювач не активний.

Коли кількість предмета зростає понад 150, випромінювач подає редстоун-сигнал.

Коли кількість падає нижче 150, випромінювач усе ще подає сигнал.

Нарешті, коли кількість опускається нижче 100, випромінювач вимикається.
