---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: МЕ шина перемикання
  icon: toggle_bus
  position: 110
categories:
- network infrastructure
item_ids:
- ae2:toggle_bus
- ae2:inverted_toggle_bus
---

# МЕ шина перемикання

<GameScene zoom="8" background="transparent">
<ImportStructure src="../assets/assemblies/toggle_bus.snbt" />
<IsometricCamera yaw="195" pitch="30" />
</GameScene>

Шина, що працює подібно до предмета <ItemLink id="fluix_glass_cable" /> чи інших кабелів, але
її з'єднання можна вмикати й вимикати редстоуном. Так можна відрізати
частину [ME-мережі](../ae2-mechanics/me-network-connections.md).

Коли подається редстоун-сигнал, ця частина вмикає з'єднання, а <ItemLink id="inverted_toggle_bus" /> працює навпаки:
з'єднання натомість вимикається.

Зверніть увагу: перемикання може спричинити перезавантаження мережі та перерахунок підключених пристроїв.

Це [кабельні компоненти](../ae2-mechanics/cable-subparts.md).

## Рецепти

<RecipeFor id="toggle_bus" />

<RecipeFor id="inverted_toggle_bus" />
