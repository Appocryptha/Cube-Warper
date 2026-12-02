---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Квантовий міст
  icon: quantum_ring
  position: 110
categories:
- network infrastructure
item_ids:
- ae2:quantum_link
- ae2:quantum_ring
---

# Квантовий мережевий міст

![Зібраний квантовий мережевий міст](../assets/diagrams/quantum_bridge_demonstration.png)

Квантові мережеві мости можуть розширювати [мережу](../ae2-mechanics/me-network-connections.md) на нескінченні відстані й навіть між вимірами.
Загалом вони передають 32 канали (незалежно від того, як кабелі підключені до кожної грані), по суті працюючи
як бездротовий [щільний кабель](cables.md#dense-cable).

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/quantum_bridge_internal_structure_1.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/quantum_bridge_internal_structure_2.snbt" />

  <BoxAnnotation color="#33dd33" min="1 1 1" max="6 2 3">
        Уявний кабель між двома кінцевими точками
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Зверніть увагу: **обидві сторони мають бути в завантажених чанках**, тож якщо ці 2 сторони далеко одна від одної, потрібно використати
блок <ItemLink id="spatial_anchor" /> або інший завантажувач чанків.

# ME-Квантове кільце

<BlockImage id="quantum_ring" scale="8" />

Вісім таких блоків, розміщених навколо блока <ItemLink id="quantum_link" />, утворюють
квантовий мережевий міст. Мережеві з'єднання приймають лише 4 блоки <ItemLink id="quantum_ring" />,
що прилягають до блока <ItemLink id="quantum_link" />;
4 кутові блоки не можуть підключатися до кабелів.

## Рецепт

<RecipeFor id="quantum_ring" />

# ME-Камера квантового зв'язку

<BlockImage id="quantum_link" scale="8" />

Цей блок, оточений блоками <ItemLink id="quantum_ring" />,
утворює квантовий мережевий міст. Він не підключається до жодних кабелів і реєструється
як частина мережі лише тоді, коли повний міст зібрано.

В інвентарі цього блока вміститься лише одна <ItemLink id="quantum_entangled_singularity" />, а доступ до нього
можна автоматизувати.

## Рецепт

<RecipeFor id="quantum_link" />
