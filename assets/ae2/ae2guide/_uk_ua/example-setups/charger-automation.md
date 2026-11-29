---
navigation:
  parent: example-setups/example-setups-index.md
  title: Автоматизація зарядного пристрою
  icon: charger
---

# Автоматизація зарядного пристрою

Зверніть увагу: оскільки тут використовується <ItemLink id="pattern_provider" />, цей механізм розрахований на інтеграцію у Ваше [автоматичне створення](../ae2-mechanics/autocrafting.md).
Якщо Вам потрібно лише автоматизувати окремий <ItemLink id="charger" />, скористайтеся лійками, скринями тощо.

Автоматизувати <ItemLink id="charger" /> досить просто. <ItemLink id="pattern_provider" /> заштовхує інгредієнт у зарядний пристрій, а [підмережа-«труба»](pipe-subnet.md)
або інша предметна труба повертає результат назад у постачальника.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/charger_automation.snbt" />

<BoxAnnotation color="#dddddd" min="1 0 0" max="2 1 1">
        (1) Постачальник шаблонів: типове налаштування, з потрібними шаблонами обробки. Також живить зарядний пристрій енергією.

        ![Charger Pattern](../assets/diagrams/charger_pattern_small.png)
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 1 0" max="1 1.3 1">
        (2) Шина імпорту: типове налаштування.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 1 0" max="2 1.3 1">
        (3) Шина зберігання: типове налаштування.
  </BoxAnnotation>

<DiamondAnnotation pos="4 0.5 0.5" color="#00ff00">
        До основної мережі
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Налаштування

* <ItemLink id="pattern_provider" /> (1) має типове налаштування, з потрібними шаблонами (предмет <ItemLink id="processing_pattern" />).
  Він також живить <ItemLink id="charger" /> [енергією](../ae2-mechanics/energy.md), бо працює як [кабель](../items-blocks-machines/cables.md).
  
    ![Charger Pattern](../assets/diagrams/charger_pattern.png)

* <ItemLink id="import_bus" /> (2) має типове налаштування.
* <ItemLink id="storage_bus" /> (3) має типове налаштування.

## Як це працює

1. <ItemLink id="pattern_provider" /> заштовхує інгредієнти в <ItemLink id="charger" />.
2. Зарядний пристрій робить свою заряджальну справу.
3. <ItemLink id="import_bus" /> у зеленій підмережі витягує результат із зарядного пристрою й намагається зберегти його у
   [сховищі мережі](../ae2-mechanics/import-export-storage.md).
4. Єдине сховище в зеленій підмережі — це <ItemLink id="storage_bus" />, яка складає отримані предмети в постачальника шаблонів і так повертає їх в основну мережу.
