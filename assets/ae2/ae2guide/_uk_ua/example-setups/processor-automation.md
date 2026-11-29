---
navigation:
  parent: example-setups/example-setups-index.md
  title: Автоматизація процесорів
  icon: inscriber
---

# Автоматизація виробництва процесорів

Існує багато способів автоматизувати виробництво [процесорів](../items-blocks-machines/processors.md), і це один із них.

Таку загальну схему можна реалізувати з труб, провідників чи каналів будь-якого мода для логістики предметів (як би він їх не називав),
аби їх можна було фільтрувати.

![The Process FLow Diagram](../assets/diagrams/processor_flow_diagram.png)

Нижче докладно описано, як зробити це лише засобами AE2, використовуючи [«трубні» підмережі](pipe-subnet.md).

Зауважте: оскільки тут використовується пристрій <ItemLink id="pattern_provider" />, схему призначено для вбудовування у Ваш механізм [автоматичного створення](../ae2-mechanics/autocrafting.md).
Якщо Ви хочете автоматизувати виробництво процесорів окремо, замініть постачальник шаблонів іншою діжкою й кладіть інгредієнти безпосередньо у верхню діжку.

Ця схема має зворотну сумісність
із попередніми версіями AE2, адже навіть якщо у пристроїв <ItemLink id="inscriber" /> окремі боки для входу й виходу, «трубні» підмережі все одно вставляють предмети в потрібні грані
й витягують їх із потрібних.

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/assemblies/processor_automation.snbt" />

  <BoxAnnotation color="#dddddd" min="5 1 0" max="6 2 1" thickness=".05">
        (1) ME Постачальник шаблонів: у налаштуваннях за замовчуванням, з відповідними шаблонами обробки.

        <Row>
            ![Logic Pattern](../assets/diagrams/logic_pattern_small.png)
            ![Calculation Pattern](../assets/diagrams/calculation_pattern_small.png)
            ![Engineering Pattern](../assets/diagrams/engineering_pattern_small.png)
        </Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4.7 2 0" max="5 3 1" thickness=".05">
        (2) ME шина зберігання №1: у налаштуваннях за замовчуванням.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 1 0" max="4.3 2 1" thickness=".05">
        (3) ME-Шина експорту №1: фільтр на Кремній, 2 Картки прискорення
        <Row><ItemImage id="silicon" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 4 0" max="4.3 3 1" thickness=".05">
        (4) ME-Шина експорту №2: фільтр на Золотий злиток, 2 Картки прискорення
        <Row><ItemImage id="minecraft:gold_ingot" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 5 0" max="4.3 4 1" thickness=".05">
        (5) ME-Шина експорту №3: фільтр на Кристал істинного кварцу, 2 Картки прискорення
        <Row><ItemImage id="certus_quartz_crystal" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 6 0" max="4.3 5 1" thickness=".05">
        (6) ME-Шина експорту №4: фільтр на Діамант, 2 Картки прискорення
        <Row><ItemImage id="minecraft:diamond" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.3 3 0" max="2 2 1" thickness=".05">
        (7) ME-Шина експорту №5: фільтр на Редстоуновий пил, 2 Картки прискорення
        <Row><ItemImage id="minecraft:redstone" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 1 0" max="3 2 1" thickness=".05">
        (8) Штампувальний прес №1: у налаштуваннях за замовчуванням. Містить Схему штампа для кремнієвих елементів і 4 Картки прискорення
        <Row><ItemImage id="silicon_press" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 3 0" max="3 4 1" thickness=".05">
        (9) Штампувальний прес №2: у налаштуваннях за замовчуванням. Містить Схему штампа для логічних елементів і 4 Картки прискорення
        <Row><ItemImage id="logic_processor_press" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 4 0" max="3 5 1" thickness=".05">
        (10) Штампувальний прес №3: у налаштуваннях за замовчуванням. Містить Схему штампа для розрахункових елементів і 4 Картки прискорення
        <Row><ItemImage id="calculation_processor_press" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="4 5 0" max="3 6 1" thickness=".05">
        (11) Штампувальний прес №4: у налаштуваннях за замовчуванням. Містить Схему штампа для інженерних елементів і 4 Картки прискорення
        <Row><ItemImage id="engineering_processor_press" scale="2" /> <ItemImage id="speed_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2 2 0" max="1 3 1" thickness=".05">
        (12) Штампувальний прес №5: у налаштуваннях за замовчуванням. Містить 4 Картки прискорення
        <ItemImage id="speed_card" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.7 2 0" max="3 1 1" thickness=".05">
        (13) ME шина імпорту №1: у налаштуваннях за замовчуванням, 2 Картки прискорення
        <ItemImage id="speed_card" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.7 4 0" max="3 3 1" thickness=".05">
        (14) ME шина імпорту №2: у налаштуваннях за замовчуванням, 2 Картки прискорення
        <ItemImage id="speed_card" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.7 5 0" max="3 4 1" thickness=".05">
        (15) ME шина імпорту №3: у налаштуваннях за замовчуванням, 2 Картки прискорення
        <ItemImage id="speed_card" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2.7 6 0" max="3 5 1" thickness=".05">
        (16) ME шина імпорту №4: у налаштуваннях за замовчуванням, 2 Картки прискорення
        <ItemImage id="speed_card" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2 3 0" max="1 3.3 1" thickness=".05">
        (17) ME шина зберігання №2: у налаштуваннях за замовчуванням.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2 1.7 0" max="1 2 1" thickness=".05">
        (18) ME шина зберігання №3: у налаштуваннях за замовчуванням.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1 2 0" max="0.7 3 1" thickness=".05">
        (19) ME шина імпорту №5: у налаштуваннях за замовчуванням, 2 Картки прискорення
        <ItemImage id="speed_card" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="5 0.7 0" max="6 1 1" thickness=".05">
        (20) ME шина зберігання №4: у налаштуваннях за замовчуванням.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="3.3 2.7 0.3" max="3.7 3 0.7" thickness=".05">
        Кварцове волокно живить усі 3 штампувальні преси, бо штампувальні преси діють як кабелі й тому передають енергію
  </BoxAnnotation>

