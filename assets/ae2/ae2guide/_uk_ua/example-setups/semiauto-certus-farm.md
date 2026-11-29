---
navigation:
  parent: example-setups/example-setups-index.md
  title: Напівавтоматична ферма істинного кварцу
  icon: certus_quartz_crystal
  position: 115
---

# Напівавтоматична ферма істинного кварцу

На жаль, [проста ферма істинного кварцу](simple-certus-farm.md) для повністю автоматичної роботи потребує блока <ItemLink id="flawless_budding_quartz" />.
Для цього потрібна або система [Просторовий IO](../ae2-mechanics/spatial-io.md), або будівництво ферми прямо на [метеориті](../ae2-mechanics/meteorites.md).

Проте AE2 уміє ставити й ламати блоки, тож цілком можливо зробити так, щоб Ваша ферма *сама замінювала родючий істинний кварц*. (Вам доведеться періодично
вкладати блок <ItemLink id="flawed_budding_quartz" /> у вхідну діжку й забирати блок <ItemLink id="quartz_block" /> з діжки для відпрацьованого
родючого істинного кварцу.)

Щоб зробити це повністю автоматично, див. [Просунуту ферму істинного кварцу](advanced-certus-farm.md).

Ця ферма трохи складніша за [просту ферму істинного кварцу](simple-certus-farm.md), бо насправді це
3 окремі механізми, втиснуті в один.

**ЦЕ СКЛАДНА КОНСТРУКЦІЯ, ДЕ ДЕЯКІ ЧАСТИНИ ЗАХОВАНІ ЗА ІНШИМИ, ОБЕРТАЙТЕ КАМЕРУ, ЩОБ РОЗГЛЯНУТИ ЇЇ З УСІХ БОКІВ**

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/semiauto_certus_farm.snbt" />

  <BoxAnnotation color="#ddaaaa" min="3.7 2 1" max="4 3 2">
        (1) ME Площина руйнування №1: немає інтерфейсу налаштування, але її можна зачарувати на Удачу.
  </BoxAnnotation>

  <BoxAnnotation color="#ddaaaa" min="2 2 1" max="2.3 3 2">
        (2) ME шина зберігання №1: фільтр на Кристал істинного кварцу.
        <ItemImage id="certus_quartz_crystal" scale="2" />
  </BoxAnnotation>

  <DiamondAnnotation pos="3 2.5 1.5" color="#ff0000">
    Підмережа руйнування друз
  </DiamondAnnotation>

  <BoxAnnotation color="#aaddaa" min="3.7 1 1" max="4 2 2">
        (3) ME Площина руйнування №2: немає інтерфейсу налаштування, але зачарована на Шовковий дотик.
  </BoxAnnotation>

  <BoxAnnotation color="#aaddaa" min="2 1 1" max="2.3 2 2">
        (4) ME шина зберігання №2: фільтр на Блок істинного кварцу.
        <BlockImage id="quartz_block" scale="2" />
  </BoxAnnotation>

  <DiamondAnnotation pos="3 1.5 1.5" color="#00ff00">
    Підмережа руйнування блоків істинного кварцу
  </DiamondAnnotation>

  <BoxAnnotation color="#ffddaa" min="4 0.7 1" max="5 1 2">
        (5) ME Площина формування: у налаштуваннях за замовчуванням.
  </BoxAnnotation>

  <BoxAnnotation color="#ffddaa" min="2 0 1" max="2.3 1 2">
        (6) ME шина імпорту: у налаштуваннях за замовчуванням.
  </BoxAnnotation>

  <DiamondAnnotation pos="3 0.5 1.5" color="#ddcc00">
    Підмережа встановлення родючих блоків
  </DiamondAnnotation>

  <BoxAnnotation color="#aaaadd" min="0.7 2 1" max="1 3 2">
        (7) ME шина зберігання №3: фільтр на Кристал істинного кварцу. Пріоритет вищий, ніж у Вашого основного сховища.
        <ItemImage id="certus_quartz_crystal" scale="2" />
  </BoxAnnotation>

    <DiamondAnnotation pos="1.5 0.5 1.5" color="#00ff00">
        Вручну вкладайте Ґанджовитий родючий істинний кварц.
        <BlockImage id="flawed_budding_quartz" scale="2" />
    </DiamondAnnotation>

    <DiamondAnnotation pos="1.5 1.5 1.5" color="#00ff00">
        Вручну забирайте Блок істинного кварцу.
        <BlockImage id="quartz_block" scale="2" />
    </DiamondAnnotation>

