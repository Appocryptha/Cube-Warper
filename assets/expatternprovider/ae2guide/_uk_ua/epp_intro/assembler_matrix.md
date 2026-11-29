---
navigation:
    parent: epp_intro/epp_intro-index.md
    title: Assembler Matrix
    icon: expatternprovider:assembler_matrix_frame
categories:
- extended devices
item_ids:
- expatternprovider:assembler_matrix_frame
- expatternprovider:assembler_matrix_wall
- expatternprovider:assembler_matrix_glass
- expatternprovider:assembler_matrix_pattern
- expatternprovider:assembler_matrix_crafter
- expatternprovider:assembler_matrix_speed
---

# Assembler Matrix

<Row>
<BlockImage id="expatternprovider:assembler_matrix_frame" p:formed="true" p:powered="true" scale="5"></BlockImage>
<BlockImage id="expatternprovider:assembler_matrix_wall" scale="5"></BlockImage>
<BlockImage id="expatternprovider:assembler_matrix_glass" scale="5"></BlockImage>
</Row>
<Row>
<BlockImage id="expatternprovider:assembler_matrix_pattern" scale="5"></BlockImage>
<BlockImage id="expatternprovider:assembler_matrix_crafter" scale="5"></BlockImage>
<BlockImage id="expatternprovider:assembler_matrix_speed" scale="5"></BlockImage>
</Row>

Assembler Matrix — це мультиблок. Він поєднує в собі два пристрої: <ItemLink id="ae2:molecular_assembler" /> та <ItemLink id="ae2:pattern_provider" />.
Він може виконувати багато завдань зі створення одночасно (якщо у Вашій ME-мережі встановлено достатньо блоків, таких як <ItemLink id="ae2:crafting_accelerator" />) і до того ж заощаджує канали.

## Конструкція

<GameScene zoom="3" background="transparent" interactive={true}>
  <ImportStructure src="../structure/assembler_matrix.snbt"></ImportStructure>
</GameScene>

Це прямокутний паралелепіпед із довжиною ребер від 3 до 7.
- Ребра складаються з Assembler Matrix Frame.
- Грані складаються з Assembler Matrix Wall або Glass.
- Внутрішня частина складається з Assembler Matrix Pattern, Craft або Speed Core.

Робочий Assembler Matrix повинен містити щонайменше одне ядро шаблонів (pattern core) і одне ядро створення (craft core).
Він має бути повністю заповнений і не може бути порожнистим.
Коли Assembler Matrix правильно сформовано і до нього подано енергію, лінії на Assembler Matrix Frame стануть синіми.

## Ядра Assembler Matrix

Існує 3 різні ядра Assembler Matrix.

- Assembler Matrix Pattern Core

Assembler Matrix бере шаблони лише зі своїх ядер шаблонів. Кожне ядро шаблонів надає Assembler Matrix 36 слотів для шаблонів.

- Assembler Matrix Craft Core

Assembler Matrix розподіляє отримані завдання зі створення між своїми ядрами створення. Кожне ядро створення може виконувати 8 завдань одночасно.

- Assembler Matrix Speed Core

Виконує роль предмета <ItemLink id="ae2:speed_card" /> для Assembler Matrix. 5 ядер прискорення дають змогу Assembler Matrix працювати на повній швидкості.
Встановлення понад 5 ядер прискорення не збільшить швидкість далі.

## Інтерфейс

Натисніть ПКМ по сформованому Assembler Matrix, що працює в мережі, щоб відкрити його інтерфейс.

![GUI](../pic/assembler_matrix.png)

У нього можна класти шаблони, шукати їх і переглядати, скільки завдань зі створення він зараз виконує.
