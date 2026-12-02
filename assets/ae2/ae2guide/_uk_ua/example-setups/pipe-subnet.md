---
navigation:
  parent: example-setups/example-setups-index.md
  title: Підмережа-«труба» для предметів і рідин
  icon: storage_bus
---

# Підмережа-«труба» для предметів і рідин

Простий спосіб імітувати предметну та/або рідинну трубу за допомогою [пристроїв](../ae2-mechanics/devices.md) AE2, корисний для, ну, всього, для чого Ви використовували б предметну чи рідинну трубу.
Зокрема, для повернення результату створення в <ItemLink id="pattern_provider" />.

Зазвичай є два різні способи цього досягти:

## Шина імпорту -> Шина зберігання

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/import_storage_pipe.snbt" />

<BoxAnnotation color="#dddddd" min="3.7 0 0" max="4 1 1">
        (1) Шина імпорту: можна фільтрувати.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 0 0" max="1.3 1 1">
        (2) Шина зберігання: можна фільтрувати. Вона (та інші шини зберігання, які мають бути пунктом призначення)
        має бути єдиним сховищем у мережі.
  </BoxAnnotation>

<DiamondAnnotation pos="4.5 0.5 0.5" color="#00ff00">
        Джерело
    </DiamondAnnotation>

<DiamondAnnotation pos="0.5 0.5 0.5" color="#00ff00">
        Призначення
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

<ItemLink id="import_bus" /> (1) на інвентарі-джерелі імпортує предмети або рідину й намагається зберегти їх у [сховищі мережі](../ae2-mechanics/import-export-storage.md).
Оскільки єдине сховище в мережі — це <ItemLink id="storage_bus" /> (2) (саме тому це підмережа, а не частина Вашої основної мережі), предмети або рідина
потрапляють в інвентар призначення, тобто переносяться. Енергію подає <ItemLink id="quartz_fiber" />.
І шину імпорту, і шину зберігання можна фільтрувати, але без фільтрів механізм переноситиме все, до чого має доступ.
Цей механізм також працює з кількома шинами імпорту та кількома шинами зберігання.

## Шина зберігання -> Шина експорту

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/storage_export_pipe.snbt" />

<BoxAnnotation color="#dddddd" min="3.7 0 0" max="4 1 1">
        (1) Шина зберігання: можна фільтрувати. Вона (та інші шини зберігання, які мають бути джерелом)
        має бути єдиним сховищем у мережі.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 0 0" max="1.3 1 1">
        (2) Шина експорту: має бути відфільтрована.
  </BoxAnnotation>

<DiamondAnnotation pos="4.5 0.5 0.5" color="#00ff00">
        Джерело
    </DiamondAnnotation>

<DiamondAnnotation pos="0.5 0.5 0.5" color="#00ff00">
        Призначення
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

<ItemLink id="export_bus" /> на інвентарі призначення намагається витягти предмети зі свого фільтра зі [сховища мережі](../ae2-mechanics/import-export-storage.md).
Оскільки єдине сховище в мережі — це <ItemLink id="storage_bus" /> (саме тому це підмережа, а не частина Вашої основної мережі), предмети або рідина
витягуються з інвентаря-джерела, тобто переносяться. Енергію подає <ItemLink id="quartz_fiber" />.
Оскільки шини експорту працюють лише з фільтром, цей механізм діє, тільки якщо шину експорту відфільтровано.
Цей механізм також працює з кількома шинами зберігання та кількома шинами експорту.

## Механізм, який не працює (Шина імпорту -> Шина експорту)

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/import_export_pipe.snbt" />

<BoxAnnotation color="#dd3333" min="3.7 0 0" max="4 1 1">
        Шина імпорту: оскільки в мережі немає сховища, їй нікуди імпортувати.
  </BoxAnnotation>

<BoxAnnotation color="#dd3333" min="1 0 0" max="1.3 1 1">
        (2) Шина експорту: оскільки в мережі немає сховища, їй нічого експортувати.
  </BoxAnnotation>

<DiamondAnnotation pos="4.5 0.5 0.5" color="#ff0000">
        Джерело
    </DiamondAnnotation>

<DiamondAnnotation pos="0.5 0.5 0.5" color="#ff0000">
        Призначення
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

Механізм лише з шиною імпорту та шиною експорту не працюватиме. Шина імпорту намагатиметься забрати предмети або рідину з інвентаря-джерела
й зберегти їх у сховищі мережі. Шина експорту намагатиметься забрати їх зі сховища мережі й покласти
в інвентар призначення. Однак оскільки в цій мережі **немає сховища**, шина імпорту не може імпортувати,
а шина експорту — експортувати, тож нічого не відбувається.

