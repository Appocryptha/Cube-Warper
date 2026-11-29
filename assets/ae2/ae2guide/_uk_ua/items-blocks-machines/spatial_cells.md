---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Просторові комірки
  icon: spatial_storage_cell_128
  position: 410
categories:
- tools
item_ids:
- ae2:spatial_storage_cell_2
- ae2:spatial_storage_cell_16
- ae2:spatial_storage_cell_128
- ae2:spatial_cell_component_2
- ae2:spatial_cell_component_16
- ae2:spatial_cell_component_128
---

# Комірки зберігання простору

  <Row>
    <ItemImage id="spatial_storage_cell_2" scale="4" />

    <ItemImage id="spatial_storage_cell_16" scale="4" />

    <ItemImage id="spatial_storage_cell_128" scale="4" />
  </Row>

Комірки зберігання простору призначені для [зберігання фізичних обсягів простору](../ae2-mechanics/spatial-io.md).
Вони використовуються в блоці <ItemLink id="spatial_io_port" />.

На відміну від [комірок зберігання](../items-blocks-machines/storage_cells.md), просторові комірки не можна переформатувати.

Ще раз: **ПРОСТОРОВУ КОМІРКУ НЕ МОЖНА СКИНУТИ, ПЕРЕФОРМАТУВАТИ ЧИ ЗМІНИТИ ЇЇ РОЗМІР, ЩОЙНО ЇЇ ВИКОРИСТАНО.** Якщо потрібні інші розміри, створіть нову комірку.


## Рецепти

  <Row>
    <Recipe id="network/cells/spatial_storage_cell_2_cubed_storage" />

    <Recipe id="network/cells/spatial_storage_cell_16_cubed_storage" />

    <Recipe id="network/cells/spatial_storage_cell_128_cubed_storage" />
  </Row>

# Основи

Комірки можна створити з просторового компонента та основи або за рецептом основи навколо просторового компонента:

<Row>
  <Recipe id="network/cells/spatial_storage_cell_2_cubed" />

  <Recipe id="network/cells/spatial_storage_cell_2_cubed_storage" />
</Row>

Самі по собі основи створюються так:

  <RecipeFor id="item_cell_housing" />

# Просторові компоненти

Просторові компоненти — це серцевина комірок зберігання простору. Кожен рівень збільшує розміри обсягу, який можна
зберегти, у 8 разів.

  <Row>
    <RecipeFor id="spatial_cell_component_2" />

    <RecipeFor id="spatial_cell_component_16" />

    <RecipeFor id="spatial_cell_component_128" />
  </Row>
