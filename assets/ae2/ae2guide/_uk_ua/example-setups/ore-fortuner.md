---
navigation:
  parent: example-setups/example-setups-index.md
  title: Автоматичне підсилення руди Удачею
  icon: minecraft:raw_iron
---

# Автоматизація підсилення руди Удачею

<ItemLink id="annihilation_plane" /> можна зачарувати будь-яким зачаруванням для кайла, зокрема Удачею, тож очевидне застосування — накласти Удачу
на кілька площин і за допомогою пристроїв <ItemLink id="formation_plane" /> та <ItemLink id="annihilation_plane" /> швидко ставити й
ламати руди.

Зверніть увагу: оскільки <ItemLink id="import_bus" /> «розганяється», механізм спершу працюватиме повільно, а за кілька секунд досягне повної швидкості.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/ore_fortuner.snbt" />

  <BoxAnnotation color="#dddddd" min="2.7 0 2" max="3 1 3">
        (1) Шина імпорту: у ній кілька Карток прискорення.
        <ItemImage id="speed_card" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="0 0 2" max="2 1 2.3">
        (2) Площини формування: типове налаштування.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="0 0 0.7" max="2 1 1">
        (3) Площини руйнування: без інтерфейсу налаштування, але зачаровані Удачею.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.7 0 0" max="3 1 1">
        (4) Шина зберігання: типове налаштування.
  </BoxAnnotation>

<DiamondAnnotation pos="3.5 0.5 2.5" color="#00ff00">
        Вхід
    </DiamondAnnotation>

<DiamondAnnotation pos="3.5 0.5 0.5" color="#00ff00">
        Вихід
    </DiamondAnnotation>

<DiamondAnnotation pos="4 0.5 1.5" color="#00ff00">
        До основної мережі
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Налаштування

*   Пристрій <ItemLink id="import_bus" /> (1) містить кілька карток прискорення (<ItemLink id="speed_card" />). Чим більше площин формування в масиві, тим більше карток потрібно,
    бо вони змушують шину імпорту витягувати більше предметів за раз.
*   Кожна <ItemLink id="formation_plane" /> (2) має типове налаштування.
*   Кожна <ItemLink id="annihilation_plane" /> (3) не має інтерфейсу, її не можна налаштувати, але вона зачарована Удачею.
*   <ItemLink id="storage_bus" /> (4) має типове налаштування.

## Як це працює

1.  <ItemLink id="import_bus" /> у зеленій підмережі імпортує блоки з першої діжки у [сховище мережі](../ae2-mechanics/import-export-storage.md)
2.  Єдине сховище в зеленій підмережі — це <ItemLink id="formation_plane" />, яка ставить блоки.
3.  <ItemLink id="annihilation_plane" /> у помаранчевій підмережі ламає блоки, застосовуючи до них Удачу.
4.  <ItemLink id="storage_bus" /> у помаранчевій підмережі складає результати ламання в другу діжку.
