# Отчет по ДЗ 5

Я нарешал на **8**

## 4. Готовый инструмент на localhost

- `initialize`: моя команда и ответ
curl -X POST http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  --include \
  --data '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-11-25",
      "capabilities": {},
      "clientInfo": {"name": "curl-client", "version": "0.1"}
    }
  }'
ответ:`HTTP/1.1 200 OK`, сервер - `protocolVersion: "2025-11-25"`, та версия которую дал клиент. `serverInfo: {"name":"Клубное расписание","version":"0.1.0"}`
- `notifications/initialized`: моя команда и HTTP-статус
curl -X POST http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  --include \
  --data '{
    "jsonrpc": "2.0",
    "method": "notifications/initialized"
  }'
ответ: `HTTP/1.1 202 Accepted`,`content-length: 0.

- `tools/list`: моя команда и ответ
curl -X POST http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  --include \
  --data '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/list"
  }'
ответ: `HTTP/1.1 200 OK`, список инструментов и там же `ping` с `inputSchema: {"properties": {}}`

- `tools/call`: моя команда и ответ
curl -X POST http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  --include \
  --data '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {"name": "ping", "arguments": {}}
  }'
ответ: `HTTP/1.1 200 OK`, `"result":{"content":[{"text":"pong","type":"text"}],"isError":false,...}`дал `pong`

- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы: `ping` - чек `properties` в `inputSchema` пустое (`{}`), т е аргументы не надо, вызывла с `"arguments": {}`

## 6. Поиск аудитории на localhost

- Вывод тестов:
test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
- Список инструментов после регистрации поиска:
`tools/list` дал `ping`, `lookup_club_room`и `inputSchema`, которому надо `club_id: string`


- Мои вызовы для `orbit` и `ORBIT` и оба результата:
curl -X POST http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  --include \
  --data '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {"name": "lookup_club_room", "arguments": {"club_id": "orbit"}}
  }'
`"text":"Б-204"`, `"isError":false`

curl -X POST http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  --include \
  --data '{
    "jsonrpc": "2.0",
    "id": 4,
    "method": "tools/call",
    "params": {"name": "lookup_club_room", "arguments": {"club_id": "ORBIT"}}
  }'
`"text":"Клуб не найден"`, `"isError":false`

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:
sudo docker build -t club-schedule .
sudo docker run -d --name club-schedule -p 127.0.0.1:8000:8000 club-schedule

- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:
CONTAINER ID   IMAGE           COMMAND            CREATED          STATUS          PORTS                      NAMES
932b08b9236d   club-schedule   "python server.py --…"   7 seconds ago   Up 6 seconds   127.0.0.1:8000->8000/tcp   club-schedule

curl -X POST http://127.0.0.1:8000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  --include \
  --data '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {"name": "lookup_club_room", "arguments": {"club_id": "orbit"}}
  }'
`"text":"Б-204"`, `"isError":false`
## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:
