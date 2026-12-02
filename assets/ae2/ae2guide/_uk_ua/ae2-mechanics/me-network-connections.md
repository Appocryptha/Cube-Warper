---
navigation:
  parent: ae2-mechanics/ae2-mechanics-index.md
  title: З'єднання ME-мережі
  icon: fluix_glass_cable
---

# З'єднання ME-мережі

## Що означає «мережа»?

«Мережа» — це група [пристроїв](../ae2-mechanics/devices.md), з'єднаних блоками, які можуть передавати [канали](../ae2-mechanics/channels.md),
як-от [кабелі](../items-blocks-machines/cables.md) або машини й [пристрої](../ae2-mechanics/devices.md) на повний блок
(<ItemLink id="charger" />, <ItemLink id="interface" />, <ItemLink id="drive" /> тощо).
Технічно навіть один кабель — це вже мережа.

## Відступ про розташування пристроїв

Для [пристроїв](../ae2-mechanics/devices.md), які виконують певну мережеву функцію (як-от <ItemLink id="interface" />,
що віддає в [мережеве сховище](../ae2-mechanics/import-export-storage.md) і забирає з нього, <ItemLink id="level_emitter" />,
що зчитує вміст мережевого сховища, або <ItemLink id="drive" />, що саме є мережевим сховищем),
фізичне розташування пристрою не має значення.

Ще раз: **фізичне розташування пристрою не має значення**. Важливо лише, щоб пристрій був підключений до мережі
(і, звісно, до якої саме).

## З'єднання в мережі

Простий спосіб визначити, що під'єднано до мережі, — скористатися мережевим інструментом (<ItemLink id="network_tool" />). Він покаже кожен
компонент мережі, тож якщо Ви бачите те, чого не мало б бути, або не бачите того, що мало б, у Вас проблема.

Наприклад, це 2 окремі мережі.

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/2_networks_1.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 0" max="1 2 2">
        Мережа 1
  </BoxAnnotation>

<BoxAnnotation color="#915dcd" min="2 0 0" max="3 2 2">
        Мережа 2
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Це теж 2 окремі мережі, бо <ItemLink id="quartz_fiber" /> передає [енергію](../ae2-mechanics/energy.md),
але не забезпечує мережевого з'єднання.

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/2_networks_2.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 0" max="1 2 2">
        Мережа 1
  </BoxAnnotation>

  <BoxAnnotation color="#915dcd" min="1.3 0 0" max="3 2 2">
        Мережа 2
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

А ось це лише 1 мережа, а не 2 окремі. [Квантовий міст](../items-blocks-machines/quantum_bridge.md) діє як
бездротовий [щільний кабель](../items-blocks-machines/cables.md#dense-cable), тож обидва його кінці належать до однієї мережі.

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/actually_1_network.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 0" max="7 3 3">
        Усе це 1 мережа
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Це також лише 1 мережа, бо колір [кабелю](../items-blocks-machines/cables.md) не стосується мережевих з'єднань, окрім того, що кабелі різних кольорів не
з'єднуються між собою. Усі кольори з'єднуються з флюїксовими (або «безбарвними») кабелями.

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/actually_1_network_2.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 0" max="4 2 2">
        Усе це 1 мережа
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Менш інтуїтивні з'єднання

Тут це лише 1 мережа, бо <ItemLink id="pattern_provider" />, будучи пристроєм на повний блок, діє як
кабель, і <ItemLink id="inscriber" /> теж. Тож мережеве з'єднання проходить крізь
постачальник і штампувальний прес.

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/pattern_provider_network_connection_1.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 0" max="4 2 2">
        Усе це 1 мережа
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Щоб цього уникнути (корисно для багатьох механізмів автоматичного створення з [підмережами](../ae2-mechanics/subnetworks.md)),
можна натиснути ПКМ по постачальнику ключем (<ItemLink id="certus_quartz_wrench" />), зробивши його спрямованим: тоді він
не пропускатиме канали через одну зі сторін.

<Row gap="40">
<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/pattern_provider_network_connection_2.snbt" />

  <BoxAnnotation color="#915dcd" min="0 0 0" max="2 2 2">
        Мережа 1
  </BoxAnnotation>

  <BoxAnnotation color="#915dcd" min="2 0 0" max="4 2 2">
        Мережа 2
  </BoxAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/pattern_provider_directional_connection.snbt" />

  <BoxAnnotation color="#ee3333" min="1 .3 .3" max="1.3 .7 .7">
        Зверніть увагу, що кабель не з'єднується
  </BoxAnnotation>

  <IsometricCamera yaw="255" pitch="30" />
</GameScene>
</Row>

Інші частини, що не забезпечують спрямованих мережевих з'єднань, — це більшість [компонентів](../ae2-mechanics/cable-subparts.md)-
[пристроїв](../ae2-mechanics/devices.md), як-от <ItemLink id="import_bus" />, <ItemLink id="storage_bus" /> і
<ItemLink id="cable_interface" />.

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/subpart_no_connection.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>