---
navigation:
  parent: example-setups/example-setups-index.md
  title: Автозапасання через інтерфейс
  icon: interface
---

# Автозапасання через інтерфейс

Можливо, Ви запитаєте: «Як підтримувати певний запас різних предметів, створюючи більше за потреби?»

Одне з рішень — <ItemLink id="interface" /> і <ItemLink id="crafting_card" />, щоб автоматично замовляти нові предмети
в [автоматичному створенні](../ae2-mechanics/autocrafting.md) Вашої мережі. Цей механізм краще підходить для підтримки невеликої кількості
широкого асортименту предметів.

Цей демонстраційний механізм скорочено, щоб він не був надто широким. Імовірно, найкраще використати 4 шт. <ItemLink id="interface" /> і 4 шт. <ItemLink id="storage_bus" />,
щоб задіяти всі 8 [каналів](../ae2-mechanics/channels.md) звичайного [кабелю](../items-blocks-machines/cables.md).

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/interface_autostocking.snbt" />

<BoxAnnotation color="#dddddd" min="0 0 0" max="2 1 1">
        (1) Інтерфейси: налаштовані тримати в собі потрібні предмети. Мають Картки створення.
        <ItemImage id="crafting_card" scale="2" />
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 1 0" max="2 1.3 1">
        (2) Шини зберігання: «Режим входу/виходу» встановлено на «Лише витягувати».
  </BoxAnnotation>

<DiamondAnnotation pos="4 0.5 0.5" color="#00ff00">
        До основної мережі
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Налаштування

* Кожен <ItemLink id="interface" /> (1) налаштований тримати в собі потрібні предмети: клацніть потрібним предметом по
   верхніх слотах або перетягніть його туди з JEI, а потім натисніть значок гайкового ключа над слотами, щоб задати кількість. Він має картку (<ItemLink id="crafting_card" />).
* Кожна <ItemLink id="storage_bus" /> (2) налаштована так, що «Режим входу/виходу» встановлено на «Лише витягувати».

## Як це працює

1. Якщо <ItemLink id="interface" /> не може отримати достатньо налаштованого предмета зі [сховища мережі](../ae2-mechanics/import-export-storage.md)
   (і в нього є <ItemLink id="crafting_card" />), він замовляє в [автоматичному створенні](../ae2-mechanics/autocrafting.md) мережі більше цього предмета.
2. Кожна <ItemLink id="storage_bus" /> дає мережі доступ до вмісту інтерфейсів.
