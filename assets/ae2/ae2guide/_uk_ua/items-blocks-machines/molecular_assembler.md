---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Молекулярний збирач
  icon: molecular_assembler
  position: 310
categories:
- machines
item_ids:
- ae2:molecular_assembler
---

# Молекулярний збирач

<BlockImage id="molecular_assembler" scale="8" />

Молекулярний збирач приймає вставлені в нього предмети та виконує операцію, яку задає сусідній постачальник шаблонів (<ItemLink id="pattern_provider" />)
або вставлений шаблон: <ItemLink id="crafting_pattern" />, <ItemLink id="smithing_table_pattern" /> чи <ItemLink id="stonecutting_pattern" />,
а потім виштовхує результат у прилеглі інвентарі.

Цей збирач має шаблон створення з рецептом 1 дубова колода = 4 дубові дошки. Коли дубові колоди подають у верхню лійку,
збирач створює дубові дошки й викидає їх у нижню лійку.

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/standalone_assembler.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Основне застосування молекулярного збирача

Однак головне його застосування — поруч із постачальником шаблонів (<ItemLink id="pattern_provider" />). Постачальники шаблонів у цьому випадку поводяться особливо
й надсилають прилеглим збирачам інформацію про відповідний шаблон разом зі складниками. Оскільки збирачі автоматично викидають результати
створення в прилеглі інвентарі (а отже, у слоти повернення постачальника шаблонів), збирача на постачальнику шаблонів
цілком досить, щоб автоматизувати шаблони створення.

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/assembler_tower.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Покращення

Молекулярний збирач підтримує такі [покращення](upgrade_cards.md):

*   <ItemLink id="speed_card" />

## Рецепт

<RecipeFor id="molecular_assembler" />

## Примітка

Optifine ламає функцію «виштовхування в прилеглі інвентарі», тому більшість механізмів створення зі збирачами не працюватимуть.