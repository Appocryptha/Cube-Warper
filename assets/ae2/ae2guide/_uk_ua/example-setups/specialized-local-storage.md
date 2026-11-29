---
navigation:
  parent: example-setups/example-setups-index.md
  title: Спеціалізоване локальне сховище
  icon: drive
---

# Спеціалізоване локальне сховище

Завдяки одній з [особливих властивостей інтерфейсу](../items-blocks-machines/interface.md#special-interactions), [підмережа](../ae2-mechanics/subnetworks.md) може показувати вміст свого сховища основній мережі, не бачачи сховища основної мережі й займаючи лише 1 [канал](../ae2-mechanics/channels.md).

Це корисно для локального сховища біля якоїсь ферми, щоб предмети не переповнювали Ваше основне сховище.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/local_storage.snbt" />

<BoxAnnotation color="#dddddd" min="4 0 0" max="5 2 1">
        (1) Якийсь спосіб імпорту предметів (у цьому випадку інтерфейс)
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="3 0 0" max="4 1 1">
        (2) ME Привід: містить кілька комірок. Комірки мають бути розмічені на те, що виробляє ферма.
        У комірках можуть бути Картки рівного розподілу та Картки пустоти.
        <Row><ItemImage id="item_storage_cell_4k" scale="2" /> <ItemImage id="equal_distribution_card" scale="2" /> <ItemImage id="void_card" scale="2" /></Row>
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="3 1 0" max="4 2 0.3">
        (3) ME Термінал створення: бачить вміст приводу в підмережі, але не бачить вмісту сховища Вашої основної мережі.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="2 0 0" max="2.3 1 1">
        (4) ME Інтерфейс №2: у налаштуваннях за замовчуванням.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1.7 0 0" max="2 1 1">
        (5) ME шина зберігання: пріоритет вищий, ніж у основного сховища; можна відфільтрувати на те, що виробляє ферма.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 1 0" max="2 2 0.3">
        ME Термінал створення: бачить і вміст сховища основної мережі, *і* вміст підмережі.
  </BoxAnnotation>

<DiamondAnnotation pos="0 0.5 0.5" color="#00ff00">
        До основної мережі
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Налаштування

* Перший пристрій <ItemLink id="interface" /> (1) просто приймає предмети від Вашої ферми й штовхає їх у підмережу.
* Пристрій <ItemLink id="drive" /> (2) містить кілька [комірок](../items-blocks-machines/storage_cells.md). Комірки мають бути
  [розмічені](../items-blocks-machines/cell_workbench.md) на те, що виробляє ферма.
  У комірках можуть бути предмети <ItemLink id="equal_distribution_card" /> і <ItemLink id="void_card" />.
* Другий пристрій <ItemLink id="interface" /> (4) стоїть у налаштуваннях за замовчуванням.
* У пристрою <ItemLink id="storage_bus" /> [пріоритет](../ae2-mechanics/import-export-storage.md#storage-priority) вищий,
  ніж у основного сховища. Його можна відфільтрувати на те, що виробляє ферма.

## Як це працює

* Пристрій <ItemLink id="interface" /> у підмережі показує вміст приводу (пристрій <ItemLink id="drive" />) шині зберігання
  в основній мережі (пристрій <ItemLink id="storage_bus" />). Тож шина зберігання може напряму брати предмети з комірок у приводі й класти їх туди.
* Шині зберігання задано високий [пріоритет](../ae2-mechanics/import-export-storage.md#storage-priority), щоб предмети в першу чергу
  поверталися в підмережу, а не до Вашого основного сховища.
* Важливо: якщо комірки в підмережі заповнюються, предмети не переповнюватимуть основну мережу. Якщо ферма такого типу,
  що ламається від затору, можна використати предмет <ItemLink id="void_card" />, щоб натомість знищувати надлишок.
* Якщо ферма виробляє кілька предметів, предмет <ItemLink id="equal_distribution_card" /> може не дати одному з них заповнити всі комірки
  й не залишити місця для решти.
