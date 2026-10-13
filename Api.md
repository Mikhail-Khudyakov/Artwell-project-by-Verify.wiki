# Документация API

- [POST /validate_with_xsd_data](#post-validate_with_xsd_data)
- [POST /validate_with_xsd_files](#post-validate_with_xsd_files)
- [POST /create_client](#post-create_client)
- [POST /get_xsd_light_list](#post-get_xsd_light_list)
- [POST /contract/change_contract_status](#post-contractchange_contract_status)
- [POST /contract/get_xml_data](#post-contractget_xml_data)
- [POST /contract/get_xml_light_info_list](#post-contractget_xml_light_info_list)
- [POST /contract/get_contracts](#post-contractget_contracts)
- [POST /contract/xml/change_xml_status](#post-contractxmlchange_xml_status)
- [POST /customer/create_contract](#post-customercreate_contract)
- [POST /customer/set_contractor](#post-customerset_contractor)
- [POST /contractor/contract/xml/add_new_xml_list](#post-contractorcontractxmladd_new_xml_list)
- [POST /contractor/contract/xml/add_new_xml_version](#post-contractorcontractxmladd_new_xml_version)

## Общая информация

Система предназначена для управления XML-документами, их валидации по XSD-схемам, а также для работы с клиентами (заказчиками и подрядчиками) и контрактами (заказами).

**Базовый URL:** (зависит от окружения)  
Все запросы принимаются и отдаются в формате **JSON**.

### Основные сущности

- **Клиент (Client)** – может быть заказчиком (CUSTOMER) или подрядчиком (CONTRACTOR).
- **Контракт (Contract)** – договор между заказчиком и подрядчиком.
- **XSD-схема (Xsd)** – схема для валидации XML.
- **XML-документ (Xml)** – документ, привязанный к контракту и XSD. Имеет версию и статус.

### Роли клиентов

| Роль       | Описание                                         |
|------------|--------------------------------------------------|
| CUSTOMER   | Заказчик – создаёт контракты, просматривает XML. |
| CONTRACTOR | Подрядчик – добавляет новые версии XML.          |

### Статусы XML

| Статус     | Описание                                      |
|------------|-----------------------------------------------|
| NEW        | Только что создан, ещё не обработан           |
| PROCESSING | Находится в обработке                         |
| CHECKING   | Проверяется                                   |
| OLD        | Заменён более новой версией                   |
| DONE       | Завершён                                      |
| REFUSED    | Отклонён                                      |

### Статусы XSD-схемы

| Статус     | Описание                                             |
|------------|------------------------------------------------------|
| NEW        | Новая схема, находится на проверке у администратора. |
| PROCESSING | Действующая (актуальная) версия схемы.               |
| OLD        | Устаревшая версия схемы (заменена новой).            |

### Статусы контракта

| Статус     | Описание              |
|------------|-----------------------|
| NEW        | Новый                 |
| PROCESSING | В обработке           |
| DONE       | Выполнен              |
| REFUSED    | Отменён               |


---

## Эндпоинты


#### `POST /validate_with_xsd_data`

Выполняет валидацию XML-строки по переданной XSD-строке.

**Запрос**:
```json
{
  "xml_data": "string",
  "xsd_data": "string"
}
```

**Ответ**:
```json
{
  "code": 0,
  "message": "OK",
  "exception_list": [
    "string"
  ]
}
```


#### `POST /validate_with_xsd_files`

Выполняет валидацию XML-файла по переданному XSD-файлу.

**Запрос**:
Отправляется два файла
```json
{}
```

**Ответ**:
```json
{
  "code": 0,
  "message": "OK",
  "exception_list": [
    "string"
  ]
}
```


#### `POST /create_client`

Метод создание клиента. 


**Запрос**:
```json
{
  "client_id": "string",
  "name": "string",
  "surname": "string",
  "role": "CUSTOMER",
  "email": "user@example.com"
}
```

**Ответ**:
```json
{
  "code": 0,
  "message": "OK"
}
```

#### `POST /get_xsd_light_list`

Метод получение 'облегченных' (не содержащих сам payload) данных xsd

**Запрос**:
```json
{
  "client_id": "string"
}
```

**Ответ**:
```json
{
  "xml_light_list": [
    {
      "id": 0,
      "name": "string",
      "contractor": {
        "name": "string",
        "surname": "string",
        "role": "CUSTOMER",
        "email": "user@example.com"
      },
      "customer": {
        "name": "string",
        "surname": "string",
        "role": "CUSTOMER",
        "email": "user@example.com"
      },
      "contract": {
        "id": 0,
        "contractor": {
          "name": "string",
          "surname": "string",
          "role": "CUSTOMER",
          "email": "user@example.com"
        },
        "customer": {
          "name": "string",
          "surname": "string",
          "role": "CUSTOMER",
          "email": "user@example.com"
        },
        "name": "string",
        "description": "string",
        "reason": "string",
        "status": "NEW"
      },
      "xsd_light": {
        "id": 0,
        "name": "string",
        "stage": "string",
        "begin_date": "2026-04-19",
        "end_date": "2026-04-19",
        "link": "string",
        "status": "NEW",
        "version": 0
      },
      "status": "NEW",
      "version": 0,
      "reason": "string"
    }
  ]
}
```

#### `POST /contract/change_contract_status`

Метод смены статуса контракта.
Смена статуса доступна только заказчику 'CUSTOMER' и только если текущее состояние заказа 'PROCESSING' или 'NEW'. 
Статус меняется либо в 'FAILED', либо в 'DONE'
(при создании заказа выставляется статус 'NEW' при присвоении заказу подрядчика заказ переходит в статус 'PROCESSING')


**Запрос**:
```json
{
  "contract_status": "NEW",
  "client_id": "string",
  "contract_id": 0
}
```

**Ответ**:
```json
{
  "code": 0,
  "message": "OK"
}
```

#### `POST /contract/get_xml_data`

Метод получения данных xml (возвращает только xmlData в формате строки). 

**Запрос**:
```json
{
  "client_id": "contractor_1",
  "xml_id": 10
}
```

**Ответ**:
```json
{
  "xml_data": "string"
}
```

#### `POST /contract/get_xml_light_info_list`

Метод получение 'облегченных' (не содержащих сам payload) данных xml

**Запрос**:
```json
{
  "client_id": "string"
}
```

**Ответ**:
```json
{
  "xml_light_list": [
    {
      "id": 0,
      "name": "string",
      "contractor": {
        "name": "string",
        "surname": "string",
        "role": "CUSTOMER",
        "email": "user@example.com"
      },
      "customer": {
        "name": "string",
        "surname": "string",
        "role": "CUSTOMER",
        "email": "user@example.com"
      },
      "contract": {
        "id": 0,
        "contractor": {
          "name": "string",
          "surname": "string",
          "role": "CUSTOMER",
          "email": "user@example.com"
        },
        "customer": {
          "name": "string",
          "surname": "string",
          "role": "CUSTOMER",
          "email": "user@example.com"
        },
        "name": "string",
        "description": "string",
        "reason": "string",
        "status": "NEW"
      },
      "xsd_light": {
        "id": 0,
        "name": "string",
        "stage": "string",
        "begin_date": "2026-04-19",
        "end_date": "2026-04-19",
        "link": "string",
        "status": "NEW",
        "version": 0
      },
      "status": "NEW",
      "version": 0,
      "reason": "string"
    }
  ]
}
```

#### `POST /contract/get_contracts`

Метод возвращающий все заказы, над которыми работает клиент. 

**Запрос**:
```json
{
  "client_id": "string"
}
```

**Ответ**:
```json
{
  "code": 0,
  "message": "OK",
  "contract_list": [
    {
      "id": 0,
      "contractor": {
        "name": "string",
        "surname": "string",
        "role": "CUSTOMER",
        "email": "user@example.com"
      },
      "customer": {
        "name": "string",
        "surname": "string",
        "role": "CUSTOMER",
        "email": "user@example.com"
      },
      "name": "string",
      "description": "string",
      "reason": "string",
      "status": "NEW"
    }
  ]
}
```

#### `POST /contract/xml/change_xml_status`

Метод изменения статус xml документа.
Статус xml могут менять как заказчик 'CUSTOMER', так и подрядчик 'CONSUMER', но с несколькими важными условиями

Заказчик может менять статус с 'CHECKING' на 'REFUSED' или 'DONE'. При отказе обязательно передаётся его причина. (в иных случаях она игнорируется)
Подрядчик может менять статус 

**Запрос**:
```json
{
  "client_id": "string",
  "xml_status": "NEW",
  "xml_name": "string",
  "xsd_id": 0,
  "contract_id": 0,
  "reason": "string"
}
```

**Ответ**:
```json
{
  "code": 0,
  "message": "OK"
}
```

#### `POST /customer/create_contract`

Метод создания заказа.
Создавать заказ может только клиент с ролью 'CUSTOMER'

**Запрос**:
```json
{
  "client_id": "string",
  "contract_name": "string",
  "contract_description": "string"
}
```

**Ответ**:
```json
{
  "code": 0,
  "message": "OK"
}
```

#### `POST /customer/set_contractor`

Метод привязки к закакзу подрядчика

**Запрос**:
```json
{
  "customer_client_id": "string",
  "contract_id": 0,
  "contractor_client_id": "string"
}
```

**Ответ**:
```json
{
  "code": 0,
  "message": "OK"
}
```

#### `POST /contractor/contract/xml/add_new_xml_list`

Метод добавления 0-ых версий xml документов. 
Метод доступен только для подрядчика.

**Запрос**:
```json
{
  "client_id": "string",
  "contract_id": 0,
  "new_xml_data_list": [
    {
      "xml_name": "string",
      "xsd_id": 0
    }
  ]
}
```

**Ответ**:
```json
{
  "code": 0,
  "message": "OK"
}
```

#### `POST /contractor/contract/xml/add_new_xml_version`

Метод добавление новой версии xml документа.
Добавлять новую версию xml может только клиент с ролью 'CONTRACTOR' и если xml находится в статусе 'PROCESSING' или 'REFUSED'.
Если документ не проходит валидацию по его xsd, то в message будет прописан весь массив этих ошибок, а code = 400

**Запрос**:
```json
{
  "xml_name": "string",
  "xsd_id": 0,
  "contract_id": 0,
  "client_id": "string",
  "xml_data": "string",
  "reason": "string"
}
```

**Ответ**:
```json
{
  "code": 0,
  "message": "OK"
}
```
