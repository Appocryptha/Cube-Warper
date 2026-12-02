---
navigation:
    parent: epp_intro/epp_intro-index.md
    title: ME Precise Export Bus
    icon: expatternprovider:precise_export_bus
categories:
- extended devices
item_ids:
- expatternprovider:precise_export_bus
---

# ME Precise Export Bus

<GameScene zoom="8" background="transparent">
  <ImportStructure src="../structure/cable_precise_export_bus.snbt"></ImportStructure>
</GameScene>

ME Precise Export Bus експортує вказану кількість предметів або рідин. Експорт відбувається лише тоді, коли цільовий контейнер може прийняти весь вивід повністю.

## Режими

### Точний режим (Exact)
Під час кожної операції експортує **РІВНО** налаштовану кількість предметів або рідин. Для експорту великих кількостей встановіть картки прискорення.

### Пакетний режим (Batch)
Під час кожної операції намагається експортувати налаштовану кількість X разів.

## Приклад

![GUI](../pic/pre_bus_gui1.png)

Це налаштування експортує 3 кругляки за операцію. Шина припиняє експорт, коли в мережі стає менше ніж 3 кругляки.

![GUI](../pic/pre_bus_gui2.png)

Шина також припиняє експорт, коли цільовий контейнер не може вмістити весь вивід. У цьому прикладі в скрині є місце лише ще для 2 кругляків, тож експорт не відбувається.
