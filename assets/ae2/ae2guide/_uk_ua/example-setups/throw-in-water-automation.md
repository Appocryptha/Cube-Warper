---
navigation:
  parent: example-setups/example-setups-index.md
  title: Автоматизація рецептів із киданням у воду
  icon: fluix_crystal
---

# Автоматизація рецептів із киданням у воду

Зауважте: оскільки тут використовується пристрій <ItemLink id="pattern_provider" />, схему призначено для вбудовування у Ваш механізм [автоматичного створення](../ae2-mechanics/autocrafting.md).

Деякі рецепти вимагають кидати предмети у воду (хоча схожий механізм можна використати, щоб кидати предмети й в інші місця).
Це можна автоматизувати за допомогою пристроїв <ItemLink id="formation_plane" /> та <ItemLink id="annihilation_plane" /> і трохи допоміжної
інфраструктури (по суті, це 2 змінені [«трубні» підмережі](pipe-subnet.md)).

Цей механізм призначено для використання разом з [автоматизацією зарядного пристрою](charger-automation.md), щоб постачати предмет <ItemLink id="charged_certus_quartz_crystal" />.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/throw_in_water.snbt" />

<BoxAnnotation color="#dddddd" min="2 0 1" max="3 1 2">
        (1) ME Постачальник шаблонів: у налаштуваннях за замовчуванням, з відповідними шаблонами обробки.

        ![Fluix Pattern](../assets/diagrams/fluix_pattern_small.png) ![Flawed Budding Pattern](../assets/diagrams/flawed_budding_pattern_small.png)
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1.7 0 1" max="2 1 2">
        (2) ME Інтерфейс: у налаштуваннях за замовчуванням.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 .7 1" max="2 1 2">
        (3) ME Площина формування: налаштована скидати вхідні предмети.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 2 1" max="2 2.3 2">
        (4) ME Площина руйнування: немає інтерфейсу налаштування.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="2 1 1" max="3 1.3 2">
        (5) ME шина зберігання: фільтр на результати шаблонів
        <Row><ItemImage id="fluix_crystal" scale="2" /><BlockImage id="flawless_budding_quartz" scale="2" /></Row>
  </BoxAnnotation>

<DiamondAnnotation pos="3.9 0.5 1.5" color="#00ff00">
        До основної мережі та автоматизації зарядного пристрою
        <GameScene zoom="3" background="transparent">
          <ImportStructure src="../assets/assemblies/charger_automation.snbt" />
          <IsometricCamera yaw="195" pitch="30" />
        </GameScene>
    </DiamondAnnotation>

  <IsometricCamera yaw="180" pitch="0" />
</GameScene>

## Налаштування та шаблони

* Пристрій <ItemLink id="pattern_provider" /> (1) стоїть у налаштуваннях за замовчуванням, з відповідними предметами <ItemLink id="processing_pattern" />
  * Для предмета <ItemLink id="fluix_crystal" /> стандартний рецепт із JEI/REI підходить:

    ![Fluix Pattern](../assets/diagrams/fluix_pattern.png)

  * Предмет <ItemLink id="flawed_budding_quartz" />, імовірно, найкраще створювати безпосередньо з блока <ItemLink id="quartz_block" />,
    що усуває проблеми, коли вхід одного рецепта є виходом іншого й шина зберігання не може фільтрувати:

    ![Flawed Budding Pattern](../assets/diagrams/flawed_budding_pattern.png)

* Пристрій <ItemLink id="interface" /> (2) стоїть у налаштуваннях за замовчуванням.
* Пристрій <ItemLink id="formation_plane" /> (3) налаштований скидати вхідні предмети.
* Пристрій <ItemLink id="annihilation_plane" /> (4) не має інтерфейсу й не налаштовується.
* Пристрій <ItemLink id="storage_bus" /> (5) відфільтрований на результати шаблонів.

## Як це працює

1.  Пристрій <ItemLink id="pattern_provider" /> штовхає інгредієнти в сусідній пристрій <ItemLink id="interface" /> у зеленій підмережі
2.  Інтерфейс (налаштований за замовчуванням нічого не зберігати) намагається штовхнути свій вміст у [мережеве сховище](../ae2-mechanics/import-export-storage.md)
3.  Єдине сховище в зеленій підмережі — пристрій <ItemLink id="formation_plane" />, який скидає отримані предмети у воду
4.  Пристрій <ItemLink id="annihilation_plane" /> в помаранчевій підмережі намагається підібрати щойно скинуті предмети, але не може, бо
    пристрій <ItemLink id="storage_bus" /> на постачальнику шаблонів (єдине сховище в помаранчевій підмережі) налаштований приймати лише результати можливих створень
5.  Предмети зазнають перетворення у світі.
6.  Тепер площина руйнування може підібрати предмети перед собою, бо шині зберігання дозволено їх зберігати.
7.  Шина зберігання складає отримані предмети в постачальник шаблонів, повертаючи їх у мережу.