<DiamondAnnotation pos="7 1.5 0.5" color="#00ff00">
        До основної мережі
    </DiamondAnnotation>

  <IsometricCamera yaw="185" pitch="5" />
</GameScene>

## Налаштування

* Пристрій <ItemLink id="pattern_provider" /> (1) стоїть у налаштуваннях за замовчуванням, з відповідними предметами <ItemLink id="processing_pattern" />.

  ![Logic Pattern](../assets/diagrams/logic_pattern.png)
  ![Calculation Pattern](../assets/diagrams/calculation_pattern.png)
  ![Engineering Pattern](../assets/diagrams/engineering_pattern.png)

* Для пристроїв <ItemLink id="storage_bus" /> (2, 17, 18, 20) залишено налаштування за замовчуванням.
* Пристрої <ItemLink id="export_bus" /> (3-7) відфільтровано на відповідний інгредієнт. У кожного по 2 шт. <ItemLink id="speed_card" />.
    <Row>
      <ItemImage id="silicon" scale="2" />
      <ItemImage id="minecraft:gold_ingot" scale="2" />
      <ItemImage id="certus_quartz_crystal" scale="2" />
      <ItemImage id="minecraft:diamond" scale="2" />
      <ItemImage id="minecraft:redstone" scale="2" />
    </Row>
* Пристрої <ItemLink id="import_bus" /> (13-16, 19) стоять у налаштуваннях за замовчуванням. У кожного по 2 шт. <ItemLink id="speed_card" />.
* Пристрої <ItemLink id="inscriber" /> стоять у налаштуваннях за замовчуванням. У кожного є відповідна [схема штампа](../items-blocks-machines/presses.md)
   і 4 шт. <ItemLink id="speed_card" />.
   <Row>
     <ItemImage id="silicon_press" scale="2" />
     <ItemImage id="logic_processor_press" scale="2" />
     <ItemImage id="calculation_processor_press" scale="2" />
     <ItemImage id="engineering_processor_press" scale="2" />
   </Row>

## Як це працює

1. Пристрій <ItemLink id="pattern_provider" /> вштовхує інгредієнти в діжку.
2. Перша [«трубна» підмережа](pipe-subnet.md) (помаранчева) витягує з діжки кремній, редстоуновий пил та інгредієнт відповідного процесора
   (Золотий злиток, Кристал істинного кварцу чи Діамант) і кладе їх у відповідний пристрій <ItemLink id="inscriber" />.
3. Перші чотири пристрої <ItemLink id="inscriber" /> виготовляють предмет <ItemLink id="printed_silicon" />, а також предмет <ItemLink id="printed_logic_processor" />,
   <ItemLink id="printed_calculation_processor" /> або <ItemLink id="printed_engineering_processor" />.
4. Друга й третя [«трубні» підмережі](pipe-subnet.md) (зелені) забирають друковані схеми з перших чотирьох пристроїв <ItemLink id="inscriber" />
    і кладуть їх у п'ятий, фінальний пристрій <ItemLink id="inscriber" /> для остаточного складання.
5. П'ятий пристрій <ItemLink id="inscriber" /> складає [процесор](../items-blocks-machines/processors.md).
6. Четверта [«трубна» підмережа](pipe-subnet.md) (фіолетова) кладе процесор у постачальник шаблонів, повертаючи його в основну мережу.
