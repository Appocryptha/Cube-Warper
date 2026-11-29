---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Мультиблок процесора створення (сховище, співпроцесор, монітор, блок)
  icon: 1k_crafting_storage
  position: 210
categories:
- devices
item_ids:
- ae2:1k_crafting_storage
- ae2:4k_crafting_storage
- ae2:16k_crafting_storage
- ae2:64k_crafting_storage
- ae2:256k_crafting_storage
- ae2:crafting_accelerator
- ae2:crafting_monitor
- ae2:crafting_unit
---
# Процесор створення

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/crafting_cpus.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

<Row>
  <BlockImage id="1k_crafting_storage" scale="4" />

  <BlockImage id="crafting_accelerator" scale="4" />

  <BlockImage id="crafting_monitor" scale="4" />

  <BlockImage id="crafting_unit" scale="4" />
</Row>

Процесори створення керують запитами/завданнями зі створення. Вони зберігають проміжні інгредієнти, поки виконуються завдання зі створення з кількома кроками,
і впливають на те, наскільки великими можуть бути завдання і, певною мірою, наскільки швидко вони виконуються. Докладніше дивіться в розділі про [автоматичне створення](../ae2-mechanics/autocrafting.md).

Кожен процесор створення обробляє 1 запит або завдання, тож якщо Ви хочете замовити одночасно обчислювальний процесор і 256 гладкого каменю, Вам потрібно 2 мультиблоки процесорів.

Їх можна налаштувати на обробку запитів від гравців, від автоматизації (шин експорту та інтерфейсів) або від обох.

Клацання ПКМ по ньому відкриває інтерфейс стану створення, де можна перевірити хід завдання, яке виконує процесор.

## Налаштування

*   Процесор можна налаштувати так, щоб він приймав запити лише від гравців, лише від автоматизації (наприклад, від шин експорту (<ItemLink id="export_bus" />)
    з картками створення (<ItemLink id="crafting_card" />)) або від обох.

## Будівництво

Процесори створення — це мультиблоки, і вони мають бути суцільними прямокутними призмами без прогалин. Вони складаються з кількох компонентів.

Кожен процесор має містити щонайменше 1 блок сховища створення (а мінімальний життєздатний процесор — це насправді один блок сховища створення на 1k).

# Блок створення

<BlockImage id="crafting_unit" scale="4" />

(Необов'язково) Блоки створення просто заповнюють простір у процесорі, щоб він став суцільною прямокутною призмою, якщо Вам не вистачає
інших компонентів. Вони також є базовим інгредієнтом інших компонентів.

<RecipeFor id="crafting_unit" />

# Сховище створення

<Row>
  <BlockImage id="1k_crafting_storage" scale="4" />

  <BlockImage id="4k_crafting_storage" scale="4" />

  <BlockImage id="16k_crafting_storage" scale="4" />

  <BlockImage id="64k_crafting_storage" scale="4" />

  <BlockImage id="256k_crafting_storage" scale="4" />
</Row>

(Обов'язково) Сховища створення доступні в усіх стандартних розмірах комірок (1k, 4k, 16k, 64k, 256k). Вони зберігають інгредієнти та
проміжні інгредієнти, потрібні для створення, тож щоб процесор міг виконувати завдання
з більшою кількістю інгредієнтів, потрібні більші або численніші сховища.

<Column>
  <Row>
    <RecipeFor id="1k_crafting_storage" />

    <RecipeFor id="4k_crafting_storage" />

    <RecipeFor id="16k_crafting_storage" />
  </Row>

  <Row>
    <RecipeFor id="64k_crafting_storage" />

    <RecipeFor id="256k_crafting_storage" />
  </Row>
</Column>

# Блок сумісної обробки

<BlockImage id="crafting_accelerator" scale="4" />

(Необов'язково) Співпроцесори створення змушують систему частіше розсилати партії інгредієнтів із постачальників шаблонів (<ItemLink id="pattern_provider" />).
Це дає змогу встигати за машинами, які обробляють швидко. Приклад: постачальник шаблонів, оточений
молекулярними збирачами (<ItemLink id="molecular_assembler" />), може штовхати інгредієнти швидше, ніж один збирач їх обробляє, і тоді
партії інгредієнтів розподіляються між навколишніми збирачами.

<RecipeFor id="crafting_accelerator" />

# Монітор створення

<BlockImage id="crafting_monitor" scale="4" />

(Необов'язково) Монітор створення показує завдання, яке процесор виконує в цей момент.
Екран можна пофарбувати аплікатором кольорів (<ItemLink id="color_applicator" />).

<RecipeFor id="crafting_monitor" />
