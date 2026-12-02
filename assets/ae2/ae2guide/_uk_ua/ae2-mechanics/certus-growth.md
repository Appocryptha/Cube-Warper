---
navigation:
  parent: ae2-mechanics/ae2-mechanics-index.md
  title: Вирощування істинного кварцу
  icon: quartz_cluster
---

# Вирощування істинного кварцу

## По суті, просто скопійовано зі сторінки «Початок роботи»

<GameScene zoom="6" background="transparent">
<ImportStructure src="../assets/assemblies/budding_certus_1.snbt" />
</GameScene>

Бруньки істинного кварцу проростають із [родючих блоків істинного кварцу](../items-blocks-machines/budding_certus.md), подібно до аметисту. Якщо зламати бруньку, яка ще не
виросла, з неї випаде один предмет — <ItemLink id="certus_quartz_dust" />, і удача на це не впливає. Якщо зламати повністю вирослу друзу, з неї випаде чотири кристали
(<ItemLink id="certus_quartz_crystal" />), а удача збільшить цю кількість.

Існує 4 рівні родючих блоків істинного кварцу: бездоганний, ґанджовитий, надщерблений і пошкоджений.

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/budding_blocks.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Щоразу, коли бруньки виростають на одну стадію, родючий блок має шанс погіршитися на один рівень і зрештою перетворитися на
звичайний блок істинного кварцу. Їх можна відновити (і створити нові родючі блоки), кинувши родючий блок (або
блок істинного кварцу) у воду разом з одним чи кількома зарядженими кристалами (<ItemLink id="charged_certus_quartz_crystal" />).

<RecipeFor id="damaged_budding_quartz" />

Бездоганні родючі блоки істинного кварцу не погіршуються й нескінченно генерують істинний кварц. Проте їх не можна створити або перемістити
кайлом, навіть із шовковим дотиком. (Хоча їх *можна* перемістити за допомогою [просторового зберігання](../ae2-mechanics/spatial-io.md).)

Самі по собі бруньки істинного кварцу ростуть дуже повільно. На щастя, <ItemLink id="growth_accelerator" /> значно
прискорює цей процес, якщо поставити його поруч із родючим блоком. Збудуйте кілька таких прискорювачів у першу чергу.

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/budding_certus_2.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Якщо Вам бракує кварцу, щоб ще й створити приймач енергії (<ItemLink id="energy_acceptor" />) або вібраційну камеру (<ItemLink id="vibration_chamber" />),
можна створити дерев’яну ручку (<ItemLink id="crank" />) і прикріпити її до кінця прискорювача.

Автоматичний збір істинного кварцу [описано тут](../example-setups/simple-certus-farm.md).
