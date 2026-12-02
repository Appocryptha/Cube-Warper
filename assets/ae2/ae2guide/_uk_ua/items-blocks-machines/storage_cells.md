---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Комірки зберігання
  icon: item_storage_cell_1k
  position: 410
categories:
- tools
item_ids:
- ae2:item_cell_housing
- ae2:fluid_cell_housing
- ae2:cell_component_1k
- ae2:cell_component_4k
- ae2:cell_component_16k
- ae2:cell_component_64k
- ae2:cell_component_256k
- ae2:item_storage_cell_1k
- ae2:item_storage_cell_4k
- ae2:item_storage_cell_16k
- ae2:item_storage_cell_64k
- ae2:item_storage_cell_256k
- ae2:fluid_storage_cell_1k
- ae2:fluid_storage_cell_4k
- ae2:fluid_storage_cell_16k
- ae2:fluid_storage_cell_64k
- ae2:fluid_storage_cell_256k
---

# Комірки зберігання

<Column>
  <Row>
    <ItemImage id="item_storage_cell_1k" scale="4" />

    <ItemImage id="item_storage_cell_4k" scale="4" />

    <ItemImage id="item_storage_cell_16k" scale="4" />

    <ItemImage id="item_storage_cell_64k" scale="4" />

    <ItemImage id="item_storage_cell_256k" scale="4" />
  </Row>

  <Row>
    <ItemImage id="fluid_storage_cell_1k" scale="4" />

    <ItemImage id="fluid_storage_cell_4k" scale="4" />

    <ItemImage id="fluid_storage_cell_16k" scale="4" />

    <ItemImage id="fluid_storage_cell_64k" scale="4" />

    <ItemImage id="fluid_storage_cell_256k" scale="4" />
  </Row>
</Column>

Комірки зберігання — один із основних способів зберігання в Applied Energistics. Їх ставлять у блоки <ItemLink id="drive" />
або <ItemLink id="chest" />.

Пояснення їхньої місткості в байтах і типах дивіться в розділі [Байти й типи](../ae2-mechanics/bytes-and-types.md).

Компоненти зберігання можна витягти з основи, якщо комірка порожня: натисніть Shift + ПКМ, тримаючи комірку в руці.

## Місткість зберігання за різної кількості типів

Через [початкові витрати на типи](../ae2-mechanics/bytes-and-types.md) комірка з 1 типом вміщує вдвічі більше, ніж комірка, у якій використано всі 63 типи.

| Комірка                                  | Загальна місткість комірки з 1 використаним типом | Загальна місткість комірки з 63 використаними типами |
| ---------------------------------------- | ------------------------------------------------: | ---------------------------------------------------: |
| <ItemLink id="item_storage_cell_1k" />   |                                             8 128 |                                                4 160 |
| <ItemLink id="item_storage_cell_4k" />   |                                            32 512 |                                               16 640 |
| <ItemLink id="item_storage_cell_16k" />  |                                           130 048 |                                               66 560 |
| <ItemLink id="item_storage_cell_64k" />  |                                           520 192 |                                              266 240 |
| <ItemLink id="item_storage_cell_256k" /> |                                         2 080 768 |                                            1 064 960 |


## Розмітка

Комірки можна відфільтрувати так, щоб вони приймали лише певні предмети, так само, як і шини зберігання (<ItemLink id="storage_bus" />). Це
робиться у блоці <ItemLink id="cell_workbench" />.

Предмети можна перетягувати в слоти з JEI/REI, навіть якщо у Вас насправді немає цього предмета.

## Покращення

Комірки зберігання підтримують такі [покращення](upgrade_cards.md), які вставляються через блок <ItemLink id="cell_workbench" />:

*   <ItemLink id="fuzzy_card" /> (недоступна для рідинних комірок) дозволяє розмітити комірку за рівнем пошкодження та/або ігнорувати NBT предмета
*   <ItemLink id="inverter_card" /> перемикає фільтр із білого списку на чорний
*   <ItemLink id="equal_distribution_card" /> виділяє кожному типу однаковий обсяг байтів комірки, тож один тип не може заповнити всю комірку
*   <ItemLink id="void_card" /> знищує предмети, які вставляються, якщо комірка повна (або виділений для цього типу простір, якщо
    є картка рівного розподілу); корисно, щоб ферми не забивалися. Не забудьте розмітити комірку!
*   Портативні комірки приймають предмет <ItemLink id="energy_card" />, щоб збільшити місткість їхньої батареї

## Фарбування

