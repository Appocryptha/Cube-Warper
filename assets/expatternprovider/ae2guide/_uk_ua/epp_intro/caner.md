---
navigation:
    parent: epp_intro/epp_intro-index.md
    title: ME Caner
    icon: expatternprovider:caner
categories:
- extended devices
item_ids:
- expatternprovider:caner
---

# ME Caner

<BlockImage id="expatternprovider:caner" scale="8"></BlockImage>

ME Caner — це машина, яка «консервує» ресурси, зокрема рідини, гази Mekanism, ману Botania і навіть енергію!

Перший слот призначений для того, чим наповнювати, а другий — для того, що наповнюватиметься.

Для роботи їй потрібна енергія, і кожна операція коштує 80 AE.

![GUI](../pic/caner_gui.png)

За замовчуванням вона наповнює лише рідини. Щоб вона наповнювала й інші ресурси, потрібно встановити відповідне доповнення.

### Підтримувані доповнення:
- Applied Flux
- Applied Mekanistics
- Applied Botanics Addon

## Автоматичне створення з ME Caner

Лише верхня та нижня сторони можуть приймати енергію й під'єднуватися до мережі.

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../structure/caner_example.snbt"></ImportStructure>
</GameScene>

Проста схема з ME Caner. ME Caner автоматично викине наповнений предмет, щойно отримає складники від пристрою <ItemLink id="ae2:pattern_provider" />.

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../structure/caner_auto.snbt"></ImportStructure>
</GameScene>

Шаблон має містити лише ресурс, яким наповнюють, і контейнер, який наповнюють. Ось кілька прикладів:

Наповнення відра водою:

![P1](../pic/fill_water.png)

Заряджання Енергетичного планшета (потрібен Applied Flux):

![P1](../pic/fill_energy.png)


## Розконсервування

ME Caner також може вичерпувати ресурси з контейнерів у режимі «Порожньо». Для цього в шаблоні потрібно поміняти місцями вхідні та вихідні предмети.
