# protoc-gen-pgx-orm

**protoc-gen-pgx-orm** - это мощный плагин для Protocol Buffers, который автоматически генерирует типизированный ORM (Object-Relational Mapping) для PostgreSQL с использованием библиотеки PGX v5. Проект позволяет создавать полноценные SQL-схемы и Go-код для работы с базами данных на основе protobuf-определений.

## 🚀 Обзор возможностей

### Основные функции:
- **Автоматическая генерация SQL DDL** из protobuf-сообщений
- **Типизированный Go ORM** с полной поддержкой PGX v5
- **Поддержка всех основных SQL типов** PostgreSQL
- **Отношения между таблицами** (One-to-Many, Many-to-Many)
- **Виртуальные поля** и вычисляемые колонки
- **Встроенные сообщения** (embedded messages)
- **OneOf поля** с автоматической сериализацией
- **Массивы** и сложные типы данных
- **Кастомные кастеры** для преобразования типов
- **Пулы соединений** и транзакции

### Поддерживаемые SQL типы:
- `TEXT`, `INTEGER`, `BIGINT`, `SMALLINT`
- `DOUBLE_PRECISION`, `REAL`
- `BOOLEAN`, `TIMESTAMPTZ`
- `CHAR`, `JSONB`, `HSTORE`
- Массивы всех поддерживаемых типов

## 📋 Содержание

