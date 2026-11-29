---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Зарядний пристрій
  icon: charger
  position: 310
categories:
- machines
item_ids:
- ae2:charger
---
# Зарядний пристрій

<BlockImage id="charger" scale="8" />

Зарядний пристрій дає змогу заряджати
підтримувані інструменти та кристали істинного кварцу (<ItemLink id="certus_quartz_crystal" />).

Живлення можна подавати зверху або знизу: або [кабелями](cables.md) AE2, або кабелями живлення з інших модів. Він
приймає як енергію AE2 (AE), так і Forge Energy (FE). Предмети можна вставляти й виймати з будь-якого боку. Виймати можна лише
результати, тож фільтри, щоб не витягти замість заряджених кристалів звичайні, не потрібні. Для зручності автоматизації його можна повертати
ключем із істинного кварцу (<ItemLink id="certus_quartz_wrench" />).

З його допомогою можна створити заряджений кристал істинного кварцу (<ItemLink id="charged_certus_quartz_crystal" />)
зі звичайного (<ItemLink id="certus_quartz_crystal" />), а метеоритний компас (<ItemLink id="meteorite_compass" />) — зі звичайного компаса (<ItemLink id="minecraft:compass" />).

Щоб живити його вручну, поставте дерев’яну ручку (<ItemLink id="crank" />) зверху або знизу й клацайте по ньому ПКМ, доки предмет не зарядиться.

Також він слугує робочим місцем для жителя AE2.

## Проста автоматизація

Наприклад, завдяки можливості повороту зарядні пристрої можна напівавтоматизувати так:

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/charger_hopper.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Рецепт

<RecipeFor id="charger" />
