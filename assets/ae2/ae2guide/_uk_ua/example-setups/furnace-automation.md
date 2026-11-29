---
navigation:
  parent: example-setups/example-setups-index.md
  title: Автоматизація печі
  icon: minecraft:furnace
---

# Автоматизація печі

Зверніть увагу: оскільки тут використовується <ItemLink id="pattern_provider" />, цей механізм розрахований на інтеграцію у Ваше [автоматичне створення](../ae2-mechanics/autocrafting.md).
Якщо Вам потрібно лише автоматизувати окрему піч, скористайтеся лійками, скринями тощо.

Автоматизувати <ItemLink id="minecraft:furnace" /> трохи складніше, ніж простіші машини, як-от [зарядний пристрій](../example-setups/charger-automation.md).
Печі потрібне завантаження з двох різних боків і вилучення з третього. Предмет для переплавлення треба заштовхувати у верхню грань,
паливо — у бічну, а результат — забирати знизу.

Це можна зробити так: <ItemLink id="pattern_provider" /> зверху, <ItemLink id="export_bus" /> збоку, що постійно подає паливо, і <ItemLink id="import_bus" />
знизу, що імпортує результати в мережу. Але так використовуються 3 [канали](../ae2-mechanics/channels.md).

Ось як обійтися лише 1 каналом:

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/furnace_automation.snbt" />

<BoxAnnotation color="#dddddd" min="1 0 0" max="2 1 1">
        (1) Постачальник шаблонів: напрямлений варіант (його можна отримати за допомогою гайкового ключа з істинного кварцу), з потрібними шаблонами обробки.

        ![Iron Pattern](../assets/diagrams/furnace_pattern_small.png)
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 1 0" max="2 1.3 1">
        (2) Інтерфейс: типове налаштування.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 1 0" max="1.3 2 1">
        (3) Шина зберігання №1: фільтр — вугілля.
        <ItemImage id="minecraft:coal" scale="2" />
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 2 0" max="1 2.3 1">
        (4) Шина зберігання №2: фільтр у режимі чорного списку для вугілля (за допомогою картки інвертера).
        <Row><ItemImage id="minecraft:coal" scale="2" /><ItemImage id="inverter_card" scale="2" /></Row>
  </BoxAnnotation>

<DiamondAnnotation pos="4 0.5 0.5" color="#00ff00">
        До основної мережі
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Налаштування

* <ItemLink id="pattern_provider" /> (1) має типове налаштування, з потрібними шаблонами (предмет <ItemLink id="processing_pattern" />).
    Щоб зробити його напрямленим, застосуйте на ньому <ItemLink id="certus_quartz_wrench" />.

  ![Iron Pattern](../assets/diagrams/furnace_pattern.png)

* <ItemLink id="interface" /> (2) має типове налаштування.
* Перша <ItemLink id="storage_bus" /> (3) відфільтрована на вугілля або будь-яке інше паливо, яке Ви хочете використовувати.
* Друга <ItemLink id="storage_bus" /> (4) відфільтрована як чорний список для палива, яке Ви використовуєте, за допомогою предмета <ItemLink id="inverter_card" />.

## Як це працює

1. <ItemLink id="pattern_provider" /> заштовхує інгредієнти в <ItemLink id="interface" />.
   (Насправді для оптимізації він штовхає їх просто крізь шини зберігання, наче вони — продовження граней постачальника. Предмети ніколи не потрапляють в інтерфейс.)
2. Інтерфейс налаштований нічого не зберігати, тож він намагається заштовхнути інгредієнти в [сховище мережі](../ae2-mechanics/import-export-storage.md).
3. Єдине сховище в зеленій підмережі — це <ItemLink id="storage_bus" />. Шина, відфільтрована на вугілля, кладе вугілля в слот палива печі через бічну грань.
    Шина, відфільтрована на все, КРІМ вугілля, кладе предмети для переплавлення у верхній слот через верхню грань.
4. Піч робить свою пічну справу.
5. Лійка забирає результати знизу печі й кладе їх у слоти повернення постачальника, повертаючи їх в основну мережу.
