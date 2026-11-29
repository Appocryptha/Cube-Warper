---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Процесори
  icon: logic_processor
  position: 010
categories:
- misc ingredients blocks
item_ids:
- ae2:logic_processor
- ae2:calculation_processor
- ae2:engineering_processor
- ae2:printed_silicon
- ae2:printed_logic_processor
- ae2:printed_calculation_processor
- ae2:printed_engineering_processor
- ae2:silicon
---

# Процесори

<Row>
  <ItemImage id="logic_processor" scale="4" />

  <ItemImage id="calculation_processor" scale="4" />

  <ItemImage id="engineering_processor" scale="4" />
</Row>

Процесори — один з основних складників [пристроїв](../ae2-mechanics/devices.md) і машин AE2. Вони також одне з перших
великих завдань з автоматизації. Є три типи процесорів, які роблять із золота, істинного кварцу (<ItemLink id="certus_quartz_crystal" />)
і діаманта відповідно. Їх створюють за допомогою [схем штампів](presses.md) у штампувальному пресі (<ItemLink id="inscriber" />) за багатоетапним
процесом (зазвичай його автоматизують серією штампувальних пресів і фільтрованих труб).

## Етапи виробництва

<Column gap="5">
  1.  Зберіть або створіть потрібні складники: кремній, редстоун, золото, кристал істинного кварцу (<ItemLink id="certus_quartz_crystal" />), діамант.

  <RecipeFor id="silicon" />

  <br />

  2.  Відштампуйте попередні друковані компоненти схеми

  <Row>
    <RecipeFor id="printed_silicon" />

    <RecipeFor id="printed_logic_processor" />
  </Row>

  <Row>
    <RecipeFor id="printed_calculation_processor" />

    <RecipeFor id="printed_engineering_processor" />
  </Row>

  <br />

  3.  Фінальне складання

  <Row>
    <RecipeFor id="logic_processor" />

    <RecipeFor id="calculation_processor" />
  </Row>

  <RecipeFor id="engineering_processor" />
</Column>
