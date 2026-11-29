---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Контролер
  icon: controller
  position: 110
categories:
- network infrastructure
item_ids:
- ae2:controller
---
# Контролер

<BlockImage id="controller" p:state="online" scale="8" />

Контролер — це маршрутизаційний центр [ME-мережі](../ae2-mechanics/me-network-connections.md).
Без нього мережа є «автономною» і може мати щонайбільше 8 [пристроїв](../ae2-mechanics/devices.md), що використовують канали.

В одній [ME-мережі](../ae2-mechanics/me-network-connections.md) не може бути 2 контролерів.

Контролер надає 32 [канали](../ae2-mechanics/channels.md) на грань.

Для роботи контролеру потрібно 6 AE/т на кожен блок контролера. Кожен блок контролера може зберігати 8000 AE, тож для більших мереж може знадобитися додаткове
сховище енергії. Подробиці дивіться в розділі [енергія](../ae2-mechanics/energy.md).

Мультиблоки контролера можна будувати досить вільно.

<GameScene zoom="2" background="transparent">
  <ImportStructure src="../assets/assemblies/controllers.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Проте треба дотримуватися кількох правил:

1.  Усі блоки контролера в [ME-мережі](../ae2-mechanics/me-network-connections.md) мають бути з'єднані; інакше блоки стануть червоними.
2.  Розмір контролера має вміщатися в 7x7x7; інакше він стане червоним.
3.  У блока контролера можуть бути 2 сусідні блоки щонайбільше по одній осі; якщо блок порушує це правило, він вимкнеться й стане червоним.

<GameScene zoom="2" background="transparent">
  <ImportStructure src="../assets/assemblies/controller_rules.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Якщо всі правила дотримано й живлення є, контролер світитиметься й
змінюватиме кольори.

Клацнувши ПКМ по контролеру, Ви відкриєте той самий інтерфейс, що й у мережевого інструмента (<ItemLink id="network_tool" />).

## Рецепт

<RecipeFor id="controller" />
