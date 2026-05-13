# Проект базы данных: турниры по настольному теннису

## Описание

Проект представляет собой JavaFX-приложение для проведения турниров по настольному теннису. Приложение взаимодействует с реляционной базой данных PostgreSQL через JDBC без использования ORM и фреймворков.

Приложение позволяет:

- выбирать турнир по дням недели;
- регистрировать игроков;
- проверять рейтинг игрока;
- запускать турнир;
- создавать матчи между участниками;
- вводить и сохранять счёт матча;
- определять победителя;
- обновлять статистику игроков;
- сохранять данные в PostgreSQL;
- восстанавливать участников, матчи, счёт и статистику после перезапуска приложения.

## Используемые технологии

- Java
- JavaFX
- JDBC
- PostgreSQL
- DBeaver
- NetBeans
- VirtualBox / РЕД ОС для проверки во второй ОС

## Структура базы данных

База данных содержит 5 связанных таблиц:

| Таблица | Назначение |
|---|---|
| `players` | Игроки |
| `tournaments` | Турниры |
| `tournament_players` | Участники турниров |
| `matches` | Матчи |
| `player_stats` | Статистика игроков |

Связь многие-ко-многим между игроками и турнирами реализована через таблицу `tournament_players`.

## Структура репозитория

```text
.
├── src/                                # Исходный код Java-приложения
├── sql/
│   ├── 01_create_tables_postgresql.sql # Создание таблиц PostgreSQL
│   ├── 02_insert_test_data_postgresql.sql # Тестовое заполнение
│   ├── 03_test_constraints_postgresql.sql # Проверка ограничений
│   └── 04_create_user_postgresql.sql   # Создание пользователя БД
├── config/
│   └── db.example.properties           # Пример файла настроек подключения
├── docs/
│   ├── DEPLOYMENT.md                   # Инструкция развёртывания
│   ├── TESTING_PLAN.md                 # План тестирования
│   └── GITHUB_UPLOAD_STEPS.md          # Загрузка через веб-интерфейс GitHub
├── scripts/
│   └── run_redos.sh                    # Пример запуска в РЕД ОС
├── README.md
└── .gitignore
```

## Развёртывание базы данных PostgreSQL

1. Создать базу данных:

```sql
CREATE DATABASE table_tennis_db;
```

2. Выполнить скрипт создания таблиц:

```text
sql/01_create_tables_postgresql.sql
```

3. Выполнить скрипт тестового заполнения:

```text
sql/02_insert_test_data_postgresql.sql
```

4. При необходимости выполнить скрипт проверки ограничений:

```text
sql/03_test_constraints_postgresql.sql
```

Запросы из `03_test_constraints_postgresql.sql` должны выполняться по одному. Они специально вызывают ошибки, чтобы проверить ограничения БД.

## Настройка подключения

Создать файл `db.properties` в корне проекта. Пример находится в:

```text
config/db.example.properties
```

Пример содержимого:

```properties
db.type=postgresql
db.host=localhost
db.port=5432
db.name=table_tennis_db
db.user=tennis_user
db.password=your_password
```

Файл `db.properties` добавлен в `.gitignore`, потому что содержит пароль.

## Запуск приложения

### Windows

1. Открыть проект в NetBeans.
2. Убедиться, что добавлен PostgreSQL JDBC Driver.
3. Создать `db.properties` в корне проекта.
4. Выполнить `Clean and Build`.
5. Запустить приложение из IDE или через JAR-файл.

### РЕД ОС / Linux

Пример запуска:

```bash
java --module-path /usr/lib/jvm/openjfx \
--add-modules javafx.controls,javafx.graphics,javafx.fxml,javafx.media \
-jar project2.jar
```

Также можно использовать скрипт:

```bash
scripts/run_redos.sh
```

## Проверенные сценарии

- запуск приложения;
- подключение к БД;
- выбор турнира;
- регистрация игрока;
- запрет повторной регистрации;
- начало турнира;
- создание матчей;
- ввод корректного счёта;
- запрет некорректного счёта;
- завершение турнира;
- восстановление данных после перезапуска;
- запуск приложения в Windows и РЕД ОС.

## Автор

Акимов Мир
