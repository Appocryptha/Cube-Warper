---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Комірки енергії
  icon: energy_cell
  position: 110
categories:
- network infrastructure
item_ids:
- ae2:energy_cell
- ae2:dense_energy_cell
- ae2:creative_energy_cell
---
# Комірки енергії

<Row gap="20">
  <BlockImage id="energy_cell" scale="8" p:fullness="4" />

  <BlockImage id="dense_energy_cell" scale="8" p:fullness="4" />

  <BlockImage id="creative_energy_cell" scale="8" />
</Row>

Комірки енергії збільшують сховище [енергії](../ae2-mechanics/energy.md) мережі. Певний буфер енергії допомагає згладжувати
стрибки споживання, коли вставляють або виймають велику кількість предметів, а більші обсяги сховища енергії
дають змогу мережі працювати, поки енергія не виробляється (наприклад, уночі із сонячними панелями), або витримувати величезне миттєве
споживання [просторового сховища](../ae2-mechanics/spatial-io.md).

## Смужки заповнення

<Row>
<BlockImage id="energy_cell" scale="4" p:fullness="0" />
<BlockImage id="energy_cell" scale="4" p:fullness="1" />
<BlockImage id="energy_cell" scale="4" p:fullness="2" />
<BlockImage id="energy_cell" scale="4" p:fullness="3" />
<BlockImage id="energy_cell" scale="4" p:fullness="4" />
</Row>

Смужки збоку комірки відповідають тому, скільки в ній енергії.

*   0 за заряду нижче 25 відсотків
*   1 за заряду від 25 до 50 відсотків
*   2 за заряду від 50 до 75 відсотків
*   3 за заряду від 75 до 99 відсотків
*   4 за заряду понад 99 відсотків

## Типи комірок

*   Комірка енергії (<ItemLink id="energy_cell" />) вміщує 200k AE, і для більшості випадків достатньо однієї: вона легко справляється зі стрибками споживання
    під час звичайної роботи мережі.
*   Щільна комірка енергії (<ItemLink id="dense_energy_cell" />) вміщує 1,6M AE і потрібна, коли Ви хочете живити мережу із запасів енергії або
    витримувати величезне миттєве споживання великих механізмів [просторового сховища](../ae2-mechanics/spatial-io.md).
*   Творча комірка енергії (<ItemLink id="creative_energy_cell" />) — творчий предмет для тестування, що дає НЕСКІНЧЕННУ ПОВЕРРРР чи як там.

## Рецепти

<Row>
  <RecipeFor id="energy_cell" />

  <RecipeFor id="dense_energy_cell" />
</Row>
