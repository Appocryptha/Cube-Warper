---
navigation:
  parent: example-setups/example-setups-index.md
  title: Вдосконалена ферма істинного кварцу
  icon: certus_quartz_crystal
  position: 120
---

# Вдосконалена ферма істинного кварцу

Це, по суті, [напівавтоматична ферма істинного кварцу](semiauto-certus-farm.md), лише повністю інтегрована у Вашу
ME-мережу.

Замість великого запасу родючих блоків, які час від часу доводиться оновлювати вручну,
цей механізм використовує [автоматизацію зарядного пристрою](charger-automation.md) та [автоматизацію кидання у воду](throw-in-water-automation.md),
щоб робити це автоматично.

**ЦЕ СКЛАДНА КОНСТРУКЦІЯ, ДЕ ДЕЯКІ ЧАСТИНИ ЗАХОВАНІ ЗА ІНШИМИ, ТОЖ ОГЛЯНЬТЕ ЇЇ З УСІХ БОКІВ**

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/advanced_certus_farm.snbt" />

  <BoxAnnotation color="#ddaaaa" min="3.7 2 1" max="4 3 2">
        (1) Площина руйнування №1: без інтерфейсу налаштування, але її можна зачарувати Удачею.
  </BoxAnnotation>

  <BoxAnnotation color="#ddaaaa" min="2 2 1.7" max="3 3 2">
        (2) Шина зберігання №1: фільтр — Кристал істинного кварцу.
        <ItemImage id="certus_quartz_crystal" scale="2" />
  </BoxAnnotation>

  <DiamondAnnotation pos="3 2.5 1.5" color="#ff0000">
    Підмережа руйнування друз
  </DiamondAnnotation>

  <BoxAnnotation color="#aaddaa" min="3.7 1 1" max="4 2 2">
        (3) Площина руйнування №2: без інтерфейсу налаштування, але зачарована Шовковим дотиком.
  </BoxAnnotation>

  <BoxAnnotation color="#aaddaa" min="2 1 1.7" max="3 2 2">
        (4) Шина зберігання №2: фільтр — Блок істинного кварцу.
        <BlockImage id="quartz_block" scale="2" />
  </BoxAnnotation>

  <DiamondAnnotation pos="3 1.5 1.5" color="#00ff00">
    Підмережа руйнування блоків істинного кварцу
  </DiamondAnnotation>

  <BoxAnnotation color="#ffddaa" min="4 0.7 1" max="5 1 2">
        (5) Площина формування: типове налаштування.
  </BoxAnnotation>

  <BoxAnnotation color="#ffddaa" min="2 0.7 2" max="3 1 3">
        (6) Шина імпорту: фільтр — Ґанджовитий родючий істинний кварц.
        <BlockImage id="flawed_budding_quartz" scale="2" />
  </BoxAnnotation>

  <DiamondAnnotation pos="3 0.5 1.5" color="#ddcc00">
    Підмережа розміщення родючих блоків
  </DiamondAnnotation>

  <BoxAnnotation color="#aaaadd" min="1.7 2 2" max="2 3 3">
        (7) Шина зберігання №3: фільтр — Кристал істинного кварцу. Її пріоритет вищий, ніж у Вашого основного сховища.
        <ItemImage id="certus_quartz_crystal" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#aaaadd" min="2 1 2" max="3 2 3">
        (8) Інтерфейс: налаштований тримати в собі 1 Ґанджовитий родючий істинний кварц, має Картку створення.
        <Row><BlockImage id="flawed_budding_quartz" scale="2" /> <ItemImage id="crafting_card" scale="2" /></Row>
  </BoxAnnotation>

<DiamondAnnotation pos="1.5 0.5 0" color="#00ff00">
        До основної мережі, автоматизації зарядного пристрою та автоматизації кидання у воду
        <Row>
        <GameScene zoom="3" background="transparent">
          <ImportStructure src="../assets/assemblies/charger_automation.snbt" />
          <IsometricCamera yaw="195" pitch="30" />
        </GameScene>
        <GameScene zoom="3" background="transparent">
          <ImportStructure src="../assets/assemblies/throw_in_water.snbt" />
          <IsometricCamera yaw="195" pitch="30" />
        </GameScene>
        </Row>
    </DiamondAnnotation>

  <IsometricCamera yaw="165" pitch="5" />
