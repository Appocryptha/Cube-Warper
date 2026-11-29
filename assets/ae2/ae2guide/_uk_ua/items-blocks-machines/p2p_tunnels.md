---
navigation:
  parent: items-blocks-machines/items-blocks-machines-index.md
  title: P2P тунелі
  icon: me_p2p_tunnel
  position: 210
categories:
- devices
item_ids:
- ae2:me_p2p_tunnel
- ae2:redstone_p2p_tunnel
- ae2:item_p2p_tunnel
- ae2:fluid_p2p_tunnel
- ae2:fe_p2p_tunnel
- ae2:light_p2p_tunnel
---

# Тунелі «точка-точка»

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/p2p_tunnels.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

P2P тунелі — це спосіб переміщувати предмети, рідини, редстоун-сигнали, енергію, світло та [канали](../ae2-mechanics/channels.md)
по мережі, не взаємодіючи з нею напряму. Існує багато різновидів P2P тунелів, але кожен
переносить лише свій тип речей. По суті, вони діють як портали, що напряму з'єднують
дві грані блоків на відстані. Вони не двосторонні: є визначені входи та виходи.

![Portal](../assets/assemblies/p2p_portal.png)

Наприклад, лійка, повернута до предметного P2P тунеля, поводитиметься так, ніби вона напряму з'єднана з діжкою, і предмети рухатимуться.

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/p2p_hopper_barrel.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Проте дві діжки, що стоять поруч, не передаватимуть предмети одна одній.

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/p2p_barrel_barrel.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Є й інші різновиди, як-от редстоуновий P2P тунель.

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/p2p_redstone.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Типи P2P тунелів і налаштування на тип

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/p2p_tunnels.snbt" />
  <IsometricCamera yaw="180" pitch="90" />
</GameScene>

Типів P2P тунелів багато. Безпосередньо створюється лише ME P2P тунель, решту отримують, клацаючи ПКМ по
P2P тунелях певними предметами:
- ME P2P тунелі вибираються ПКМ будь-яким [кабелем](../items-blocks-machines/cables.md).
- Редстоунові P2P тунелі вибираються ПКМ різними редстоуновими компонентами.
- Предметні P2P тунелі вибираються ПКМ скринею або лійкою.
- Рідинні P2P тунелі вибираються ПКМ відром або пляшкою.
- Енергетичні P2P тунелі вибираються ПКМ майже будь-яким предметом, що містить енергію.
- P2P тунелі для передачі світла вибираються ПКМ смолоскипом або світлокаменем

Деякі типи тунелів мають свої особливості. Наприклад, канали ME P2P тунелів не можуть проходити крізь інші ME P2P тунелі, а
енергетичні P2P тунелі побічно забирають 2,5% FE, що проходить крізь них, збільшуючи власне споживання
[енергії](../ae2-mechanics/energy.md).

## Найпоширеніша форма P2P

Найчастіше ME P2P тунель використовують, щоб ущільнити передачу [каналів](../ae2-mechanics/channels.md).
Замість пучка щільних кабелів для перенесення багатьох каналів можна використати один щільний кабель.

У цьому прикладі 8 входів ME P2P беруть 256 каналів (8*32) з контролера (<ItemLink id="controller" />) головної мережі, а 8 виходів ME P2P
виводять їх деінде. Зверніть увагу: кожен вхід або вихід P2P тунеля займає 1 канал. Тож ми можемо провести багато каналів
через тонкий кабель. А оскільки наші P2P тунелі стоять на окремій [підмережі](../ae2-mechanics/subnetworks.md), для цього ми навіть
не витрачаємо жодного каналу головної мережі! Зверніть увагу й на те, що P2P тунелі можна ставити просто
до контролера, але між ними можна поставити [щільний розумний кабель](../items-blocks-machines/cables.md#smart-cable), щоб легше було бачити канали.

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/assemblies/p2p_compact_channels.snbt" />

  <BoxAnnotation color="#dddddd" min="1.3 1.3 6.3" max="2 2.7 6.7">
        Кварцове волокно передає енергію між головною мережею та P2P підмережею.
  </BoxAnnotation>

  <IsometricCamera yaw="225" pitch="30" />
</GameScene>

Інший приклад (зокрема з [квантовими мостами](quantum_bridge.md)) — ця діаграма в MS Paint, яку мені ліньки
доводити до пуття:

![P2P and quantum bridges](../assets/diagrams/p2p_quantum_network.png)

## Вкладеність

Проте так не вдасться пропустити нескінченну кількість каналів через один кабель. Канал ME P2P тунеля не
проходить крізь інший ME P2P тунель, тож вкладати їх рекурсивно не можна. Подивіться, як зовнішній шар ME P2P тунелів
на червоних кабелях не працює. Зауважте: це стосується лише ME P2P тунелів, інші типи P2P тунелів можуть проходити крізь ME P2P тунель,
як видно з редстоуновими P2P тунелями, що працюють без проблем.

<GameScene zoom="4" background="transparent">
  <ImportStructure src="../assets/assemblies/p2p_nesting.snbt" />
  <IsometricCamera yaw="225" pitch="30" />
</GameScene>

## З'єднання

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/p2p_linking_frequency.snbt" />
  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Кінці з'єднання P2P тунелів можна зв'язати за допомогою картки пам'яті (<ItemLink id="memory_card" />). Частота показується
як сітка кольорів 2x2 на задній стороні тунеля.
- Shift + ПКМ — створити нову частоту зв'язку P2P.
- ПКМ — вставити налаштування, картки покращень або частоту зв'язку.

Тунель, по якому Ви клацнули Shift + ПКМ, стане входом, а тунель, по якому Ви клацнули ПКМ, — виходом. Виходів може бути кілька,
але в ME P2P тунелів канали, що надходять на вхід, ділитимуться між виходами, тож продублювати канали не вийде.

## Рецепт

<RecipeFor id="me_p2p_tunnel" />