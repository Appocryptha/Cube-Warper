---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: ME Інтерфейс
  icon: interface
  position: 210
categories:
- devices
item_ids:
- ae2:interface
- ae2:cable_interface
---

# ME Інтерфейс

<Row gap="20">
<BlockImage id="interface" scale="8" />
<GameScene zoom="8" background="transparent">
  <ImportStructure src="../assets/blocks/cable_interface.snbt" />
</GameScene>
</Row>

Інтерфейс діє як невелика скриня та резервуар для рідини, що наповнюється зі [сховища мережі](../ae2-mechanics/import-export-storage.md) і спорожняється в нього
залежно від того, запас чого Ви налаштували в його слотах. Він намагається зробити це за один ігровий такт, тож може наповнюватися
або спорожнятися до 9 стаків за ігровий такт, що робить його швидким способом імпорту чи експорту, якщо у Вас є швидкі труби для предметів.

Ще одна корисна риса: більшість резервуарів для рідини можуть зберігати лише 1 тип рідини, а інтерфейси — до 9, а ще й предмети.
По суті, це просто скрині/резервуари для кількох рідин із деякими додатковими функціями, і Ви можете вимкнути ці додаткові функції,
не під'єднуючи інтерфейси до жодної мережі.
Тож вони корисні в деяких нішевих випадках, коли потрібно зберігати невелику кількість різноманітних речей.

## Як інтерфейс працює всередині

Як сказано вище, інтерфейс — це, по суті, скриня/резервуар із приєднаними супер-пупер шинами імпорту (<ItemLink id="import_bus" />)
та експорту (<ItemLink id="export_bus" />) і купою випромінювачів рівня (<ItemLink id="level_emitter" />).

<GameScene zoom="3" interactive={true}>
  <ImportStructure src="../assets/assemblies/interface_internals.snbt" />

  <BoxAnnotation color="#dddddd" min="1.3 0.3 1.3" max="9.7 1 1.7">
        Купа випромінювачів рівня, що керують запитуваною кількістю запасу
        <GameScene zoom="4" background="transparent">
        <ImportStructure src="../assets/blocks/level_emitter.snbt" />
        </GameScene>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1.3 4 1.3" max="9.7 4.7 1.7">
        Купа випромінювачів рівня, що керують запитуваною кількістю запасу
        <GameScene zoom="4" background="transparent">
        <ImportStructure src="../assets/blocks/level_emitter.snbt" />
        </GameScene>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1.3 1.3 1.3" max="9.7 2 1.7">
        Купа супер-пупер шин імпорту, які передають 1 стак за ігровий такт
        <GameScene zoom="4" background="transparent">
        <ImportStructure src="../assets/blocks/import_bus.snbt" />
        </GameScene>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1.3 3 1.3" max="9.7 3.7 1.7">
        Купа супер-пупер шин експорту, які передають 1 стак за ігровий такт
        <GameScene zoom="4" background="transparent">
        <ImportStructure src="../assets/blocks/export_bus.snbt" />
        </GameScene>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1 2 1" max="10 3 2">
        9 окремих внутрішніх слотів
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="15" />
</GameScene>

## Особливі взаємодії

Інтерфейси також мають кілька особливих функцій у взаємодії з іншими [пристроями](../ae2-mechanics/devices.md) AE2:

<ItemLink id="storage_bus" /> на ненастроєному інтерфейсі подає все [сховище мережі](../ae2-mechanics/import-export-storage.md)
інтерфейсу в мережу шини зберігання так, ніби мережа інтерфейсу — одна велика скриня, на яку поставили шину зберігання.
Якщо вказати в слотах фільтра інтерфейсу предмет для запасу, це вимикається.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/interface_storage.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Постачальники шаблонів мають особливу взаємодію з інтерфейсами в [підмережах](../ae2-mechanics/subnetworks.md): якщо інтерфейс не налаштовано,
постачальник повністю пропускає інтерфейс і надсилає предмети безпосередньо до [сховища](../ae2-mechanics/import-export-storage.md) цієї підмережі,
не заповнюючи інтерфейс партіями складників рецепта і, що важливіше, не вставляючи наступну партію, доки у сховищі не з'явиться місце.

<GameScene zoom="6" background="transparent">
<ImportStructure src="../assets/assemblies/provider_interface_storage.snbt" />

<BoxAnnotation color="#dddddd" min="2.7 0 1" max="3 1 2">
        Інтерфейс (має бути плоским, а не повнорозмірним блоком)
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 0 0" max="1.3 1 4">
        Шини зберігання
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 0 0" max="1 1 4">
        Місця, куди Ви хочете надсилати предмети постачальником шаблонів (кілька машин або кілька граней однієї машини)
  </BoxAnnotation>

<IsometricCamera yaw="185" pitch="30" />
</GameScene>

## Варіанти

Інтерфейси бувають у 2 різних варіантах: звичайний і плоский/[кабельний компонент](../ae2-mechanics/cable-subparts.md). Це впливає на те, з яких саме сторін можна звертатися до їхнього інвентаря
і чи забезпечують вони мережеве з'єднання.

*   Звичайні інтерфейси дозволяють надсилати предмети в інвентар, забирати з нього й користуватися ним з усіх сторін і, як більшість машин AE2, діють
    як кабель, що забезпечує мережеве з'єднання з усіх сторін.

*   Плоскі інтерфейси — це [кабельні компоненти](../ae2-mechanics/cable-subparts.md), тож на один кабель можна поставити кілька, що дає змогу створювати компактні механізми.
    Вони дозволяють надсилати предмети в інвентар, забирати з нього й користуватися ним зі своєї грані, але не забезпечують мережевого з'єднання на цій грані.

Інтерфейси можна перемикати між звичайним і плоским варіантами в сітці створення.

## Налаштування

Верхні слоти інтерфейсу визначають, запас чого він має підтримувати всередині себе. Коли Ви кладете в них предмет
або перетягуєте його з JEI/REI, з'являється гайковий ключ, за допомогою якого можна вказати кількість.

Клацніть ПКМ ємністю з рідиною (наприклад, відром або резервуаром), щоб встановити фільтром саму рідину, а не предмет-відро чи резервуар.

## Покращення

Інтерфейс підтримує такі [покращення](upgrade_cards.md):

*   <ItemLink id="fuzzy_card" /> дозволяє шині фільтрувати за рівнем пошкодження та/або ігнорувати NBT предмета
*   <ItemLink id="crafting_card" /> дозволяє інтерфейсу надсилати запити на створення до Вашої системи [автоматичного створення](../ae2-mechanics/autocrafting.md),
    щоб отримати потрібні предмети. Спочатку він намагається взяти предмети зі сховища і лише потім надсилає запит
    на створення нового предмета.

## Пріоритет

Пріоритет можна встановити, натиснувши гайковий ключ у верхньому правому куті вікна. Інтерфейси з вищим пріоритетом отримують свої предмети
раніше, ніж ті, що мають нижчий,

## Рецепти

<Recipe id="network/blocks/interfaces_interface" />

<RecipeFor id="cable_interface" />
