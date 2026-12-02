---
navigation:
  parent: example-setups/example-setups-index.md
  title: Аметистова ферма
  icon: minecraft:amethyst_shard
---

# Вирощування аметиста

<ItemLink id="growth_accelerator" /> працює й на аметисті, але звичайні способи фільтрувати [бруньки істинного кварцу](../items-blocks-machines/budding_certus.md)
за допомогою пристрою <ItemLink id="annihilation_plane" /> на аметистових бруньках не діють. На відміну від нестиглих бруньок істинного кварцу, які дають
<ItemLink id="certus_quartz_dust" />, нестиглі аметистові бруньки не дають нічого, тож площина руйнування завжди їх ламатиме,
бо мережа завжди може зберегти «ніщо».

Обійти це можна, зачарувавши площину руйнування Шовковим дотиком. Тоді нестиглі аметистові бруньки *таки* щось дають
(самі блоки бруньок на різних стадіях росту), а отже, їх можна відфільтрувати.

Далі блок <ItemLink id="minecraft:amethyst_cluster" /> знову ставить <ItemLink id="formation_plane" />, а потім
ламає <ItemLink id="annihilation_plane" /> без Шовкового дотику, щоб отримати <ItemLink id="minecraft:amethyst_shard" />.

Зверніть увагу: оскільки друза має напрямок, просто навпроти площини формування має бути суцільна грань блока.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/amethyst_farm.snbt" />

  <BoxAnnotation color="#dddddd" min="2.7 1 1" max="3 2 2">
        (1) Площина руйнування №1: без інтерфейсу налаштування, але зачарована Шовковим дотиком.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="2 1 1" max="2.3 2 2">
        (2) Площина формування: фільтр — Аметистова друза.
        <ItemImage id="minecraft:amethyst_cluster" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1.3 0.7 1" max="2 1 2">
        (3) Площина руйнування №2: без інтерфейсу налаштування, але її можна зачарувати Удачею.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1 0 1" max="1.3 1 2">
        (4) Шина зберігання №1: фільтр — Аметистовий уламок.
        <ItemImage id="minecraft:amethyst_shard" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="0 0 .7" max="1 1 1">
        (5) Шина зберігання №2: фільтр — Аметистовий уламок. Її пріоритет вищий, ніж у Вашого основного сховища.
        <ItemImage id="minecraft:amethyst_shard" scale="2" />
  </BoxAnnotation>

<DiamondAnnotation pos="0 0.5 0.5" color="#00ff00">
        До основної мережі
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Налаштування

* Перша <ItemLink id="annihilation_plane" /> (1) не має інтерфейсу, її не можна налаштувати, але вона має бути зачарована Шовковим дотиком.
* <ItemLink id="formation_plane" /> (2) відфільтрована на блок <ItemLink id="minecraft:amethyst_cluster" />.
* Друга <ItemLink id="annihilation_plane" /> (3) не має інтерфейсу, її не можна налаштувати, але можна зачарувати Удачею.
* Перша <ItemLink id="storage_bus" /> (4) відфільтрована на <ItemLink id="minecraft:amethyst_shard" />.
* Друга <ItemLink id="storage_bus" /> (5) відфільтрована на <ItemLink id="minecraft:amethyst_shard" />, а її
  [пріоритет](../ae2-mechanics/import-export-storage.md#storage-priority) вищий, ніж у Вашого основного сховища.

## Як це працює

1. Перша <ItemLink id="annihilation_plane" /> намагається зламати те, що перед нею, але може зламати лише блок <ItemLink id="minecraft:amethyst_cluster" />,
    бо єдине сховище в підмережі — це <ItemLink id="formation_plane" />, відфільтрована на аметистову друзу. Це працює лише тому, що
площина зачарована Шовковим дотиком; інакше вона могла б ламати нестиглі бруньки, адже вони нічого не дають.
2. <ItemLink id="formation_plane" /> ставить друзу на блок навпроти себе.
3. Друга <ItemLink id="annihilation_plane" /> ламає друзу, отримуючи <ItemLink id="minecraft:amethyst_shard" />.
4. Перша <ItemLink id="storage_bus" /> складає уламки в діжку. Формально її не обов'язково фільтрувати, бо друга площина руйнування
має натрапляти лише на повністю виросші друзи.
5. Друга <ItemLink id="storage_bus" /> дає основній мережі доступ до всіх аметистових уламків у діжці. Їй задано
високий [пріоритет](../ae2-mechanics/import-export-storage.md#storage-priority), щоб аметистові уламки
потрапляли насамперед у діжку, а не в основне сховище.
