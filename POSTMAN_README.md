# Как добавить тест в Postman

Этот документ объясняет, как добавлять и использовать тесты в Postman для API тестирования.

## Содержание
1. [Что такое Postman](#что-такое-postman)
2. [Импорт коллекции](#импорт-коллекции)
3. [Как добавить тест в Postman](#как-добавить-тест-в-postman)
4. [Примеры тестов](#примеры-тестов)
5. [Запуск тестов](#запуск-тестов)

## Что такое Postman

Postman - это популярный инструмент для тестирования API. Он позволяет:
- Отправлять HTTP запросы (GET, POST, PUT, DELETE и др.)
- Автоматизировать тестирование API
- Создавать коллекции запросов
- Писать тесты для проверки ответов

## Импорт коллекции

В этом проекте есть готовая коллекция с примерами тестов (`Postman_Collection.json`).

### Шаги для импорта:
1. Откройте Postman
2. Нажмите кнопку **Import** в верхнем левом углу
3. Выберите файл `Postman_Collection.json` из этого репозитория
4. Коллекция "Example API Test Collection" появится в вашем workspace

## Как добавить тест в Postman

### Способ 1: Через вкладку Tests в запросе

1. Откройте запрос в Postman
2. Перейдите на вкладку **Tests** (под URL запроса)
3. Напишите JavaScript код для тестов
4. Сохраните запрос

### Способ 2: Через Scripts в коллекции

1. Нажмите правой кнопкой на коллекцию
2. Выберите **Edit**
3. Перейдите на вкладку **Tests**
4. Добавьте тесты, которые будут выполняться для всех запросов в коллекции

## Примеры тестов

### Базовые тесты

#### Проверка статус кода
```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});
```

#### Проверка времени ответа
```javascript
pm.test("Response time is less than 500ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(500);
});
```

#### Проверка типа контента
```javascript
pm.test("Response is JSON", function () {
    pm.response.to.be.json;
});
```

### Проверка данных в ответе

#### Проверка наличия поля
```javascript
pm.test("Response has 'data' field", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property('data');
});
```

#### Проверка значения поля
```javascript
pm.test("User ID is 1", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.userId).to.eql(1);
});
```

#### Проверка типа данных
```javascript
pm.test("ID is a number", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.id).to.be.a('number');
});
```

### Работа с переменными окружения

#### Сохранение данных
```javascript
pm.test("Save user ID", function () {
    var jsonData = pm.response.json();
    pm.environment.set("userId", jsonData.id);
});
```

#### Использование переменных в тестах
```javascript
pm.test("Check saved user ID", function () {
    var savedId = pm.environment.get("userId");
    var jsonData = pm.response.json();
    pm.expect(jsonData.id).to.eql(parseInt(savedId));
});
```

### Валидация JSON схемы

```javascript
const schema = {
    "type": "object",
    "required": ["id", "name", "email"],
    "properties": {
        "id": { "type": "number" },
        "name": { "type": "string" },
        "email": { "type": "string" }
    }
};

pm.test("Response matches schema", function () {
    var jsonData = pm.response.json();
    pm.expect(tv4.validate(jsonData, schema)).to.be.true;
});
```

### Проверка массивов

```javascript
pm.test("Response is an array", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.be.an('array');
});

pm.test("Array is not empty", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.length).to.be.above(0);
});

pm.test("First item has id", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData[0]).to.have.property('id');
});
```

### Проверка заголовков

```javascript
pm.test("Content-Type is application/json", function () {
    pm.response.to.have.header("Content-Type");
    pm.expect(pm.response.headers.get("Content-Type")).to.include("application/json");
});
```

## Запуск тестов

### Запуск одного запроса
1. Выберите запрос в коллекции
2. Нажмите кнопку **Send**
3. Результаты тестов отобразятся на вкладке **Test Results**

### Запуск всей коллекции
1. Нажмите на коллекцию
2. Нажмите кнопку **Run** (или используйте Runner)
3. Выберите запросы для выполнения
4. Нажмите **Run [название коллекции]**
5. Посмотрите результаты всех тестов

### Использование Collection Runner
1. Откройте Collection Runner (через меню или кнопку Runner)
2. Выберите коллекцию
3. Настройте параметры:
   - Количество итераций
   - Задержка между запросами
   - Файл данных (для data-driven тестирования)
4. Нажмите **Run**

## Полезные команды Postman

### Общие проверки
- `pm.response.to.have.status(code)` - проверка статус кода
- `pm.response.to.be.ok` - проверка успешного ответа (2xx)
- `pm.response.to.be.json` - проверка JSON формата
- `pm.expect(value).to.eql(expected)` - точное равенство
- `pm.expect(value).to.include(substring)` - проверка вхождения

### Работа с окружением
- `pm.environment.set("name", value)` - установить переменную
- `pm.environment.get("name")` - получить переменную
- `pm.globals.set("name", value)` - установить глобальную переменную
- `pm.globals.get("name")` - получить глобальную переменную

### Работа с ответом
- `pm.response.json()` - получить JSON из ответа
- `pm.response.text()` - получить текст ответа
- `pm.response.code` - получить статус код
- `pm.response.responseTime` - получить время ответа
- `pm.response.headers.get("header-name")` - получить заголовок

## Дополнительные ресурсы

- [Официальная документация Postman](https://learning.postman.com/)
- [Postman Test Scripts Examples](https://learning.postman.com/docs/writing-scripts/script-references/test-examples/)
- [Chai Assertion Library](https://www.chaijs.com/api/bdd/) - используется в Postman для assertions

## Интеграция с существующим проектом

Этот проект использует Selenium для UI тестирования. Вы можете использовать Postman для:
- Тестирования API, которые использует веб-приложение
- Подготовки тестовых данных перед Selenium тестами
- Проверки backend после UI операций
- Комплексного тестирования (API + UI)

Рекомендуется использовать оба подхода для полного покрытия тестами.
