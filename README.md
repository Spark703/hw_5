# Отчет по ДЗ 5

Я нарешал на **10** баллов

## 4. Готовый инструмент на localhost

- `initialize`:
```bash
> curl http://127.0.0.1:8001/mcp --header 'Content-Type: application/json' --header 'Accept: application/json, text/event-stream' --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"test","version":"0"}}}'

{"jsonrpc":"2.0","id":1,"result":{"capabilities":{"prompts":{"listChanged":false},"resources":{"listChanged":false,"subscribe":false},"tools":{"listChanged":false}},"protocolVersion":"2025-11-25","serverInfo":{"name":"Клубное расписание","version":"0.1.0"}}}⏎
```

- `notifications/initialized`: моя команда и HTTP-статус
```bash
> curl http://127.0.0.1:8001/mcp --include --header 'Content-Type: application/json' --header 'Accept: application/json, text/event-stream' --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'

HTTP/1.1 202 Accepted
date: Fri, 18 Dec 2026 14:28:11 GMT
server: uvicorn
content-type: application/json
content-length: 0
```

- `tools/list`:
```bash
> curl http://127.0.0.1:8001/mcp --header 'Content-Type: application/json' --header 'Accept: application/json, text/event-stream' --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'


{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}}]}}⏎ 
```

- `tools/call`:
```bash
> curl http://127.0.0.1:8001/mcp --header 'Content-Type: application/json' --header 'Accept: application/json, text/event-stream' --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"ping"}}'

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"pong","type":"text"}],"isError":false,"structuredContent":{"result":"pong"}}}⏎ 
```

- На что я посмотрел в `inputSchema`, чтобы выбрать аргументы:
добавил `| jq` в конец команды, что бы красиво. Увидел единственный инструмент с `"name": "ping",` и в схеме
```json
"inputSchema": {
          "properties": {},
          "type": "object",
          "title": "pingArguments"
        },
```
пустые "properties", значит ничего кроме названия в "params" передавать не надо.
P.S. везде использовать порт 8001, потому что 8000 был уже занят на моей машине

## 6. Поиск аудитории на localhost

- Вывод тестов:
```bash
> .venv/bin/python -m unittest discover -s tests -v

test_all_clubs (test_lookup.LookupTests.test_all_clubs) ... ok
test_lookup_is_case_sensitive (test_lookup.LookupTests.test_lookup_is_case_sensitive) ... ok
test_unknown_club (test_lookup.LookupTests.test_unknown_club) ... ok
test_ping (test_ping.PingTests.test_ping) ... ok

----------------------------------------------------------------------
Ran 4 tests in 0.000s

OK
```

- Список инструментов после регистрации поиска:
```bash
> curl http://127.0.0.1:8001/mcp --header 'Content-Type: application/json' --header 'Accept: application/json, text/event-stream' --data '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'

{"jsonrpc":"2.0","id":2,"result":{"tools":[{"description":"Проверить связь с сервером","inputSchema":{"properties":{},"type":"object","title":"pingArguments"},"name":"ping","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"pingOutput"}},{"description":"Найти аудиторию клуба по точному идентификатору","inputSchema":{"properties":{"club_id":{"title":"Club Id","type":"string"}},"required":["club_id"],"type":"object","title":"lookup_club_roomArguments"},"name":"lookup_club_room","outputSchema":{"properties":{"result":{"title":"Result","type":"string"}},"required":["result"],"type":"object","title":"lookup_club_roomOutput"}}]}}⏎ 
```

- Мои вызовы для `orbit` и `ORBIT` и оба результата:
```bash
> curl http://127.0.0.1:8001/mcp --header 'Content-Type: application/json' --header 'Accept: application/json, text/event-stream' --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"orbit"}}}'

{"jsonrpc":"2.0","id":3,"result":{"content":[{"text":"Б-204","type":"text"}],"isError":false,"structuredContent":{"result":"Б-204"}}}⏎                                                                                    

> curl http://127.0.0.1:8001/mcp --header 'Content-Type: application/json' --header 'Accept: application/json, text/event-stream' --data '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"lookup_club_room","arguments":{"club_id":"ORBIT"}}}'

{"jsonrpc":"2.0","id":4,"result":{"content":[{"text":"Клуб не найден","type":"text"}],"isError":false,"structuredContent":{"result":"Клуб не найден"}}}⏎                                                                  
```

## 8. Контейнер на ВМ

- Мои команды сборки и запуска:
```bash
> docker build -t club-rooms:0.1 .
> docker run -d --name club-rooms -p 127.0.0.1:8000:8000 club-rooms:0.1
```
- Вывод одного сеанса на ВМ: `docker ps`, список инструментов и вызов поиска с результатом:
легкче скриншот скинуть:

![скриншот](./image.png)


## 10. Вопрос ассистенту

- Название клиента и способ подключения к серверу на ВМ (без секретов):
Я использовал self-host приложение [Open WebUi](https://github.com/open-webui/open-webui), которое поддерживает MCP как эксперементальную функцию. Чтобы из вне не нельзя было подключиться к MCP серверу на ВМ, на ВМ был включен firewall, а связь с компьютером обеспечиает пробросом порта по ssh:
```bash
ssh -N -L 127.0.0.1:18000:127.0.0.1:8000 root@145.223.69.191
```
Вот скриншот настройки в MCP на компьюетере:

![скриншот](./image2.png)
- Запись диалога или скриншоты: вопрос, имя вызванного инструмента, аргументы, результат, итоговый ответ:
Вот скриншот диалого с deepseek-flash (подключен напрямую по api):

![скриншот](./image3.png)
Но вероятно эта ссылку на чат тоже будет работать:
https://chat.spark703.xyz/s/fc6a807c-3d62-493e-ad1e-6853be5e4685