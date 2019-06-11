# Сессии
## Получить две тестовые сессии:

Передавать `timestamp` из свежайшей сессии в параметрах.
```
curl --header "Content-Type: application/json"   --request POST   --data '{"lastUpdate": 1560274578076}' http://localhost:9999
```

Возвращаемое значение:

все сессии, которые свежее `timestamp`.

Чтобы получить все сессии:
```
curl --header "Content-Type: application/json"   --request POST   --data '{"lastUpdate": 0}' http://localhost:9999
```

# Метки:
Метки имеют поля:
1. `name` (тип `string`) -  название метки
2. `сolor` (тип `string` вида `#ffffff`) - цвет метки
3. `type` (тип `string` имеют вид  `"in"/"out"`) - это поле означает к каким пакетам ее применять: входящим или выходящим. То есть например, искать флаги только в выходящих пакетах. Это применимо к случаю, когда у нас воруют флаги.
4. `regexp` (тип `string`) - паттер поиска.

## Получить список меток:

```
curl http:/localhost:9999/getLabels
```

## Добавить метку:
```
curl --header "Content-Type: application/json"   --request POST   --data '{"name":"new label test1", "color": "#000000", "type":"in", "regexp": "bmV3X3JlZ2V4cA=="}' http://localhost:9999/addLabel
```

Возвращаемые значения:
1. `SUCCESS` - метка успешно добавлена
2. `ERROR: Failed to decode regexp base64` - ошибка декодирования патерна из base64
3. `ERROR: Failed to compile regexp` - ошибка в паттерне
4. `ERROR: Unknown label type` - возникает, когда тип не соответствует строкам `"in"/"out"`

