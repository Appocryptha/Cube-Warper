---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Приймач енергії
  icon: energy_acceptor
  position: 110
categories:
- network infrastructure
item_ids:
- ae2:energy_acceptor
---
# Приймач енергії

<Row gap="20">
<BlockImage id="energy_acceptor" scale="8" /> 

<GameScene zoom="8" background="transparent">
  <ImportStructure src="../assets/blocks/cable_energy_acceptor.snbt" />
</GameScene>
</Row>

Приймач енергії перетворює поширені види енергії з інших технічних модів на внутрішню форму [енергії](../ae2-mechanics/energy.md) AE2,
тобто AE. Хоча контролер (<ItemLink id="controller" />) теж це вміє, грані контролера цінні, тож часто краще використати
приймач енергії.

Співвідношення перетворення Forge Energy і Techreborn Energy таке:

*   2 FE = 1 AE (Forge)
*   1 E  = 2 AE (Fabric)

Швидкість перетворення повністю залежить від того, скільки AE може зберігати Ваша мережа, з причин, пояснених на
[цій сторінці](../ae2-mechanics/energy.md).

## Різновиди

Приймачі енергії бувають у 2 різновидах: звичайний і плоский/[компонент](../ae2-mechanics/cable-subparts.md). Це дає змогу робити деякі механізми компактнішими.

Приймачі енергії можна міняти між звичайним і плоским у верстаку.

## Рецепт

<RecipeFor id="energy_acceptor" />

<RecipeFor id="cable_energy_acceptor" />
