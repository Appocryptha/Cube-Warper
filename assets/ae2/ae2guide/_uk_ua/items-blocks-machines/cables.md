---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: Кабелі
  icon: fluix_glass_cable
  position: 110
categories:
- network infrastructure
item_ids:
- ae2:white_glass_cable
- ae2:orange_glass_cable
- ae2:magenta_glass_cable
- ae2:light_blue_glass_cable
- ae2:yellow_glass_cable
- ae2:lime_glass_cable
- ae2:pink_glass_cable
- ae2:gray_glass_cable
- ae2:light_gray_glass_cable
- ae2:cyan_glass_cable
- ae2:purple_glass_cable
- ae2:blue_glass_cable
- ae2:brown_glass_cable
- ae2:green_glass_cable
- ae2:red_glass_cable
- ae2:black_glass_cable
- ae2:fluix_glass_cable
- ae2:white_covered_cable
- ae2:orange_covered_cable
- ae2:magenta_covered_cable
- ae2:light_blue_covered_cable
- ae2:yellow_covered_cable
- ae2:lime_covered_cable
- ae2:pink_covered_cable
- ae2:gray_covered_cable
- ae2:light_gray_covered_cable
- ae2:cyan_covered_cable
- ae2:purple_covered_cable
- ae2:blue_covered_cable
- ae2:brown_covered_cable
- ae2:green_covered_cable
- ae2:red_covered_cable
- ae2:black_covered_cable
- ae2:fluix_covered_cable
- ae2:white_covered_dense_cable
- ae2:orange_covered_dense_cable
- ae2:magenta_covered_dense_cable
- ae2:light_blue_covered_dense_cable
- ae2:yellow_covered_dense_cable
- ae2:lime_covered_dense_cable
- ae2:pink_covered_dense_cable
- ae2:gray_covered_dense_cable
- ae2:light_gray_covered_dense_cable
- ae2:cyan_covered_dense_cable
- ae2:purple_covered_dense_cable
- ae2:blue_covered_dense_cable
- ae2:brown_covered_dense_cable
- ae2:green_covered_dense_cable
- ae2:red_covered_dense_cable
- ae2:black_covered_dense_cable
- ae2:fluix_covered_dense_cable
- ae2:white_smart_cable
- ae2:orange_smart_cable
- ae2:magenta_smart_cable
- ae2:light_blue_smart_cable
- ae2:yellow_smart_cable
- ae2:lime_smart_cable
- ae2:pink_smart_cable
- ae2:gray_smart_cable
- ae2:light_gray_smart_cable
- ae2:cyan_smart_cable
- ae2:purple_smart_cable
- ae2:blue_smart_cable
- ae2:brown_smart_cable
- ae2:green_smart_cable
- ae2:red_smart_cable
- ae2:black_smart_cable
- ae2:fluix_smart_cable
- ae2:white_smart_dense_cable
- ae2:orange_smart_dense_cable
- ae2:magenta_smart_dense_cable
- ae2:light_blue_smart_dense_cable
- ae2:yellow_smart_dense_cable
- ae2:lime_smart_dense_cable
- ae2:pink_smart_dense_cable
- ae2:gray_smart_dense_cable
- ae2:light_gray_smart_dense_cable
- ae2:cyan_smart_dense_cable
- ae2:purple_smart_dense_cable
- ae2:blue_smart_dense_cable
- ae2:brown_smart_dense_cable
- ae2:green_smart_dense_cable
- ae2:red_smart_dense_cable
- ae2:black_smart_dense_cable
- ae2:fluix_smart_dense_cable
---
# Кабелі

<GameScene zoom="3" background="transparent">
  <ImportStructure src="../assets/assemblies/cables.snbt" />
  <IsometricCamera yaw="180" pitch="30" />
</GameScene>

Хоча ME-мережі також утворюються сусідніми машинами з підтримкою ME, кабелі — основний спосіб
розширити ME-мережу на більші площі.

Кабелі різних кольорів дають змогу не допустити з'єднання сусідніх кабелів між собою,
завдяки чому [канали](../ae2-mechanics/channels.md) розподіляються ефективніше. Вони також впливають на колір під'єднаних до них терміналів,
тож усі термінали не обов'язково мають бути фіолетовими. Флюїксові кабелі з'єднуються з усіма іншими кольорами.

Зауважте: **КАНАЛИ НЕ МАЮТЬ НІЧОГО СПІЛЬНОГО З КОЛЬОРОМ КАБЕЛЮ**

## Важлива примітка

