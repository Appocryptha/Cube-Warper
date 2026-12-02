---
navigation:
    parent: epp_intro/epp_intro-index.md
    title: ME Threshold Export Bus
    icon: expatternprovider:threshold_export_bus
categories:
- extended devices
item_ids:
- expatternprovider:threshold_export_bus
---

# ME Threshold Export Bus

<GameScene zoom="8" background="transparent">
  <ImportStructure src="../structure/cable_threshold_export_bus.snbt"></ImportStructure>
</GameScene>

ME Threshold Export Bus працює, коли кількість предмета, що зберігається в ME-мережі, вища або нижча за поріг.

## Приклад

![GUI](../pic/thr_bus_gui1.png)

Поріг для міді встановлено на 128, тож шина експортує мідь, коли її кількість у мережі перевищує 128.

![GUI](../pic/thr_bus_gui2.png)

Поріг той самий, але встановлено режим BELOW (нижче). Шина експортує мідь, коли її кількість у мережі менша за 128.