## Введення та виведення через 1 грань

Скажімо, є машина, яка може приймати інгредієнти й віддавати результат через 1 грань (як-от <ItemLink id="charger" />).
Можна і заштовхувати інгредієнти, і забирати результат, поєднавши обидва способи підмережі-«труби»:

<GameScene zoom="6" background="transparent">
  <ImportStructure src="../assets/assemblies/import_storage_export_pipe.snbt" />

<BoxAnnotation color="#dddddd" min="4 1 1" max="5 1.3 2">
        (1) Шина імпорту: можна фільтрувати.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="2 1 1" max="3 1.3 2">
        (2) Шина зберігання: можна фільтрувати. Вона (та інші шини зберігання, через які Ви хочете заштовхувати й витягувати предмети)
        має бути єдиним сховищем у мережі.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="2 0 1" max="3 1 2">
        (3) Те, куди Ви хочете заштовхувати й звідки витягувати: у цьому випадку — Зарядний пристрій.
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 1 1" max="1 1.3 2">
        (4) Шина експорту: має бути відфільтрована.
  </BoxAnnotation>

<DiamondAnnotation pos="4.5 0.5 1.5" color="#00ff00">
        Джерело
    </DiamondAnnotation>

<DiamondAnnotation pos="0.5 0.5 1.5" color="#00ff00">
        Призначення
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Інтерфейси

Виявляється, що, крім шин імпорту та експорту, є й інші [пристрої](../ae2-mechanics/devices.md), які заштовхують предмети в [сховище мережі](../ae2-mechanics/import-export-storage.md)
і витягують їх звідти!
Тут нас цікавить <ItemLink id="interface" />. Якщо в нього вставити предмет, який інтерфейс не налаштований запасати, він
передасть його у сховище мережі, і цим можна скористатися подібно до «труби» шина імпорту -> шина зберігання. Якщо ж налаштувати інтерфейс на
запасання якогось предмета, він забиратиме його зі сховища мережі, подібно до «труби» шина зберігання -> шина експорту. Інтерфейс можна налаштувати
запасати одні предмети й не запасати інші, що дає змогу віддалено заштовхувати й витягувати предмети через шини зберігання, якщо Вам з якоїсь причини цього захочеться.

<GameScene zoom="6" background="transparent">
<ImportStructure src="../assets/assemblies/interface_pipes.snbt" />

<BoxAnnotation color="#dddddd" min="3.7 0 0" max="4 1 1">
        Інтерфейс
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 0 0" max="1.3 1 1">
        Шина зберігання
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="3.7 0 2" max="4 1 3">
        Шина зберігання
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 1 2" max="1 1.3 3">
        Шина зберігання
  </BoxAnnotation>

<IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Один до багатьох і багато до одного (і багато до багатьох)

Звісно, Вам не обов'язково використовувати лише один пристрій: <ItemLink id="import_bus" />, <ItemLink id="export_bus" /> чи <ItemLink id="storage_bus" />.

<GameScene zoom="3" background="transparent">
<ImportStructure src="../assets/assemblies/many_to_many_pipe.snbt" />

<IsometricCamera yaw="185" pitch="30" />
</GameScene>

## Подача в кілька місць

З усього цього можна вивести спосіб надсилати інгредієнти з однієї грані пристрою <ItemLink id="pattern_provider" /> у багато різних
місць, як-от масив машин або кілька граней однієї машини.

Нам не підходить «труба» імпорт -> сховище чи сховище -> експорт, бо <ItemLink id="pattern_provider" /> насправді
ніколи не містить інгредієнтів. Натомість постачальники *заштовхують* інгредієнти у сусідні інвентарі, тож нам потрібен
сусідній інвентар, який також може імпортувати предмети.

Це схоже на... <ItemLink id="interface" />!
Переконайтеся, що постачальник перебуває в напрямленому або плоскому режимі чи що інтерфейс перебуває в плоскому режимі (або обидва), щоб вони не утворювали
мережевого з'єднання.

<GameScene zoom="6" background="transparent">
<ImportStructure src="../assets/assemblies/provider_interface_storage.snbt" />

<BoxAnnotation color="#dddddd" min="2.7 0 1" max="3 1 2">
        Інтерфейс (має бути плоским, а не повним блоком)
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="1 0 0" max="1.3 1 4">
        Шини зберігання
  </BoxAnnotation>

<BoxAnnotation color="#dddddd" min="0 0 0" max="1 1 4">
        Місця, куди Ви хочете подавати шаблони (кілька машин або кілька граней однієї машини)
  </BoxAnnotation>

<IsometricCamera yaw="185" pitch="30" />
</GameScene>