1. [Установка](#установка)
2. [Быстрый старт](#быстрый-старт)
3. [Архитектура проекта](#архитектура-проекта)
4. [Синтаксис protobuf](#синтаксис-protobuf)
5. [Генерация кода](#генерация-кода)
6. [Использование ORM](#использование-orm)
7. [Расширенные возможности](#расширенные-возможности)
8. [Примеры](#примеры)
9. [API Reference](#api-reference)

## 🛠 Установка

### Требования:
- Go 1.24.3+
- Protocol Buffers compiler (protoc)
- PostgreSQL

### Установка плагина:
```bash
go install github.com/yaroher/protoc-gen-pgx-orm@latest
```

### Сборка из исходников:
```bash
git clone https://github.com/yaroher/protoc-gen-pgx-orm.git
cd protoc-gen-pgx-orm
make build
```

## 🚀 Быстрый старт

### 1. Создайте protobuf файл

```protobuf
syntax = "proto3";

package example;
import "protopgx/pgx.proto";

message User {
  option (sql.sql_table) = {
    generate: true
    table_name: "users"
    virtual_fields: [
      {
        sql_name: "created_at"
        sql_type: {type: TIMESTAMPTZ}
        constraints: {default_value: "NOW()"}
        is_nullable: false
      }
    ]
  };

  int64 id = 1 [(sql.sql_field) = {
    constraints: {primary_key: true}
    sql_type: {type: BIGINT}
  }];

  string email = 2 [(sql.sql_field) = {
    constraints: {unique: true}
    sql_type: {type: TEXT}
  }];

  string name = 3 [(sql.sql_field) = {
    sql_type: {type: TEXT}
    constraints: {constraint: "NOT NULL"}
  }];
}
```

### 2. Сгенерируйте код

```bash
protoc --plugin=./protoc-gen-pgx-orm \
  --pgx-orm_out=./generated \
  --pgx-orm_opt=paths=source_relative,sql_file=./generated/models.sql,orm_folder=./generated/orm \
  --proto_path=. your_proto_file.proto
```

### 3. Используйте сгенерированный ORM

```go
package main

import (
    "context"
    "github.com/jackc/pgx/v5/pgxpool"
    "yourproject/generated/orm"
    "yourproject/proto"
)

func main() {
    ctx := context.Background()

    // Подключение к базе данных
    pool, err := pgxpool.New(ctx, "postgres://user:password@localhost/dbname")
    if err != nil {
        panic(err)
    }
    defer pool.Close()

    // Создание репозитория
    userRepo := orm.NewUserRepository(func(ctx context.Context, op orm.SqlOpType) orm.DB {
        return pool
    })

    // Создание пользователя
    user := &proto.User{
        Email: "user@example.com",
        Name:  "John Doe",
    }

    // Вставка в базу данных
    err = userRepo.Insert(ctx, user)
    if err != nil {
        panic(err)
    }

    // Поиск пользователя
    foundUsers, err := userRepo.Select().
        Where(orm.User.Email.Equals("user@example.com")).
        Query(ctx)
    if err != nil {
        panic(err)
    }

    fmt.Printf("Found user: %+v\n", foundUsers[0])
}
```

## 🏗 Архитектура проекта

### Структура директорий:

```
protoc-gen-pgx-orm/
├── main.go              # Точка входа плагина
├── protopgx/           # Определения protobuf для SQL-аннотаций
│   ├── pgx.proto       # Основные опции для полей и таблиц
│   └── pgx.pb.go       # Сгенерированный Go код
├── orm/                # Ядро ORM генератора
│   ├── generator.go    # Генератор Go кода
│   ├── table.go        # Абстракции таблиц
│   ├── select.go       # SELECT запросы
│   ├── insert.go       # INSERT запросы
│   ├── update.go       # UPDATE запросы
│   ├── delete.go       # DELETE запросы
│   ├── casters.go      # Преобразователи типов
│   ├── types.go        # Базовые типы и интерфейсы
│   ├── clause.go       # SQL условия (WHERE, HAVING)
│   ├── column.go       # Абстракции колонок
│   ├── scanrepo.go     # Репозитории для сканирования
│   ├── protorepo.go    # Репозитории для protobuf
│   └── tables.go.tmpl  # Шаблон для генерации таблиц
├── tabletree/          # Дерево таблиц и отношений
│   ├── tabletree.go    # Основная логика построения дерева
│   ├── field.go        # Обработка полей
│   ├── sql_type.go     # Маппинг SQL типов
│   └── helpers.go      # Вспомогательные функции
├── test/               # Тестовые примеры
│   ├── test.proto      # Тестовый protobuf файл
│   └── models.sql      # Сгенерированный SQL
└── help/               # Вспомогательные утилиты
    └── help.go         # Логгер и утилиты
```

### Компоненты системы:

#### 1. **Плагин protoc-gen-pgx-orm**
- Входная точка для protoc
- Парсит protobuf файлы
- Вызывает генераторы SQL и Go кода

#### 2. **tabletree пакет**
- Строит дерево таблиц из protobuf
- Обрабатывает отношения между таблицами
- Разрешает зависимости и связи

#### 3. **orm пакет**
- Генерирует типизированный Go код
- Создает SQL запросы
- Предоставляет абстракции для работы с БД

#### 4. **protopgx пакет**
- Определяет protobuf опции для SQL
- Расширяет стандартные возможности protobuf

## 📝 Синтаксис protobuf

### Опции таблицы

```protobuf
message MyTable {
  option (sql.sql_table) = {
    generate: true                    // Генерировать таблицу
    table_name: "custom_table_name"   // Кастомное имя таблицы
    virtual_fields: [                 // Виртуальные поля
      {
        sql_name: "created_at"
        sql_type: {type: TIMESTAMPTZ}
        constraints: {default_value: "NOW()"}
        is_nullable: false
      }
    ]
    constraints: [                    // Табличные constraints
      "CONSTRAINT check_age CHECK (age >= 0)"
    ]
  };
}
```

### Опции полей

```protobuf
int64 id = 1 [(sql.sql_field) = {
  constraints: {primary_key: true}    // Первичный ключ
  sql_type: {type: BIGINT}           // Явный SQL тип
}];

string email = 2 [(sql.sql_field) = {
  constraints: {unique: true}         // Уникальное поле
  sql_type: {type: TEXT}
}];

string name = 3 [(sql.sql_field) = {
  sql_type: {type: TEXT}
  constraints: {constraint: "NOT NULL"} // Произвольный constraint
}];

repeated string tags = 4 [(sql.sql_field) = {
  sql_type: {type: TEXT}             // Массив (автоматически)
}];

// Пропуск поля
string internal = 5 [(sql.sql_field) = {
  skip: true
}];
```

### Отношения One-to-Many

```protobuf
message User {
  // ... поля пользователя

  repeated Post posts = 10 [(sql.sql_relation) = {
    one_to_many: {
      ref_name: "user_id"                    // Имя внешнего ключа
      constraint: "FOREIGN KEY (user_id) REFERENCES users(id)"
      on_delete_cascade: true                // CASCADE при удалении
    }
  }];
}

message Post {
  // ... поля поста
  int64 user_id = 5 [(sql.sql_field) = {
    sql_type: {type: BIGINT}
  }];
}
```

### Отношения Many-to-Many

```protobuf
message User {
  repeated Tag tags = 13 [(sql.sql_relation) = {
    many_to_many: {
      table: {                               // Промежуточная таблица
        generate: true
        table_name: "user_tags"
      }
      ref_on_delete_cascade: true
      ref_constraint: "FOREIGN KEY (user_id) REFERENCES users(id)"
      back_ref_on_delete_cascade: false
      back_ref_constraint: "FOREIGN KEY (tag_id) REFERENCES tags(id)"
    }
  }];
}
```

### Встроенные сообщения

```protobuf
message Address {
  string street = 1 [(sql.sql_field) = {sql_type: {type: TEXT}}];
  string city = 2 [(sql.sql_field) = {sql_type: {type: TEXT}}];
}

message User {
  // Встроенное сообщение (поля будут добавлены в таблицу users)
  Address address = 9 [(sql.sql_field) = {
    embedded_message: true
  }];

  // Сериализованное сообщение (будет храниться как JSONB)
  UserPreferences preferences = 10 [(sql.sql_field) = {
    serialized_message: true
    sql_type: {type: JSONB}
  }];
}
```

### OneOf поля

```protobuf
message Notification {
  oneof delivery_method {
    EmailDelivery email = 10 [(sql.sql_field) = {
      serialized_message: true
    }];
    SmsDelivery sms = 11 [(sql.sql_field) = {
      serialized_message: true
    }];
  }
}
```

### Кастомные кастеры

```protobuf
message User {
  Ulid ulid = 999 [(sql.sql_field) = {
    constraints: {primary_key: true}
    sql_type: {type: TEXT, user_cast: true}  // Требует кастомного кастера
  }];
}
```

## ⚙ Генерация кода

### Команда генерации

```bash
protoc --plugin=./protoc-gen-pgx-orm \
  --pgx-orm_out=<output_dir> \
  --pgx-orm_opt=<options> \
  --proto_path=<proto_path> \
  <proto_files>
```

### Опции генератора:

- `paths=source_relative` - Использовать относительные пути
- `sql_file=<path>` - Путь для генерации SQL файла
- `orm_folder=<path>` - Папка для генерации Go ORM кода

### Пример с Makefile:

```makefile
.PHONY: generate
generate: build
	protoc --plugin=./protoc-gen-pgx-orm \
		--pgx-orm_out=./generated \
		--pgx-orm_opt=paths=source_relative,sql_file=./generated/models.sql,orm_folder=./generated/orm \
		--proto_path=. $(shell find . -name "*.proto")

.PHONY: build
build:
	go build ./
```

## 🔧 Использование ORM

### Базовые операции

#### Создание репозитория

```go
// Для protobuf сообщений
userRepo := orm.NewUserRepository(dbGetter, customCaster1, customCaster2)

// Для сканеров (без protobuf)
scannerRepo := orm.NewUserScannerRepository(dbGetter)
```

#### INSERT операции

```go
// Простая вставка
err := userRepo.Insert(ctx, user)

// Вставка с возвратом полей
err := userRepo.Insert(ctx, user,
    orm.User.CreatedAt,
    orm.User.UpdatedAt,
)

// Вставка с обработкой конфликтов
err := userRepo.Insert(ctx, user).
    OnConflict(orm.User.Email).
    DoUpdate(orm.User.Name, orm.User.UpdatedAt).
    Exec(ctx)
```

#### SELECT операции

```go
// Выборка всех полей
users, err := userRepo.SelectAll().Query(ctx)

// Выборка конкретных полей
users, err := userRepo.Select(orm.User.Id, orm.User.Name).Query(ctx)

// С условиями
users, err := userRepo.Select().
    Where(
        orm.User.Age.GreaterThan(18),
        orm.User.Email.IsNotNull(),
    ).
    OrderByASC(orm.User.Name).
    Limit(10).
    Query(ctx)

// Одна запись
user, err := userRepo.Select().
    Where(orm.User.Id.Equals(123)).
    QueryRow(ctx)

// Агрегатные функции
count, err := userRepo.Select(orm.User.Id.Count()).
    Where(orm.User.IsActive.IsTrue()).
    QueryRow(ctx)
```

#### UPDATE операции

```go
// Простое обновление
err := userRepo.Update().
    Set(
        orm.User.Name.Set("New Name"),
        orm.User.UpdatedAt.Set(time.Now()),
    ).
    Where(orm.User.Id.Equals(123)).
    Exec(ctx)

// Обновление с возвратом
updatedUser, err := userRepo.Update().
    Set(orm.User.Name.Set("Updated")).
    Where(orm.User.Id.Equals(123)).
    ReturningAll().
    QueryRow(ctx)
```

#### DELETE операции

```go
// Удаление с условием
err := userRepo.Delete().
    Where(orm.User.Id.Equals(123)).
    Exec(ctx)

// Удаление с возвратом
deletedUser, err := userRepo.Delete().
    Where(orm.User.Id.Equals(123)).
    ReturningAll().
    QueryRow(ctx)
```

### Условия и операторы

#### Базовые операторы

```go
// Равенство
orm.User.Email.Equals("test@example.com")

// Сравнения
orm.User.Age.GreaterThan(18)
orm.User.Age.LessThanOrEqual(65)
orm.User.Balance.Between(100.0, 1000.0)

// IN / NOT IN
orm.User.Status.In([]string{"active", "pending"})
orm.User.Id.NotIn([]int64{1, 2, 3})

// NULL проверки
orm.User.Email.IsNotNull()
orm.User.DeletedAt.IsNull()

// LIKE операторы
orm.User.Name.StartsWith("John")
orm.User.Name.Contains("test")
orm.User.Name.EndsWith("@example.com")
```

#### Логические операторы

```go
// AND (по умолчанию)
orm.User.Age.GreaterThan(18).And(orm.User.Email.IsNotNull())

// OR
orm.User.Status.Equals("active").Or(orm.User.Status.Equals("pending"))

// Сложные условия
orm.User.And(
    orm.User.Age.GreaterThan(18),
    orm.User.Or(
        orm.User.Status.Equals("active"),
        orm.User.Email.IsNotNull(),
    ),
)
```

#### Подзапросы

```go
// EXISTS
orm.User.ExistsOf(
    orm.Post.Select().
        Where(orm.Post.UserId.Equals(orm.User.Id)),
)

// NOT EXISTS
orm.User.NotExistsOf(
    orm.Post.Select().
        Where(orm.Post.UserId.Equals(orm.User.Id)),
)

// Raw SQL
orm.User.ExistsRaw("SELECT 1 FROM posts WHERE user_id = $1", orm.User.Id)
```

### Транзакции

```go
func TransferMoney(ctx context.Context, fromID, toID int64, amount float64) error {
    tx, err := pool.Begin(ctx)
    if err != nil {
        return err
    }
    defer tx.Rollback(ctx)

    // Используем транзакцию
    dbGetter := func(ctx context.Context, op orm.SqlOpType) orm.DB {
        return tx
    }

    userRepo := orm.NewUserRepository(dbGetter)

    // Списываем деньги
    err = userRepo.Update().
        Set(orm.User.Balance.Set(orm.User.Balance.Sub(amount))).
        Where(orm.User.Id.Equals(fromID)).
        Exec(ctx)
    if err != nil {
        return err
    }

    // Добавляем деньги
    err = userRepo.Update().
        Set(orm.User.Balance.Set(orm.User.Balance.Add(amount))).
        Where(orm.User.Id.Equals(toID)).
        Exec(ctx)
    if err != nil {
        return err
    }

    return tx.Commit(ctx)
}
```

## 🎯 Расширенные возможности

### Кастомные кастеры

Для сложных типов данных можно определить кастомные преобразователи:

```go
// Определение кастомного кастера для ULID
func ULIDToString(ulid *Ulid) string {
    if ulid == nil {
        return ""
    }
    return ulid.Id
}

func StringToULID(s string) *Ulid {
    if s == "" {
        return nil
    }
    return &Ulid{Id: s}
}

// Использование в репозитории
userRepo := orm.NewUserRepository(
    dbGetter,
    ULIDToString,  // для поля ulid
    StringToULID,  // для поля ulid
)
```

### Виртуальные поля

Виртуальные поля не существуют в protobuf но присутствуют в SQL:

```protobuf
message User {
  option (sql.sql_table) = {
    virtual_fields: [
      {
        sql_name: "full_name"
        sql_type: {type: TEXT}
        constraints: {constraint: "GENERATED ALWAYS AS (first_name || ' ' || last_name) STORED"}
        is_nullable: false
      },
      {
        sql_name: "created_at"
        sql_type: {type: TIMESTAMPTZ}
        constraints: {default_value: "NOW()"}
        is_nullable: false
      }
    ]
  };
}
```

При работе с виртуальными полями:

```go
// Для вставки/обновления нужно передавать значения виртуальных полей
err := userRepo.Insert(ctx, user,
    orm.User.WithUserCreatedAt(time.Now()),
)
```

### Массивы и сложные типы

```go
// Работа с массивами
user := &proto.User{
    Tags: []string{"tag1", "tag2", "tag3"},
}

// Поиск по массивам
users, err := userRepo.Select().
    Where(orm.User.Tags.Contains("tag1")).
    Query(ctx)

// JSONB поля
preferences := &proto.UserPreferences{
    Theme:     "dark",
    Language:  "en",
}

user := &proto.User{
    Preferences: preferences,
}
```

### OneOf поля

OneOf поля автоматически сериализуются в JSONB:

```go
notification := &proto.Notification{
    Title:   "Welcome",
    Message: "Welcome to our service!",
    DeliveryMethod: &proto.Notification_Email{
        Email: &proto.EmailDelivery{
            RecipientEmail: "user@example.com",
            Subject:        "Welcome",
        },
    },
}

// Поиск по типу oneof
notifications, err := notificationRepo.Select().
    Where(orm.Notification.NotificationType.Equals("email")).
    Query(ctx)
```

### Batch операции

```go
// Массовая вставка
users := []*proto.User{user1, user2, user3}
err := userRepo.InsertBatch(ctx, users)

// Массовое обновление
err := userRepo.UpdateBatch(ctx, users,
    orm.User.Name,
    orm.User.UpdatedAt,
)

// CopyFrom для быстрой вставки
scanners := make([]*orm.UserScanner, len(users))
for i, user := range users {
    scanners[i] = userRepo.ProtoToScanner(user)
}

rowsAffected, err := userRepo.CopyFrom(ctx, db, scanners)
```

## 📚 Примеры

### Полный пример микросервиса

```protobuf
// user.proto
syntax = "proto3";

package user;
import "protopgx/pgx.proto";

message User {
  option (sql.sql_table) = {
    generate: true
    table_name: "users"
    virtual_fields: [
      {
        sql_name: "created_at"
        sql_type: {type: TIMESTAMPTZ}
        constraints: {default_value: "NOW()"}
        is_nullable: false
      },
      {
        sql_name: "updated_at"
        sql_type: {type: TIMESTAMPTZ}
        constraints: {default_value: "NOW()"}
        is_nullable: false
      }
    ]
    constraints: [
      "CONSTRAINT check_email CHECK (email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}$')"
    ]
  };

  int64 id = 1 [(sql.sql_field) = {
    constraints: {primary_key: true}
    sql_type: {type: BIGINT}
  }];

  string email = 2 [(sql.sql_field) = {
    constraints: {unique: true}
    sql_type: {type: TEXT}
  }];

  string first_name = 3 [(sql.sql_field) = {
    sql_type: {type: TEXT}
    constraints: {constraint: "NOT NULL"}
  }];

  string last_name = 4 [(sql.sql_field) = {
    sql_type: {type: TEXT}
    constraints: {constraint: "NOT NULL"}
  }];

  int32 age = 5 [(sql.sql_field) = {
    sql_type: {type: INTEGER}
    constraints: {default_value: "0"}
  }];

  bool is_active = 6 [(sql.sql_field) = {
    sql_type: {type: BOOLEAN}
    constraints: {default_value: "true"}
  }];
}
```

```go
// service/user_service.go
package service

import (
    "context"
    "errors"
    "time"
    "github.com/jackc/pgx/v5/pgxpool"
    "yourproject/generated/orm"
    "yourproject/proto/user"
)

type UserService struct {
    pool *pgxpool.Pool
    repo orm.UserRepository
}

func NewUserService(pool *pgxpool.Pool) *UserService {
    dbGetter := func(ctx context.Context, op orm.SqlOpType) orm.DB {
        return pool
    }

    return &UserService{
        pool: pool,
        repo: orm.NewUserRepository(dbGetter),
    }
}

func (s *UserService) CreateUser(ctx context.Context, req *user.CreateUserRequest) (*user.User, error) {
    // Проверка существования email
    existing, err := s.repo.Select().
        Where(orm.User.Email.Equals(req.Email)).
        QueryRow(ctx)
    if err == nil {
        return nil, errors.New("user already exists")
    }

    newUser := &user.User{
        Email:     req.Email,
        FirstName: req.FirstName,
        LastName:  req.LastName,
        Age:       int32(req.Age),
        IsActive:  true,
    }

    err = s.repo.Insert(ctx, newUser)
    if err != nil {
        return nil, err
    }

    return newUser, nil
}

func (s *UserService) GetUser(ctx context.Context, id int64) (*user.User, error) {
    return s.repo.Select().
        Where(orm.User.Id.Equals(id)).
        QueryRow(ctx)
}

func (s *UserService) ListUsers(ctx context.Context, req *user.ListUsersRequest) ([]*user.User, error) {
    query := s.repo.Select()

    if req.Search != "" {
        query = query.Where(
            orm.User.Or(
                orm.User.FirstName.Contains(req.Search),
                orm.User.LastName.Contains(req.Search),
                orm.User.Email.Contains(req.Search),
            ),
        )
    }

    if req.MinAge > 0 {
        query = query.Where(orm.User.Age.GreaterThanOrEqual(int32(req.MinAge)))
    }

    if req.MaxAge > 0 {
        query = query.Where(orm.User.Age.LessThanOrEqual(int32(req.MaxAge)))
    }

    if req.ActiveOnly {
        query = query.Where(orm.User.IsActive.IsTrue())
    }

    query = query.
        OrderByASC(orm.User.LastName, orm.User.FirstName).
        Limit(int(req.Limit)).
        Offset(int(req.Offset))

    return query.Query(ctx)
}

func (s *UserService) UpdateUser(ctx context.Context, id int64, req *user.UpdateUserRequest) (*user.User, error) {
    updates := []orm.ValueSetter[orm.UserField]{}

    if req.FirstName != nil {
        updates = append(updates, orm.User.FirstName.Set(*req.FirstName))
    }
    if req.LastName != nil {
        updates = append(updates, orm.User.LastName.Set(*req.LastName))
    }
    if req.Age != nil {
        updates = append(updates, orm.User.Age.Set(int32(*req.Age)))
    }
    if req.IsActive != nil {
        updates = append(updates, orm.User.IsActive.Set(*req.IsActive))
    }

    // Всегда обновляем updated_at
    updates = append(updates, orm.User.UpdatedAt.Set(time.Now()))

    return s.repo.Update().
        Set(updates...).
        Where(orm.User.Id.Equals(id)).
        ReturningAll().
        QueryRow(ctx)
}

func (s *UserService) DeleteUser(ctx context.Context, id int64) error {
    return s.repo.Delete().
        Where(orm.User.Id.Equals(id)).
        Exec(ctx)
}
```

## 📖 API Reference

### Интерфейсы

#### TableI
Основной интерфейс таблицы:

```go
type TableI[F fieldAlias, T targeter[F]] interface {
    AllFields() []F
    AllFieldsExcept(field ...F) []F
    Name() string
    NewScanner() T
    Select(field ...F) *SelectQuery[F]
    Select1() *SelectQuery[F]
    SelectAll() *SelectQuery[F]
    Insert() *InsertQuery[F]
    Update() *UpdateQuery[F]
    Delete() *DeleteQuery[F]
    Query(ctx context.Context, db DB, query ormQuery) ([]T, error)
    QueryRow(ctx context.Context, db DB, query ormQuery) (T, error)
    Execute(ctx context.Context, db DB, query ormQuery) (int64, error)
}
```

#### Repository
Интерфейс репозитория:

```go
type ProtoRepository[F fieldAlias, T targeter[F], P proto.Message] interface {
    Insert(ctx context.Context, entity P, opts ...ProtoCallOption[F, T, P]) error
    Update(ctx context.Context, entity P, opts ...ProtoCallOption[F, T, P]) error
    Delete(ctx context.Context, entity P, opts ...ProtoCallOption[F, T, P]) error
    Select() *SelectQuery[F]
    // ... другие методы
}
```

### Операторы

#### CommonOperator
Базовые операторы для всех типов:

```go
Equals(value any) Clause[F]
NotEquals(value any) Clause[F]
In(values []any) Clause[F]
NotIn(values []any) Clause[F]
IsNull() Clause[F]
IsNotNull() Clause[F]
```

#### ScalarOperator
Операторы для скалярных типов:

```go
GreaterThan(value any) Clause[F]
GreaterThanOrEqual(value any) Clause[F]
LessThan(value any) Clause[F]
LessThanOrEqual(value any) Clause[F]
Between(min, max any) Clause[F]
```

#### LikeOperator
Операторы для строк:

```go
Contains(value string) Clause[F]
StartsWith(value string) Clause[F]
EndsWith(value string) Clause[F]
Like(pattern string) Clause[F]
ILike(pattern string) Clause[F]
```

### Типы данных

#### SQL типы и их PGX аналоги:

| Proto тип | SQL тип | PGX тип |
|-----------|---------|---------|
| string | TEXT | string |
| int32 | INTEGER | int32 |
| int64 | BIGINT | int64 |
| float | REAL | float32 |
| double | DOUBLE_PRECISION | float64 |
| bool | BOOLEAN | bool |
| google.protobuf.Timestamp | TIMESTAMPTZ | time.Time |
| repeated T | T[] | []T |
| message | JSONB | pgtype.JSONB |

## 🤝 Вклад в проект

### Разработка

```bash
# Клонирование репозитория
git clone https://github.com/yaroher/protoc-gen-pgx-orm.git
cd protoc-gen-pgx-orm

# Установка зависимостей
go mod download

# Запуск тестов
make test

# Генерация тестового кода
make build-test

# Сборка плагина
make build
```

### Тестирование

```bash
# Запуск всех тестов
go test ./...

# Запуск тестов с покрытием
go test -cover ./...

# Запуск бенчмарков
go test -bench=. ./...
```

## 📄 Лицензия

MIT License - см. файл LICENSE для деталей.

## 🔗 Ссылки

- [Protocol Buffers](https://developers.google.com/protocol-buffers)
- [PGX v5](https://github.com/jackc/pgx)
- [PostgreSQL](https://www.postgresql.org/)

## 🆘 Поддержка

Если у вас есть вопросы или проблемы:

1. Проверьте [Issues](https://github.com/yaroher/protoc-gen-pgx-orm/issues)
2. Создайте новый Issue с подробным описанием
3. Приложите минимальный воспроизводимый пример

---

**protoc-gen-pgx-orm** - мощный инструмент для автоматизации работы с базами данных в Go проектах, использующих Protocol Buffers.