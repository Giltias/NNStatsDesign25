## Назначение
Контейнер компонентов
## JSON-Schema
```json
{
  "description": "Контейнер для других компонентов с возможностью пользоваться фильтрами",
  "type": "object",
  "properties": {
    "filters": {
      "type": "string"
    },
    "components": {
      "type": "string"
    },
  },
  "required": [ "locality", "region", "countryName" ],
}
```
## Описание работы
