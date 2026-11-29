---
navigation:
  parent: example-setups/example-setups-index.md
  title: Проста ферма істинного кварцу
  icon: certus_quartz_crystal
  position: 110
---

# Проста ферма істинного кварцу

Як згадано в розділі [Ріст істинного кварцу](../ae2-mechanics/certus-growth.md), автоматичне збирання предмета <ItemLink id="certus_quartz_crystal" />
передбачає використання пристроїв <ItemLink id="annihilation_plane" /> і <ItemLink id="storage_bus" />.
Пристрій <ItemLink id="growth_accelerator" /> значно пришвидшує ріст бруньок істинного кварцу, а потім площини
ламають повністю дорослий блок <ItemLink id="quartz_cluster" />. Їх фільтрують, скориставшись підозріло щасливою особливістю: недозрілі
бруньки істинного кварцу випускають предмет <ItemLink id="certus_quartz_dust" /> замість того, щоб не випускати нічого.

Ця ферма працює повністю автоматично з блоком <ItemLink id="flawless_budding_quartz" />, але з ґанджовитим, надщербленим і пошкодженим
родючим істинним кварцем родючий блок доведеться замінювати вручну. Або автоматично, як описано в [Напівавтоматичній фермі істинного кварцу](semiauto-certus-farm.md)
і [Просунутій фермі істинного кварцу](advanced-certus-farm.md).

<GameScene zoom="6" interactive={true}>
  <ImportStructure src="../assets/assemblies/simple_certus_farm.snbt" />

  <BoxAnnotation color="#dddddd" min="3.7 1 1" max="4 2 2">
        (1) ME Площина руйнування: немає інтерфейсу налаштування, але її можна зачарувати на Удачу.
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="3 1 1" max="3.3 2 2">
        (2) ME шина зберігання №1: фільтр на Кристал істинного кварцу.
        <ItemImage id="certus_quartz_crystal" scale="2" />
  </BoxAnnotation>

  <BoxAnnotation color="#dddddd" min="3 1 .7" max="2 2 1">
        (3) ME шина зберігання №2: фільтр на Кристал істинного кварцу. Пріоритет вищий, ніж у основного сховища.
        <ItemImage id="certus_quartz_crystal" scale="2" />
  </BoxAnnotation>

<DiamondAnnotation pos="1 0.5 0.5" color="#00ff00">
        До основної мережі
    </DiamondAnnotation>

  <IsometricCamera yaw="195" pitch="30" />
</GameScene>

## Налаштування

* Перший пристрій <ItemLink id="annihilation_plane" /> (1) не має інтерфейсу й не налаштовується, але його можна зачарувати на удачу.
* Перший пристрій <ItemLink id="storage_bus" /> (2) відфільтрований на предмет <ItemLink id="certus_quartz_crystal" />.
* Другий пристрій <ItemLink id="storage_bus" /> (3) відфільтрований на предмет <ItemLink id="certus_quartz_crystal" />, і його
  [пріоритет](../ae2-mechanics/import-export-storage.md#storage-priority) вищий, ніж у основного сховища.

## Як це працює

1. Пристрій <ItemLink id="annihilation_plane" /> намагається зламати те, що перед ним, але може зламати лише блок <ItemLink id="quartz_cluster" />,
   адже єдине сховище в підмережі — це пристрій <ItemLink id="storage_bus" />, відфільтрований на предмет <ItemLink id="certus_quartz_crystal" />.
4. Перший пристрій <ItemLink id="storage_bus" /> складає кристали істинного кварцу в діжку.
5. Другий пристрій <ItemLink id="storage_bus" /> дає основній мережі доступ до всіх кристалів істинного кварцу в діжці. Йому задано
   високий [пріоритет](../ae2-mechanics/import-export-storage.md#storage-priority), щоб кристали істинного кварцу в першу чергу
   поверталися в діжку, а не до основного сховища.