**Якщо Ви новачок в AE2 і незнайомі з каналами, використовуйте розумний кабель і щільний розумний кабель усюди, де можете.
Вони показують, як канали прокладаються мережею, тож їхня поведінка стає зрозумілішою.**

## Ще одна примітка

**Це не труби для предметів, рідин, енергії тощо.** Вони не мають внутрішнього інвентарю, постачальники шаблонів і машини не «штовхають»
у них нічого, вони лише з'єднують [пристрої](../ae2-mechanics/devices.md) AE2 у мережу.

## Скляний кабель

<GameScene zoom="6" background="transparent">
<ImportStructure src="../assets/assemblies/fluix_glass_cable.snbt" />
<IsometricCamera yaw="195" pitch="30" />
</GameScene>

Флюїксовий скляний кабель (<ItemLink id="fluix_glass_cable" />) — найпростіший у виготовленні кабель, він передає живлення
і до 8 [каналів](../ae2-mechanics/channels.md). Він буває 17 різних кольорів,
типовий — флюїксовий, і його можна пофарбувати в будь-який колір будь-яким із 16 барвників.

Щоб створити кольорові кабелі, оточіть барвник будь-якого типу 8 кабелями того самого
типу (колір кабелів не має значення, але тип має бути однаковий:
скляний, розумний тощо). Також кабелі можна фарбувати в світі будь-яким пензлем, сумісним із Forge.

Будь-який кольоровий кабель можна поєднати з відром води, щоб зняти барвник.

Кабель можна вкрити вовною, щоб створити флюїксовий покритий кабель (<ItemLink id="fluix_covered_cable" />), а створивши флюїксовий розумний кабель (<ItemLink id="fluix_smart_cable" />), Ви краще зрозумієте, що відбувається
з Вашими [каналами](../ae2-mechanics/channels.md).

<RecipeFor id="fluix_glass_cable" />

<RecipeFor id="blue_glass_cable" />

## Покритий кабель

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/fluix_covered_cable.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Покритий кабель не дає ігрових переваг порівняно зі скляним (<ItemLink id="fluix_glass_cable" />). Проте його можна використати
як альтернативний естетичний вибір, якщо Вам більше подобається покритий вигляд.

Його можна фарбувати так само, як і скляний кабель (<ItemLink id="fluix_glass_cable" />). Чотири покриті кабелі (<ItemLink id="fluix_covered_cable" />) можна поєднати
з редстоуном і світлокаменем, щоб створити щільний покритий кабель (<ItemLink id="fluix_covered_dense_cable" />).

<Recipe id="network/cables/covered_fluix" />

<RecipeFor id="blue_covered_cable" />

## Щільний кабель

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/fluix_covered_dense_cable.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Кабель більшої місткості: може нести 32 канали, на відміну від звичайного, що несе лише 8,
проте він не підтримує шини, тож перед використанням шин або
панелей потрібно спершу перейти зі щільного кабелю на менший (наприклад, скляний (<ItemLink id="fluix_glass_cable" />) або розумний (<ItemLink id="fluix_smart_cable" />)).

Щільні кабелі трохи змінюють поведінку «найкоротшого шляху» для каналів: канали обирають найкоротший шлях до
щільного кабелю, а потім найкоротший шлях крізь нього до контролера.

<Recipe id="network/cables/dense_covered_fluix" />

<RecipeFor id="blue_covered_dense_cable" />

## Розумний кабель

<Row>
<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/fluix_smart_cable.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>
<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/fluix_smart_dense_cable.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>
</Row>

Хоча за виглядом він трохи схожий на покритий кабель (<ItemLink id="fluix_covered_cable" />), він
виконує діагностичну функцію, візуалізуючи використання каналів на кабелях:
канали виглядають як підсвічені кольорові лінії вздовж чорної смуги
на кабелі, і так Ви бачите, як використовуються канали
у Вашій мережі. У звичайних розумних кабелів перші чотири канали показуються лініями кольору
кабелю, наступні чотири — білими лініями. У щільного розумного кабелю кожна смуга позначає 4 канали.

У мережах із контролером (<ItemLink id="controller" />) лінії на кабелях показують точний шлях, яким ідуть канали.

Розумні кабелі в автономних мережах показують кількість каналів, які використовує вся мережа, а не кількість каналів, що проходять саме через цей кабель.

Їх також можна фарбувати так само, як і скляний кабель (<ItemLink id="fluix_glass_cable" />).

<Recipe id="network/cables/smart_fluix" />

<Recipe id="network/cables/dense_smart_fluix" />

<RecipeFor id="blue_smart_cable" />