<DiamondAnnotation pos="0.5 0.5 0" color="#00ff00">
        До основної мережі
    </DiamondAnnotation>

  <IsometricCamera yaw="165" pitch="5" />
</GameScene>

## Налаштування

### Руйнівник друз:

* Перший пристрій <ItemLink id="annihilation_plane" /> (1) не має інтерфейсу й не налаштовується, але його можна зачарувати на удачу.
* Перший пристрій <ItemLink id="storage_bus" /> (2) відфільтрований на предмет <ItemLink id="certus_quartz_crystal" />.

### Руйнівник блоків істинного кварцу:

* Другий пристрій <ItemLink id="annihilation_plane" /> (3) не має інтерфейсу й не налаштовується, але обов'язково має бути зачарований на шовковий дотик.
* Другий пристрій <ItemLink id="storage_bus" /> (4) відфільтрований на блок <ItemLink id="quartz_block" />.

### Встановлювач родючих блоків:

* Пристрій <ItemLink id="formation_plane" /> (5) стоїть у налаштуваннях за замовчуванням.
* Пристрій <ItemLink id="import_bus" /> (6) стоїть у налаштуваннях за замовчуванням.

### В основній мережі:

* Третій пристрій <ItemLink id="storage_bus" /> (7) відфільтрований на предмет <ItemLink id="certus_quartz_crystal" />, і його
  [пріоритет](../ae2-mechanics/import-export-storage.md#storage-priority) вищий, ніж у основного сховища.

## Як це працює

### Руйнівник друз:

Підмережа руйнівника друз працює дуже схоже на підмережу в [простій фермі істинного кварцу](simple-certus-farm.md).

1. Пристрій <ItemLink id="annihilation_plane" /> намагається зламати те, що перед ним, але може зламати лише блок <ItemLink id="quartz_cluster" />,
   адже єдине сховище в підмережі — це пристрій <ItemLink id="storage_bus" />, відфільтрований на предмет <ItemLink id="certus_quartz_crystal" />.
2. Пристрій <ItemLink id="storage_bus" /> складає кристали істинного кварцу в діжку.

### Руйнівник блоків істинного кварцу

Підмережа руйнівника блоків істинного кварцу ламає виснажений родючий блок, щойно він перетворюється на звичайний блок <ItemLink id="quartz_block" />.
Вона працює подібно до руйнівника друз.

1. Пристрій <ItemLink id="annihilation_plane" /> намагається зламати те, що перед ним, але може зламати лише блок <ItemLink id="quartz_block" />,
   адже єдине сховище в підмережі — це пристрій <ItemLink id="storage_bus" />, відфільтрований на блок <ItemLink id="quartz_block" />.
   Площина має бути зачарована на шовковий дотик, щоб родючий блок не погіршувався під час ламання, а отже, щоб площина не зламала його передчасно.
2. Пристрій <ItemLink id="storage_bus" /> складає блок істинного кварцу в діжку для відпрацьованого
   родючого істинного кварцу; Вам доведеться вручну кинути його у воду разом із предметом <ItemLink id="charged_certus_quartz_crystal" />, щоб відновити.

### Встановлювач родючих блоків

Підмережа встановлювача родючих блоків ставить новий блок <ItemLink id="flawed_budding_quartz" />, коли підмережа руйнівника зламає старий виснажений.

1. Пристрій <ItemLink id="import_bus" /> імпортує родючий блок із вхідної діжки.
2. Єдине сховище в підмережі — це пристрій <ItemLink id="formation_plane" />, який ставить родючий блок.

### В основній мережі

* Пристрій <ItemLink id="storage_bus" /> дає основній мережі (а також [автоматизації зарядного пристрою](charger-automation.md)) доступ до всіх кристалів істинного кварцу в діжці. Йому задано
  високий [пріоритет](../ae2-mechanics/import-export-storage.md#storage-priority), щоб кристали істинного кварцу в першу чергу
  поверталися в діжку, а не до Вашого основного сховища.
