---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Площина руйнування
  icon: annihilation_plane
  position: 210
categories:
- devices
item_ids:
- ae2:annihilation_plane
---
# Площина руйнування

<GameScene zoom="8" background="transparent">
<ImportStructure src="../assets/blocks/annihilation_plane.snbt" />
</GameScene>

Площина руйнування ламає блоки та підбирає предмети. Вона працює подібно до шини імпорту (<ItemLink id="import_bus" />) і штовхає здобуте
в [мережеве сховище](../ae2-mechanics/import-export-storage.md). Щоб предмет підібрався, він має зіткнутися з
гранню площини: в усій області вона предмети не підбирає.

Площини руйнування можна зачарувати будь-яким зачаруванням для кайла, тож так, на кілька штук можна навішати шалені рівні удачі
й [автоматизувати обробку руди](../example-setups/ore-fortuner.md), якщо це дозволяє Ваш модпак. Крім того, шовковий дотик
робить те, чого від нього чекаєш, ефективність зменшує витрати енергії на ламання блока, а незламність дає шанс не витратити енергію взагалі.

Вони є [кабельними компонентами](../ae2-mechanics/cable-subparts.md).

**НЕ ЗАБУДЬТЕ УВІМКНУТИ ФЕЙКОВИХ ГРАВЦІВ У СВОЇХ ЗАКРІПЛЕНИХ ЧАНКАХ**

## Фільтрація

Площина руйнування зламає блок або підбере предмет, лише якщо зможе зберегти отриману здобич у своїй
мережі. Тому щоб її відфільтрувати, *потрібно обмежити те, що може зберігатися в її мережі*, найімовірніше розмістивши
її в [підмережі](../ae2-mechanics/subnetworks.md). Для цього можна [розмітити](cell_workbench.md) шину зберігання (<ItemLink id="storage_bus" />)
або [комірку](../items-blocks-machines/storage_cells.md).

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/annihilation_filtering.snbt" />

  <DiamondAnnotation pos="1 0.5 0.5" color="#00ff00">
        Відфільтровано на все, що випадає з того, що Ви хочете зламати.
  </DiamondAnnotation>

  <DiamondAnnotation pos=".5 0.5 2.5" color="#00ff00">
        Розмічено на все, що випадає з того, що Ви хочете зламати.
  </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Ще раз: фільтрація працює *за здобиччю*. Наприклад, якщо Ви хочете відфільтрувати ламання блока <ItemLink id="minecraft:amethyst_cluster" />,
потрібна площина із зачаруванням «шовковий дотик». Без нього кожна попередня стадія росту нічого не дає, тож площина
зламає їх за будь-яких умов, бо мережа завжди може зберегти «нічого».

## Рецепт

<RecipeFor id="annihilation_plane" />
