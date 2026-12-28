# CampusBooking

Учебный Java-проект: поиск и бронирование университетских аудиторий с учётом расписания и уже созданных броней. Брони хранятся только в памяти.

## Правила подбора

| Тип | Подходящее помещение | Вместимость |
|---|---|---|
| `LECTURE` | Лекционная аудитория с проектором | не меньше числа участников |
| `EXAM` | Лекционная аудитория | не меньше двух мест на участника |
| `LAB` | Компьютерный класс | не меньше числа участников |
| `HYBRID` | Не компьютерный класс, есть проектор и видеосистема | не меньше числа участников |

Из свободных подходящих комнат выбирается самая маленькая. Интервалы полуоткрытые `[начало, конец)`: занятия 10:00–11:00 и 11:00–12:00 не пересекаются.

## Паттерны

- **Strategy**: `RoomSelectionStrategy` и реализации `LectureStrategy`, `ExamStrategy`, `LabStrategy`, `HybridStrategy`.
- **Adapter**: `ScheduleProvider` и реализации `LegacyScheduleAdapter`, `ModernScheduleAdapter`.
- **Observer**: `BookingListener` и реализации `ConsoleNotificationListener`, `FileLogListener`. Оба подписчика выводят сообщения в консоль.

`ReceiptFormatter` намеренно оставлен простым классом.

## Структура

```text
src/main/java/ru/edu/campus/
  App.java       сборка и демонстрация
  data/          шесть демонстрационных аудиторий
  external/      API расписания (считаются сторонними, не изменяются)
  model/         записи и перечисления
  service/       бронирование, стратегии, адаптеры, подписчики, квитанция
src/test/java/   тесты JUnit 5
scripts/         сборка и запуск без Maven
```

## Запуск

Нужен JDK 17 или новее. Команды выполняются из корня проекта.

Тесты (Maven 3.9+, при первом запуске нужен интернет):

```bash
mvn test
```

Демонстрация через Maven:

```bash
mvn -q -DskipTests package
java -cp target/classes ru.edu.campus.App
```

Демонстрация без Maven (тесты эти скрипты не запускают):

```bash
sh scripts/run.sh      # Linux/macOS
scripts\run.bat        # Windows
```

`App` бронирует LECTURE, EXAM и LAB, используя Modern API, и печатает уведомления и квитанции. HYBRID в демонстрацию не входит, его проверяют тесты.

## Выбор источника расписания

Источник задаётся в `App` при создании сервиса:

```java
new BookingService(DemoData.rooms(), new ModernScheduleAdapter(new ModernTimetableApi()));
new BookingService(DemoData.rooms(), new LegacyScheduleAdapter(new LegacyTimetableApi()));
```

## Расширение

- Новый тип занятия: значение в `EventType`, реализация `RoomSelectionStrategy` и регистрация в конструкторе `BookingService`.
- Новый источник расписания: реализация `ScheduleProvider`.
- Новый подписчик: реализация `BookingListener` и вызов `addListener()`.

## Демонстрационные данные

Занятые интервалы 1 декабря 2026 года одинаковы в обоих API:

| Аудитория | Занята |
|---|---|
| A101 | 09:00–10:30 |
| A102 | 11:00–12:00 |
| E201 | 14:00–15:00 |
| B201 | 10:00–11:00 |

Для других дат внешнее расписание пустое.
