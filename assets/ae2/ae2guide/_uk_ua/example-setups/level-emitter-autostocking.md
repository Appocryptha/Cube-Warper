---
navigation:
  parent: example-setups/example-setups-index.md
  title: Автозапасання через випромінювач рівня
  icon: level_emitter
---

# Автозапасання через випромінювач рівня

Можливо, Ви запитаєте: «Як підтримувати певний запас предмета, створюючи більше за потреби?»

Одне з рішень — <ItemLink id="export_bus" />, <ItemLink id="level_emitter" /> і <ItemLink id="crafting_card" />, щоб автоматично замовляти нові предмети
в [автоматичному створенні](../ae2-mechanics/autocrafting.md) Вашої мережі. Цей механізм призначений для підтримки великого запасу одного предмета.

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/level_emitter_autostocking.snbt" />

  <BoxAnnotation color="#dddddd" min="1 1 0" max="2 1.3 1">
        (1) Шина експорту: фільтр — потрібний предмет. Має Картку редстоуну та Картку створення. «Режим редстоуну» встановлено на
        «Активується сигналом», «Поведінка створення» — на «Не використовувати складені предмети».
        <Row><ItemImage id="redstone_card" scale="2" /> <ItemImage id="crafting_card" scale="2" /></Row>
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="0.7 1 0" max="1 2 1">
        (2) Випромінювач рівня: налаштований на потрібний предмет і кількість, встановлено «Випромінювати сигнал, коли рівні нижче ліміту».
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="1 0 0" max="2 1 1">
        (3) Інтерфейс: типове налаштування.
  </BoxAnnotation>

<DiamondAnnotation pos="4 0.5 0.5" color="#00ff00">
        До основної мережі
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Налаштування

* <ItemLink id="export_bus" /> (1) відфільтрована на потрібний предмет. Вона має картки: <ItemLink id="redstone_card" /> і <ItemLink id="crafting_card" />.
  «Режим редстоуну» встановлено на «Активується сигналом», «Поведінка створення» — на «Не використовувати складені предмети».
* <ItemLink id="level_emitter" /> (2) налаштований на потрібний предмет і кількість, встановлено «Випромінювати сигнал, коли рівні нижче ліміту».
* <ItemLink id="interface" /> (3) має типове налаштування.

## Як це працює

1. Якщо кількість потрібного предмета у [сховищі мережі](../ae2-mechanics/import-export-storage.md) менша за кількість, задану в
   <ItemLink id="level_emitter" />, він випромінює редстоун-сигнал.
2. Отримавши редстоун-сигнал (а завдяки картці створення (<ItemLink id="crafting_card" />) і налаштуванню не використовувати наявні предмети),
   <ItemLink id="export_bus" /> замовляє в [автоматичному створенні](../ae2-mechanics/autocrafting.md) мережі
   більше потрібного предмета, а потім експортує його.
3. Коли в <ItemLink id="interface" /> заштовхують предмет (а в його внутрішньому інвентарі нічого не налаштовано зберігати), він передає цей предмет у сховище мережі.
