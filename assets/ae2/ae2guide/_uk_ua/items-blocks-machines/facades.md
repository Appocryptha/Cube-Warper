---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Фасади
  icon: facade
  icon_nbt: '{item: "minecraft:stone"}'
  position: 110
categories:
- network infrastructure
item_ids:
- ae2:facade
---
# Фасади

Фасади допомагають зробити Вашу базу охайнішою. Вони можуть закривати обидва розміри кабелю й виготовлятися з багатьох
видів блоків.

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/facades_1.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Вони можуть закривати всі боки кабелю, але пропускатимуть назовні [компоненти](../ae2-mechanics/cable-subparts.md) і з'єднання кабелю.

<GameScene zoom="6"  interactive={true}>
  <ImportStructure src="../assets/assemblies/facades_2.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Проявіть кмітливість і покращте вигляд своєї бази або створюйте блоки з різними текстурами на кожному боці.

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/assemblies/facades_3.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Приховування фасадів

Фасади приховуються, коли в будь-якій руці Ви тримаєте <a href="network_tool.md">мережевий інструмент</a>.

Із блоками за прихованими фасадами можна взаємодіяти, не знімаючи фасади.

## Рецепт

Покладіть блок, текстуру якого хочете отримати, посередині 4 анкерів для кабелю (<ItemLink id="cable_anchor" />).

![Рецепт фасаду](../assets/diagrams/facade_recipe.png)
