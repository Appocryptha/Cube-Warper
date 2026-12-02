---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Родючий істинний кварц
  icon: flawless_budding_quartz
  position: 010
categories:
- misc ingredients blocks
item_ids:
- ae2:flawless_budding_quartz
- ae2:flawed_budding_quartz
- ae2:chipped_budding_quartz
- ae2:damaged_budding_quartz
- ae2:small_quartz_bud
- ae2:medium_quartz_bud
- ae2:large_quartz_bud
- ae2:quartz_cluster
---
# Родючий істинний кварц

(також дивіться [Ріст істинного кварцу](../ae2-mechanics/certus-growth.md))

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/budding_blocks.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Бруньки істинного кварцу проростають із блоків родючого істинного кварцу, подібно до аметисту. Їх можна знайти в [метеоритах](../ae2-mechanics/meteorites.md).
Є 4 ступені родючого істинного кварцу: бездоганний, ґанджовитий, надщерблений і пошкоджений. Найпростіше розрізнити їх
за допомогою мода на кшталт HWYLA, Jade, The One Probe тощо (або екрана F3).

У ґанджовитого, надщербленого й пошкодженого родючого кварцу щоразу, коли брунька зростає на одну стадію, блок має шанс
зіпсуватися на один ступінь, і зрештою перетворюється на звичайний блок <ItemLink id="quartz_block" />.

Бездоганний родючий кварц від росту бруньок не псується і є нескінченним джерелом.

Якщо зламати блок родючого кварцу звичайним кайлом, він погіршиться на 1 ступінь. Якщо зламати кайлом
із шовковим дотиком, він не погіршиться, хіба що був бездоганним. **Тобто бездоганні блоки родючого кварцу не можна
підібрати й перенести кайлом.** Натомість їх можна «вирізати й вставити» в інше місце за допомогою [просторового сховища](../ae2-mechanics/spatial-io.md).

## Рецепти

Ґанджовитий, надщерблений і пошкоджений родючий кварц можна створити, кинувши блок попереднього ступеня (або блок <ItemLink id="quartz_block" />)
у воду з одним чи кількома предметами <ItemLink id="charged_certus_quartz_crystal" />.

Бездоганний родючий кварц створити не можна, його можна лише знайти у світі.

<Row>
  <RecipeFor id="damaged_budding_quartz" />

  <RecipeFor id="chipped_budding_quartz" />

  <RecipeFor id="flawed_budding_quartz" />
</Row>
