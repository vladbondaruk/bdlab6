# Лабораторна робота 6. Робота з СУБД MongoDB та реалізація операцій

## Загальна інформація

**Здобувач освіти:** Бондарук Владислав

**Група:** ІПЗ-31

**Обраний рівень складності:** 1

**Середовище:** Fedora Linux, MongoDB 8.0.40 у контейнері Podman, MongoDB Shell (mongosh) 2.14.3

---

## 1. Встановлення та запуск MongoDB

На Fedora MongoDB запущено в контейнері Podman з постійним томом `mongo_data`, щоб дані зберігалися між запусками.

```bash
podman run -d --name mongo -p 27017:27017 -v mongo_data:/data/db docker.io/library/mongo:8.0
```

Перевірка роботи контейнера та версій:

```bash
podman ps
podman exec mongo mongod --version
podman exec mongo mongosh --version
```

**Результат:** контейнер `mongo` має статус Up, версія MongoDB 8.0.40, версія mongosh 2.14.3.

<img width="1317" height="480" alt="image" src="https://github.com/user-attachments/assets/b16abd3f-4a07-4b7e-bd25-a0c3bcf2b68f" />

## 2. Створення бази даних та колекцій

Підключення до бази `library` і створення колекцій. Для колекції `books` задано валідацію схеми (`$jsonSchema`): обов'язкові поля `title`, `author`, `publication_year`, перевірка типів та мінімальних значень.

```bash
podman exec -it mongo mongosh library
```

```javascript
db.createCollection("books", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["title", "author", "publication_year"],
      properties: {
        title: { bsonType: "string" },
        author: { bsonType: "string" },
        publication_year: { bsonType: "int", minimum: 1000 },
        pages: { bsonType: "int", minimum: 1 },
        genres: { bsonType: "array", items: { bsonType: "string" } },
        available: { bsonType: "bool" }
      }
    }
  }
});
db.createCollection("authors");
db.createCollection("users");
show collections
```

**Результат:** створено три колекції: `authors`, `books`, `users`.

<img width="1317" height="637" alt="image" src="https://github.com/user-attachments/assets/b8211ed4-0025-4b39-9b8d-22a119ade84d" />

## 3. Заповнення колекцій даними

У кожну колекцію додано по 10 документів за допомогою `insertMany`. Документи мають різну структуру: у книг є масив `genres`, у користувачів масив `borrowed_books` і дата реєстрації `registration_date` типу Date.

### 3.1. Колекція authors

```javascript
db.authors.insertMany([ /* 10 документів: name, birth_year, death_year, nationality, biography */ ]);
db.authors.countDocuments()
```

**Результат:** у колекції 10 документів.

<img width="1568" height="390" alt="image" src="https://github.com/user-attachments/assets/01dd7ed8-80f2-4564-bbf6-5196e3266504" />

### 3.2. Колекція books

```javascript
db.books.insertMany([ /* 10 документів: title, author, publication_year, pages, isbn, genres, available, description */ ]);
db.books.countDocuments()
```

**Результат:** у колекції 10 документів, усі пройшли валідацію схеми.

<img width="1920" height="656" alt="image" src="https://github.com/user-attachments/assets/6b3ba706-3a87-4cd4-a4c6-b2a5daf03a72" />

### 3.3. Колекція users

```javascript
db.users.insertMany([ /* 10 документів: username, email, registration_date, borrowed_books, status */ ]);
db.users.countDocuments()
```

**Результат:** у колекції 10 документів.

<img width="1920" height="526" alt="image" src="https://github.com/user-attachments/assets/9d14d1a9-5739-4ab2-aa9f-b1219362a369" />

## 4. CRUD операції

### 4.1. Пошук документів (Read)

**Рівність:** вибірка доступних книг з проєкцією потрібних полів.

```javascript
db.books.find({ available: true }, { title: 1, author: 1, pages: 1, _id: 0 })
```

<img width="1920" height="627" alt="image" src="https://github.com/user-attachments/assets/12aa2770-20d2-40c6-8a93-a00b75e47236" />

**Порівняння:** книги з кількістю сторінок більше 100 (оператор `$gt`).

```javascript
db.books.find({ pages: { $gt: 100 } }, { title: 1, pages: 1, _id: 0 })
```

<img width="918" height="258" alt="image" src="https://github.com/user-attachments/assets/7d44d730-29c8-4d04-9abc-82a9320d4a1d" />

**Логічний оператор:** книги Тараса Шевченка або жанру «романтизм» (оператор `$or`).

```javascript
db.books.find({ $or: [ { author: "Тарас Шевченко" }, { genres: "романтизм" } ] }, { title: 1, author: 1, genres: 1, _id: 0 })
```

<img width="1520" height="510" alt="image" src="https://github.com/user-attachments/assets/e9257eea-dd4a-4ffd-8c4f-ee81c637baf9" />

### 4.2. Оновлення документів (Update)

`updateOne` змінює один документ («Кобзар» стає недоступним), `updateMany` додає поле `category` усім книгам, виданим до 1900 року.

