---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: ME-Порт вводу/виводу
  icon: io_port
  position: 210
categories:
- devices
item_ids:
- ae2:io_port
---

# ME-Порт вводу/виводу

<BlockImage id="io_port" p:powered="true" scale="8" />

Порт вводу/виводу дає змогу швидко заповнювати [комірки зберігання](../items-blocks-machines/storage_cells.md) зі [сховища мережі](../ae2-mechanics/import-export-storage.md)
або спорожняти їх у нього.

Його можна обертати за допомогою ключа (<ItemLink id="certus_quartz_wrench" />).

## Налаштування

*   Порт вводу/виводу можна налаштувати так, щоб він переміщував комірку у вихідні слоти, коли комірка порожня, заповнена або коли роботу завершено.
*   Якщо вставити предмет <ItemLink id="redstone_card" />, з'являться варіанти для різних редстоун-умов
*   У центрі вікна є стрілка, що задає напрямок передачі предметів: з комірки до [сховища мережі](../ae2-mechanics/import-export-storage.md)
    або зі сховища до комірки.

## Покращення

Порт вводу/виводу підтримує такі [покращення](upgrade_cards.md):

*   <ItemLink id="speed_card" /> збільшує кількість речей, що переміщуються за одну операцію
*   <ItemLink id="redstone_card" /> додає редстоун-керування: робота за високого сигналу, за низького сигналу або один раз за імпульс

## Рецепт

<RecipeFor id="io_port" />
