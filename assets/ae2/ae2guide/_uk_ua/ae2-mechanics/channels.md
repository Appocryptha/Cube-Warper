---
navigation:
  parent: ae2-mechanics/ae2-mechanics-index.md
  title: Канали
  icon: controller
---

# Канали

[ME-мережі](me-network-connections.md) в Applied Energistics 2 потребують
каналів, щоб підтримувати [пристрої](../ae2-mechanics/devices.md), які використовують мережеве сховище або інші мережеві
послуги. Уявіть канали як USB-кабелі до всіх Ваших пристроїв. Комп'ютер має лише певну кількість USB-портів і може підтримувати
лише певну кількість підключених пристроїв. Більшість машин, пристроїв на повний блок і стандартних кабелів можуть пропускати
не більше 8 каналів. Пристрої на повний блок і стандартні кабелі можна уявити як пучок із 8 «канальних дротів». Проте [щільні кабелі](../items-blocks-machines/cables.md#dense-cable) підтримують
до 32 каналів. Єдині інші пристрої, здатні передавати 32, — це <ItemLink id="me_p2p_tunnel" />
і [квантовий міст](../items-blocks-machines/quantum_bridge.md). Щоразу, коли пристрій займає канал, уявіть, що з пучка висмикують USB-«дріт»,
а отже, цей «дріт» уже недоступний далі по лінії.

<GameScene zoom="7" interactive={true}>
  <ImportStructure src="../assets/assemblies/channel_demonstration_1.snbt" />

  <LineAnnotation color="#33ff33" from="1 .4 .7" to="2.4 .4 .7" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="1 .6 .7" to="2.4 .6 .7" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="1 .4 .6" to="2.6 .4 .6" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="1 .6 .6" to="2.6 .6 .6" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="1 .6 .6" to="2.6 .6 .6" alwaysOnTop={true}/>

  <LineAnnotation color="#33ff33" from="2.4 .6 .7" to="2.4 .6 1.5" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="2.4 .4 .7" to="2.4 .4 1.5" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="2.6 .6 .6" to="2.6 .6 1.5" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="2.6 .4 .6" to="2.6 .4 1.5" alwaysOnTop={true}/>

  <LineAnnotation color="#33ff33" from="2.1 .6 1.5" to="2.4 .6 1.5" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="2.6 .4 1.5" to="2.9 .4 1.5" alwaysOnTop={true}/>

  <LineAnnotation color="#33ff33" from="2.6 .6 1.5" to="2.6 .9 1.5" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="2.4 .1 1.5" to="2.4 .4 1.5" alwaysOnTop={true}/>

  <LineAnnotation color="#33ff33" from="1 .6 .4" to="3.5 .6 .4" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="1 .4 .4" to="3.5 .4 .4" alwaysOnTop={true}/>

  <LineAnnotation color="#33ff33" from="3.5 .6 .4" to="3.5 .9 .4" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="3.5 .1 .4" to="3.5 .4 .4" alwaysOnTop={true}/>

  <LineAnnotation color="#33ff33" from="1 .6 .3" to="1.5 .6 .3" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="1 .4 .3" to="1.5 .4 .3" alwaysOnTop={true}/>

  <LineAnnotation color="#33ff33" from="1.5 .6 .3" to="1.5 .9 .3" alwaysOnTop={true}/>
  <LineAnnotation color="#33ff33" from="1.5 .1 .3" to="1.5 .4 .3" alwaysOnTop={true}/>

  <LineAnnotation color="#ff3333" from="3.5 .5 .5" to="5.5 .5 .5" alwaysOnTop={true}>
  Усі 8 каналів у кабелі зайняті, тож привід не отримує жодного.  
  </LineAnnotation>

  <LineAnnotation color="#993333" from="1 .5 .5" to="1.25 .5 .5" alwaysOnTop={true}/>
  <LineAnnotation color="#993333" from="1.5 .5 .5" to="1.75 .5 .5" alwaysOnTop={true}/>
  <LineAnnotation color="#993333" from="2 .5 .5" to="2.25 .5 .5" alwaysOnTop={true}/>
  <LineAnnotation color="#993333" from="2.5 .5 .5" to="2.75 .5 .5" alwaysOnTop={true}/>
  <LineAnnotation color="#993333" from="3 .5 .5" to="3.25 .5 .5" alwaysOnTop={true}/>

  <DiamondAnnotation pos="3.6 0.5 0.5" color="#ff0000">
        Усі 8 каналів у кабелі зайняті, тож привід не отримує жодного.
    </DiamondAnnotation>

  <IsometricCamera yaw="15" pitch="30" />
</GameScene>

Найпростіше побачити, як канали використовуються і прокладаються через Вашу мережу, допоможуть [розумні кабелі](../items-blocks-machines/cables.md): вони показують на собі шляхи та використання каналів.

Канали споживають 1⁄128 ae/т за кожен вузол, який вони проходять, тож
якщо додати контролер (<ItemLink id="controller" />) до
мережі з 8 пристроями та понад 96 вузлами, енергоспоживання може навіть
зменшитися, бо зміниться розподіл каналів.

Зверніть увагу: **КАНАЛИ НЕ МАЮТЬ НІЧОГО СПІЛЬНОГО З КОЛЬОРОМ КАБЕЛІВ**, колір лише не дає кабелям з'єднуватися.

## Маршрутизація каналів

Коли використовується <ItemLink id="controller" />,
канали прокладаються у 3 етапи. Спочатку вони йдуть найкоротшим шляхом через сусідні машини до найближчого [звичайного кабелю](../items-blocks-machines/cables.md)
(скляного, покритого або розумного). Потім найкоротшим шляхом через цей звичайний кабель до найближчого [щільного кабелю](../items-blocks-machines/cables.md)
(щільного або щільного розумного). Далі найкоротшим шляхом через цей щільний кабель до контролера (<ItemLink id="controller" />).
Якщо найкоротший шлях уже заповнений, деякі [пристрої](devices.md) можуть не отримати потрібних каналів. Використовуйте
кольорові кабелі, анкери для кабелю та тунелі, щоб канали йшли потрібним Вам шляхом.

Наприклад, тут деякі приводи не отримують каналів: хоча місткості кабелів вистачає,
канали прагнуть іти найкоротшим шляхом, через що одні кабелі перевантажені, а інші лишаються порожніми.

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/assemblies/channel_path_length_issue.snbt" />

  <LineAnnotation color="#33ff33" from="3 .5 1.4" to="0.4 0.5 1.4" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#33ff33" from="0.4 .5 1.4" to="0.4 0.5 3.6" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#33ff33" from="0.4 0.5 3.6" to="1.4 0.5 3.6" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#33ff33" from="1.4 0.5 3.6" to="1.4 0.5 5" alwaysOnTop={true} thickness="0.05"/>

  <LineAnnotation color="#33ff33" from="3 0.5 3.6" to="1.6 0.5 3.6" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#33ff33" from="1.6 0.5 3.6" to="1.6 0.5 5" alwaysOnTop={true} thickness="0.05"/>

  <LineAnnotation color="#ff3333" from="3 .5 1.6" to="0.6 .5 1.6" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#ff3333" from="0.6 .5 1.6" to="0.6 .5 3.4" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#ff3333" from="0.6 .5 3.4" to="1.4 .5 3.4" alwaysOnTop={true} thickness="0.05"/>

  <LineAnnotation color="#ff3333" from="3 .5 3.4" to="1.6 .5 3.4" alwaysOnTop={true} thickness="0.05"/>

  <BoxAnnotation color="#dddddd" min="1.2 0.2 3.2" max="1.8 0.8 3.8" alwaysOnTop={true} thickness="0.05">
        Тут намагаються пройти понад 8 каналів, тож частину відрізано.
  </BoxAnnotation>

  <IsometricCamera yaw="90" pitch="90" />

</GameScene>

Це можна виправити, ретельніше обмеживши шляхи, якими можуть іти канали. Мережі мають бути деревоподібними (або кущоподібними).
Петель і неоднозначних шляхів каналів слід якомога уникати.

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/assemblies/channel_path_length_issue_fix.snbt" />

  <LineAnnotation color="#33ff33" from="3 .5 1.4" to="0.4 0.5 1.4" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#33ff33" from="0.4 .5 1.4" to="0.4 0.5 5.6" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#33ff33" from="0.4 0.5 5.6" to="1 0.5 5.6" alwaysOnTop={true} thickness="0.05"/>

  <LineAnnotation color="#33ff33" from="3 0.5 3.6" to="1.6 0.5 3.6" alwaysOnTop={true} thickness="0.05"/>
  <LineAnnotation color="#33ff33" from="1.6 0.5 3.6" to="1.6 0.5 5" alwaysOnTop={true} thickness="0.05"/>

  <IsometricCamera yaw="90" pitch="90" />

</GameScene>

## Автономні мережі

Мережа без контролера (<ItemLink id="controller" />)
вважається автономною (Ad-Hoc) і підтримує до 8 пристроїв, що використовують канали.
Коли пристроїв стає більше 8, ті з них, що використовують канали, вимикаються:
можна або прибрати пристрої, або додати контролер (<ItemLink id="controller" />).

На відміну від мереж із контролером, [розумні кабелі](../items-blocks-machines/cables.md) в автономних мережах показують кількість
каналів, використаних у всій мережі, а не кількість каналів, що проходять саме через цей кабель.

В автономних мережах кожен пристрій займає 1 канал у всій мережі, і це дуже відрізняється від того, як <ItemLink id="controller" /> розподіляє канали за
найкоротшим маршрутом.

## Проєктування

Як сказано вище в розділі про [маршрутизацію каналів](channels.md#channel-routing), мережу найкраще проєктувати деревоподібною: щільні кабелі розходяться від контролера, звичайні кабелі
розгалужуються від щільних, а [пристрої](../ae2-mechanics/devices.md) сидять на звичайних кабелях групами по 8 або менше.

Ось приклад того, як робити не варто.

Простежимо шляхи каналів.

1. Одразу праворуч від контролера ми впираємося у вузьке місце на 8 каналів, бо привід діє як звичайний кабель.
Але оскільки тут немає розумного кабелю, ми не бачимо, скільки каналів зайнято. Лишається 8 каналів.
2. Привід займає канал.
Лишається 7 каналів.
3. 2 канали йдуть угору до терміналів.
Лишається 5 каналів.
4. Далі праворуч інтерфейс займає ще один канал.
Лишається 4 канали.
5. 1 канал іде вгору до постачальника шаблонів.
Лишається 3 канали.
6. Далі праворуч 1 канал іде вгору до шини імпорту.
Лишається 2 канали.
7. Група постачальників шаблонів, що живлять збирачі, отримує лише 2 канали, тож 2 постачальники не отримують каналів.

Зрештою, помилка в тому, що канали заблоковано вузьким місцем і не продумано, як вони розподілятимуться.

<GameScene zoom="4" interactive={true}>
  <ImportStructure src="../assets/assemblies/bad_network_structure.snbt" />

<LineAnnotation color="#33ff33" from="6.5 .5 1.5" to="6 .5 1.5" alwaysOnTop={true} thickness="0.4">
  32 канали
</LineAnnotation>

<LineAnnotation color="#33ff33" from="6 .5 1.5" to="5.5 .5 1.5" alwaysOnTop={true} thickness="0.2">
  8 каналів
</LineAnnotation>

<LineAnnotation color="#33ff33" from="5.5 .5 1.5" to="5.5 1.5 1.5" alwaysOnTop={true} thickness="0.1">
  2 канали
</LineAnnotation>

<LineAnnotation color="#33ff33" from="5.5 .5 1.5" to="5.5 .3 1.5" alwaysOnTop={true} thickness="0.071">
  1 канал
</LineAnnotation>

<LineAnnotation color="#33ff33" from="5.5 1.5 1.5" to="5.5 2.5 1.5" alwaysOnTop={true} thickness="0.071">
  1 канал
</LineAnnotation>

<LineAnnotation color="#33ff33" from="5.5 2.5 1.5" to="5.5 2.5 1.1" alwaysOnTop={true} thickness="0.071">
  1 канал
</LineAnnotation>

<LineAnnotation color="#33ff33" from="5.5 .5 1.5" to="4.5 .5 1.5" alwaysOnTop={true} thickness="0.158">
  5 каналів
</LineAnnotation>

<LineAnnotation color="#33ff33" from="4.5 .5 1.5" to="4.5 .3 1.5" alwaysOnTop={true} thickness="0.071">
  1 канал
</LineAnnotation>

<LineAnnotation color="#33ff33" from="4.5 .5 1.5" to="4.5 1.5 1.5" alwaysOnTop={true} thickness="0.071">
  1 канал
</LineAnnotation>

<LineAnnotation color="#33ff33" from="4.5 .5 1.5" to="3.5 .5 1.5" alwaysOnTop={true} thickness="0.122">
  3 канали
</LineAnnotation>

<LineAnnotation color="#33ff33" from="3.5 .5 1.5" to="3.5 2.5 1.5" alwaysOnTop={true} thickness="0.071">
  1 канал
</LineAnnotation>

<LineAnnotation color="#33ff33" from="3.5 2.5 1.5" to="3.7 2.5 1.5" alwaysOnTop={true} thickness="0.071">
  1 канал
</LineAnnotation>

<LineAnnotation color="#33ff33" from="3.5 .5 1.5" to="1.5 .5 1.5" alwaysOnTop={true} thickness="0.1">
  2 канали
</LineAnnotation>

<LineAnnotation color="#33ff33" from="1.5 0.5 1.5" to="1.5 0.3 1.5" alwaysOnTop={true} thickness="0.071">
  1 канал
</LineAnnotation>

<LineAnnotation color="#33ff33" from="1.5 0.5 1.5" to="0.5 0.5 1.5" alwaysOnTop={true} thickness="0.071">
  1 канал
</LineAnnotation>

<LineAnnotation color="#33ff33" from="0.5 0.5 1.5" to="0.5 0.5 0.5" alwaysOnTop={true} thickness="0.071">
  1 канал
</LineAnnotation>

<LineAnnotation color="#ff3333" from="0.5 1.5 1.5" to="0.5 1.3 1.5" alwaysOnTop={true} thickness="0.071">
  немає каналів
</LineAnnotation>

<LineAnnotation color="#ff3333" from="1.5 1.5 0.5" to="1.5 1.3 0.5" alwaysOnTop={true} thickness="0.071">
  немає каналів
</LineAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

---

Ось приклад хорошої структури.

<GameScene zoom="2.5" interactive={true}>
  <ImportStructure src="../assets/assemblies/treelike_network_structure.snbt" />

    <BoxAnnotation color="#dddddd" min="6.9 0 4.9" max="9.1 4 7.1" thickness="0.05">
        Зверніть увагу: постачальники шаблонів розділені на окремі групи по 8.
    </BoxAnnotation>

    <BoxAnnotation color="#dddddd" min="5 4 4" max="8 5 5" thickness="0.05">
        Якщо сходяться два звичайні кабелі, повні каналів, потрібен щільний кабель.
    </BoxAnnotation>

    <BoxAnnotation color="#dddddd" min="5 0 13" max="8 1 14" thickness="0.05">
        Кабелі різних кольорів використано, щоб сусідні кабелі не з'єднувалися.
    </BoxAnnotation>


  <IsometricCamera yaw="315" pitch="30" />
</GameScene>

## Режими каналів

AE2 10.0.0 для Minecraft 1.18 додає нові налаштування, що змінюють поведінку каналів AE2 у Вашому світі.
У загальному розділі конфігурації з'явився новий параметр (`channels`), а також нова ігрова
команда для операторів, яка змінює режим і конфігурацію просто з гри. Команда `/ae2 channelmode <mode>`
змінює режим, а `/ae2 channelmode` показує поточний. Коли режим змінюють у грі, усі наявні мережі
перезавантажуються й одразу переходять на новий режим.

Це відроджує й покращує параметр, який існував у Minecraft 1.12, та пропонує кращі варіанти для
гравців, які хочуть трохи спокійнішого геймплею, але не хочуть повністю прибирати цю механіку.

У таблиці нижче наведено режими, доступні і у файлі конфігурації, і в команді.

| Параметр   | Опис                                                                                                                                                                                                                                      |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `default`  | Стандартний режим із місткістю каналів кабелів і автономних мереж, як описано на всьому цьому сайті                                                                                                                                       |
| `x2`       | Усі місткості каналів подвоєно (16 на звичайному кабелі, 64 на щільному, автономні мережі підтримують 16 каналів)                                                                                                                         |
| `x3`       | Усі місткості каналів потроєно (24 на звичайному кабелі, 92 на щільному, автономні мережі підтримують 24 канали)                                                                                                                          |
| `x4`       | Усі місткості каналів учетверено (32 на звичайному кабелі, 128 на щільному, автономні мережі підтримують 32 канали)                                                                                                                       |
| `infinite` | Усі обмеження каналів знято. Контролери все одно *значно* зменшують енергоспоживання мереж. Розумні кабелі лише перемикаються між повністю вимкненим (канали не передаються) і повністю ввімкненим (передається 1 або більше каналів) станом. |