</GameScene>

## Налаштування

### Руйнування друз:

* Перша <ItemLink id="annihilation_plane" /> (1) не має інтерфейсу, її не можна налаштувати, але можна зачарувати Удачею.
* Перша <ItemLink id="storage_bus" /> (2) відфільтрована на <ItemLink id="certus_quartz_crystal" />.

### Руйнування блоків істинного кварцу:

* Друга <ItemLink id="annihilation_plane" /> (3) не має інтерфейсу, її не можна налаштувати, але вона має бути зачарована Шовковим дотиком.
* Друга <ItemLink id="storage_bus" /> (4) відфільтрована на <ItemLink id="quartz_block" />.

### Розміщення родючих блоків:

* <ItemLink id="formation_plane" /> (5) має типове налаштування.
* <ItemLink id="import_bus" /> (6) відфільтрована на <ItemLink id="flawed_budding_quartz" />.

### В основній мережі:

* Третя <ItemLink id="storage_bus" /> (7) відфільтрована на <ItemLink id="certus_quartz_crystal" />, а її
  [пріоритет](../ae2-mechanics/import-export-storage.md#storage-priority) вищий, ніж у Вашого основного сховища.
* <ItemLink id="interface" /> (8) налаштований тримати в собі 1 Ґанджовитий родючий істинний кварц і має картку (<ItemLink id="crafting_card" />).

## Як це працює

### Руйнування друз:

Підмережа руйнування друз працює майже так само, як підмережа у [простій фермі істинного кварцу](simple-certus-farm.md).

1. <ItemLink id="annihilation_plane" /> намагається зламати те, що перед нею, але може зламати лише блок <ItemLink id="quartz_cluster" />,
   бо єдине сховище в підмережі — це <ItemLink id="storage_bus" />, відфільтрована на <ItemLink id="certus_quartz_crystal" />.
2. <ItemLink id="storage_bus" /> складає кристали істинного кварцу в діжку.

### Руйнування блоків істинного кварцу

Підмережа руйнування блоків істинного кварцу ламає виснажений родючий блок, коли він перетворюється на звичайний <ItemLink id="quartz_block" />.
Вона працює подібно до підмережі руйнування друз.

1. <ItemLink id="annihilation_plane" /> намагається зламати те, що перед нею, але може зламати лише <ItemLink id="quartz_block" />,
   бо єдине сховище в підмережі — це <ItemLink id="storage_bus" />, відфільтрована на <ItemLink id="quartz_block" />.
   Площина має бути зачарована Шовковим дотиком, щоб родючий блок не деградував, коли його ламають, і площина не зламала його завчасно.
2. <ItemLink id="storage_bus" /> складає блок істинного кварцу в <ItemLink id="interface" />, і [автоматизація кидання у воду](throw-in-water-automation.md)
   може використати його, щоб зробити новий <ItemLink id="flawed_budding_quartz" />.

### Розміщення родючих блоків

Підмережа розміщення родючих блоків ставить новий <ItemLink id="flawed_budding_quartz" />, коли підмережа руйнування ламає старий, виснажений.

1. <ItemLink id="import_bus" /> імпортує родючий блок з інтерфейсу <ItemLink id="interface" /> у [сховище мережі](../ae2-mechanics/import-export-storage.md)
2. Єдине сховище в підмережі — це <ItemLink id="formation_plane" />, яка ставить родючий блок.

### В основній мережі

* <ItemLink id="storage_bus" /> дає основній мережі (а також [автоматизації зарядного пристрою](charger-automation.md)) доступ до всіх кристалів істинного кварцу в діжці. Їй задано
  високий [пріоритет](../ae2-mechanics/import-export-storage.md#storage-priority), щоб кристали істинного кварцу
  потрапляли насамперед у діжку, а не в основне сховище.
* <ItemLink id="interface" /> дає підмережі розміщення родючих блоків доступ до блока <ItemLink id="flawed_budding_quartz" />, а
    підмережі руйнування блоків істинного кварцу — спосіб повернути виснажені блоки в основну мережу.
    <ItemLink id="crafting_card" /> дозволяє інтерфейсу замовляти нові родючі блоки в [автоматичному створенні](../ae2-mechanics/autocrafting.md) основної мережі.
