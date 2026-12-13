# DNS (Domain Name System)

## Основное
- Уровень: прикладной
- Транспорт: обычно UDP (в симуляторе — пакеты 1–2)
- Задача: превратить доменное имя в IP-адрес

## Пример из симулятора
- Запрос: `Standard query A www.example.com` (75 байт)
- Ответ: `Standard query response A 203.0.113.10` (91 байт)

## Связи
- [DNS-резолвинг](../01-Concepts/DNS-Resolution.md)
- Предшествует [HTTP](HTTP.md)-запросу
- Подробный разбор: [Поток HTTP-запроса](../03-Packet-Flow/HTTP-Request-Lifecycle.md)
