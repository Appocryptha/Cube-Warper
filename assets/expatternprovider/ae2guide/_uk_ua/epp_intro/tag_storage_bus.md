---
navigation:
    parent: epp_intro/epp_intro-index.md
    title: ME Tag Storage Bus
    icon: expatternprovider:tag_storage_bus
categories:
- extended devices
item_ids:
- expatternprovider:tag_storage_bus
---

# ME Tag Storage Bus

<GameScene zoom="8" background="transparent">
  <ImportStructure src="../structure/cable_tag_storage_bus.snbt"></ImportStructure>
</GameScene>

ME Tag Storage Bus — це <ItemLink id="ae2:storage_bus" />, яку можна фільтрувати за тегами предметів або рідин і яка підтримує деякі базові логічні оператори.

Ось кілька прикладів:

- Приймати лише необроблену руду

forge:raw_materials/*

- Приймати всі злитки та самоцвіти

forge:ingots/* | forge:gems/*