```javascript
db.books.updateOne({ title: "Кобзар" }, { $set: { available: false } });
db.books.updateMany({ publication_year: { $lt: 1900 } }, { $set: { category: "класика XIX століття" } });
db.books.find({ $or: [ { title: "Кобзар" }, { publication_year: { $lt: 1900 } } ] }, { title: 1, publication_year: 1, available: 1, category: 1, _id: 0 })
```

**Результат:** у «Кобзаря» `available: false`, а книги до 1900 року отримали поле `category`.

<img width="1578" height="910" alt="image" src="https://github.com/user-attachments/assets/23866574-b63c-46bb-a081-6cc5cfa98206" />

### 4.3. Вставка та видалення документів (Create, Delete)

Щоб не втратити основні дані, додано два тимчасові документи (вставка кількох документів `insertMany`), а потім видалено саме їх.

```javascript
db.books.insertMany([
  { title: "Тимчасова книга 1", author: "Тест", publication_year: 2000, available: false, temp: true },
  { title: "Тимчасова книга 2", author: "Тест", publication_year: 2001, available: false, temp: true }
]);
db.books.countDocuments()
```

**Результат:** після вставки в колекції 12 документів.

<img width="1061" height="175" alt="image" src="https://github.com/user-attachments/assets/cc67a2e0-c09a-4fd4-930c-1d84c42fe9bf" />

```javascript
db.books.deleteMany({ temp: true, available: false })
db.books.countDocuments()
```

**Результат:** `deletedCount: 2`, у колекції знову 10 документів.

<img width="1061" height="122" alt="image" src="https://github.com/user-attachments/assets/b0456831-0399-4764-a570-1a0422733c80" />

## 5. Індекси та порівняння продуктивності

### 5.1. Запит без індексу

Запит пошуку книг автора виконано до створення індексів. Для аналізу використано `explain("executionStats")`.

```javascript
e = db.books.find({ author: "Іван Франко" }).explain("executionStats");
print(JSON.stringify(e.queryPlanner.winningPlan));
printjson({ docsExamined: e.executionStats.totalDocsExamined, returned: e.executionStats.nReturned, ms: e.executionStats.executionTimeMillis })
```

**Результат:** стадія `COLLSCAN` (повне сканування колекції), перевірено 10 документів, щоб знайти 2.

<img width="1920" height="230" alt="image" src="https://github.com/user-attachments/assets/c207740f-ee2a-4bef-a03f-545945d3d124" />

### 5.2. Створення трьох індексів

```javascript
db.books.createIndex({ title: 1 });
db.books.createIndex({ author: 1, publication_year: -1 });
db.books.createIndex({ isbn: 1 }, { unique: true });
```

- `title_1`: простий індекс для пошуку за назвою.
- `author_1_publication_year_-1`: складений індекс для пошуку за автором і сортування за роком.
- `isbn_1`: унікальний індекс, який також запобігає дублюванню ISBN.

**Результат:** список індексів містить автоматичний `_id_` та три створені.

<img width="1042" height="810" alt="image" src="https://github.com/user-attachments/assets/c59aa217-a7fa-476d-a04d-f0c897599c79" />

### 5.3. Запит з індексом

Той самий запит повторено після створення індексів.

```javascript
e = db.books.find({ author: "Іван Франко" }).explain("executionStats");
print(JSON.stringify(e.queryPlanner.winningPlan));
printjson({ docsExamined: e.executionStats.totalDocsExamined, returned: e.executionStats.nReturned, ms: e.executionStats.executionTimeMillis })
```

**Результат:** стадія `IXSCAN` з індексом `author_1_publication_year_-1`, перевірено лише 2 документи.

<img width="1920" height="283" alt="image" src="https://github.com/user-attachments/assets/b5169401-292a-459a-a038-2a56b038b39d" />

### 5.4. Порівняння

| Показник | Без індексу | З індексом |
|---|---|---|
| Стадія виконання | COLLSCAN | IXSCAN |
| Перевірено документів | 10 | 2 |
| Повернуто документів | 2 | 2 |
| Час виконання | 0 мс | 0 мс |

На такому малому обсязі даних (10 документів) час виконання не відрізняється, але кількість перевірених документів зменшилась у 5 разів. Завдяки індексу MongoDB перевіряє лише потрібні записи, а не всю колекцію. Для великих колекцій така різниця дає суттєвий виграш у швидкості.

## Висновки

У ході роботи я встановив MongoDB (у контейнері Podman), створив базу даних `library` з трьома колекціями та заповнив їх документами з вкладеними полями й масивами. Виконав базові CRUD-операції: вставку, пошук з різними умовами, оновлення та видалення. Створив три індекси та порівняв виконання запиту з індексом і без нього за допомогою `explain`. Також побачив, як валідація схеми `$jsonSchema` контролює структуру документів у колекції.

**Самооцінка**: 3

**Обгрунтування**: Виконано всі завдання рівня 1: встановлення, створення бази та колекцій, по 10 документів у кожній, CRUD-операції, три індекси та порівняння продуктивності запитів.