Портативні комірки для предметів і рідин можна фарбувати так само, як шкіряну броню, створюючи їх разом із барвниками.

# Основи

Комірки можна створити з компонента зберігання та основи або за рецептом основи навколо компонента зберігання:

<Row>
  <Recipe id="network/cells/item_storage_cell_1k" />

  <Recipe id="network/cells/item_storage_cell_1k_storage" />
</Row>

Самі по собі основи створюються так:

<Row>
  <RecipeFor id="item_cell_housing" />

  <RecipeFor id="fluid_cell_housing" />
</Row>

# Компоненти зберігання

Компоненти зберігання — серцевина всіх комірок AE2, вони визначають їхню місткість. Кожен рівень збільшує місткість
у 4 рази й коштує 3 компоненти попереднього рівня.

<Column>
  <Row>
    <RecipeFor id="cell_component_1k" />

    <RecipeFor id="cell_component_4k" />

    <RecipeFor id="cell_component_16k" />
  </Row>

  <Row>
    <RecipeFor id="cell_component_64k" />

    <RecipeFor id="cell_component_256k" />
  </Row>
</Column>

# Комірки зберігання предметів

Комірки зберігання предметів вміщують до 63 різних типів предметів і доступні в усіх стандартних місткостях.

<Column>
  <Row>
    <Recipe id="network/cells/item_storage_cell_1k_storage" />

    <Recipe id="network/cells/item_storage_cell_4k_storage" />

    <Recipe id="network/cells/item_storage_cell_16k_storage" />
  </Row>

  <Row>
    <Recipe id="network/cells/item_storage_cell_64k_storage" />

    <Recipe id="network/cells/item_storage_cell_256k_storage" />
  </Row>
</Column>

## Портативні комірки для предметів

Вони діють як крихітна версія блока <ItemLink id="chest" /> у Вашій кишені або як різновид наплічника. Їх можна заряджати в блоці <ItemLink id="charger" />.

На відміну від стандартних комірок зберігання, у цих кількість типів *зменшується* зі зростанням місткості в байтах, а загальна
місткість у байтах удвічі менша.

Окрім карток покращень, які можуть приймати всі комірки, вони також приймають предмет <ItemLink id="energy_card" />, щоб покращити внутрішні батареї.

<Column>
  <Row>
    <RecipeFor id="portable_item_cell_1k" />

    <RecipeFor id="portable_item_cell_4k" />

    <RecipeFor id="portable_item_cell_16k" />
  </Row>

  <Row>
    <RecipeFor id="portable_item_cell_64k" />

    <RecipeFor id="portable_item_cell_256k" />
  </Row>
</Column>

# Комірки зберігання рідини

Комірки зберігання рідини вміщують до 5 різних типів рідин і доступні в усіх стандартних місткостях.

<Column>
  <Row>
    <Recipe id="network/cells/fluid_storage_cell_1k_storage" />

    <Recipe id="network/cells/fluid_storage_cell_4k_storage" />

    <Recipe id="network/cells/fluid_storage_cell_16k_storage" />
  </Row>

  <Row>
    <Recipe id="network/cells/fluid_storage_cell_64k_storage" />

    <Recipe id="network/cells/fluid_storage_cell_256k_storage" />
  </Row>
</Column>

## Портативні комірки для рідин

Вони діють як крихітна версія блока <ItemLink id="chest" /> у Вашій кишені або як різновид наплічника. Їх можна заряджати в блоці <ItemLink id="charger" />.

На відміну від стандартних комірок зберігання, у цих кількість типів *зменшується* зі зростанням місткості в байтах, а загальна
місткість у байтах удвічі менша.

Окрім карток покращень, які можуть приймати всі комірки, вони також приймають предмет <ItemLink id="energy_card" />, щоб покращити внутрішні батареї.

<Column>
  <Row>
    <RecipeFor id="portable_fluid_cell_1k" />

    <RecipeFor id="portable_fluid_cell_4k" />

    <RecipeFor id="portable_fluid_cell_16k" />
  </Row>

  <Row>
    <RecipeFor id="portable_fluid_cell_64k" />

    <RecipeFor id="portable_fluid_cell_256k" />
  </Row>
</Column>

# Творчі комірки для предметів і рідин

<Row>
  <ItemImage id="creative_item_cell" scale="2" />

  <ItemImage id="creative_fluid_cell" scale="2" />
</Row>

Творчі комірки для предметів і рідин **не дають нескінченного сховища**. Натомість вони працюють як нескінченні джерела й стоки будь-якого
предмета чи рідини, на які Ви їх [розмітите](cell_workbench.md).
