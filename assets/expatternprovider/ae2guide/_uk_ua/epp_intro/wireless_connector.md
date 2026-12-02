---
navigation:
    parent: epp_intro/epp_intro-index.md
    title: ME Wireless Connector
    icon: expatternprovider:wireless_connect
categories:
- extended devices
item_ids:
- expatternprovider:wireless_connect
- expatternprovider:wireless_tool
---

# ME Wireless Connector

<Row gap="20">
<BlockImage id="expatternprovider:wireless_connect" scale="6"></BlockImage>
<ItemImage id="expatternprovider:wireless_tool" scale="6"></ItemImage>
</Row>

ME Wireless Connector може зв'язувати дві мережі, як <ItemLink id="ae2:quantum_link" />, але має обмежену дальність і
не працює між вимірами. ME Wireless Connector підтримує лише з'єднання «один до одного». Якщо потрібні з'єднання «багато до багатьох», скористайтеся пристроєм <ItemLink id="expatternprovider:wireless_hub" />.

## З'єднання Wireless Connector

Клацніть ME Wireless Setup Kit по двох Wireless Connector, які потрібно зв'язати, щоб з'єднати їх між собою.

Клацніть із Shift, щоб скинути поточні налаштування ME Wireless Setup Kit.

Коли з'єднання встановлено успішно, текстура ME Wireless Connector змінюється.

Незв'язані ME Wireless Connector

<GameScene zoom="5" background="transparent">
  <ImportStructure src="../structure/wireless_connector_off.snbt"></ImportStructure>
</GameScene>

Зв'язані ME Wireless Connector

<GameScene zoom="5" background="transparent">
  <ImportStructure src="../structure/wireless_connector_on.snbt"></ImportStructure>
</GameScene>

## Колір

Wireless Connector можна фарбувати, як кабелі, і вони з'єднуються лише з кабелями/конекторами того самого кольору.

Щоб пофарбувати конектор, потрібен предмет <ItemLink id="ae2:color_applicator" />.

Тож Ваші Wireless Connector можна налаштувати ось так:

<GameScene zoom="3" background="transparent" interactive={true}>
  <ImportStructure src="../structure/wireless_connector_setup.snbt"></ImportStructure>
</GameScene>

## Споживання енергії

ME Wireless Connector споживають більше енергії, чим далі вони одне від одного. Залежність вартості від відстані нелінійна, тож
витрати енергії можуть бути дуже високими, якщо вони надто далеко одне від одного.

Щоб зекономити енергію, можна використати предмет <ItemLink id="ae2:energy_card" />. Кожна картка зменшує витрати енергії на 10%.

