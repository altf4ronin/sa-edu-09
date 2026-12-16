# EDU-09 · Диаграммы ОМ-2

## C1. Границы модуля и участники · лист 1 PDF

```mermaid
flowchart LR
    T["Тьютор"]
    CAB["Кабинет тьютора<br/>список и история"]
    O["Учебный офис / руководитель"]
    LMS["LMS<br/>оценки, задания, дедлайны"]
    ATT["Учёт посещаемости<br/>пропуски занятий"]
    N["Сервис уведомлений"]
    S["Студент"]

    MOD["Модуль раннего выявления риска<br/>Объяснимые правила<br/>Уровень риска<br/>История помощи"]

    T -->|Manual| CAB
    CAB -->|"Sync · риски, действия"| MOD
    O -->|"Sync · сводка"| MOD
    MOD -->|"Batch · задания, оценки"| LMS
    MOD -->|"Batch · посещения"| ATT
    MOD -->|"Async · предложение"| N
    N -->|Async| S
```

## C2-A. Пересчёт внутри приложения · лист 2 PDF

```mermaid
flowchart LR
    T["Тьютор"]
    CAB["Кабинет тьютора<br/>список и история"]
    O["Учебный офис / руководитель"]
    LMS["LMS<br/>оценки, задания, дедлайны"]
    ATT["Учёт посещаемости<br/>пропуски занятий"]
    N["Сервис уведомлений"]
    S["Студент"]

    subgraph MOD["Граница модуля"]
        APP["Приложение<br/>API кабинета и отчётов<br/>Импорт раз в сутки<br/>Расчёт по правилам"]
        DB["БД модуля<br/>данные и аудит"]
        APP -->|Sync| DB
    end

    T -->|Manual| CAB
    CAB -->|"Sync · риски, действия"| APP
    O -->|"Sync · сводка"| APP
    APP -->|"Batch · задания, оценки"| LMS
    APP -->|"Batch · посещения"| ATT
    APP -->|"Async · предложение"| N
    N -->|Async| S
```

## C2-B. Отдельный обработчик пересчёта · лист 3 PDF

```mermaid
flowchart LR
    T["Тьютор"]
    CAB["Кабинет тьютора<br/>список и история"]
    O["Учебный офис / руководитель"]
    LMS["LMS<br/>оценки, задания, дедлайны"]
    ATT["Учёт посещаемости<br/>пропуски занятий"]
    N["Сервис уведомлений"]
    S["Студент"]

    subgraph MOD["Граница модуля"]
        JOB["Обработчик<br/>импорт, пересчёт"]
        APP["Приложение<br/>API и отчётность"]
        DB["БД модуля<br/>данные и аудит"]
        JOB -->|Sync| DB
        APP -->|Sync| DB
    end

    T -->|Manual| CAB
    CAB -->|"Sync · риски, действия"| APP
    O -->|"Sync · сводка"| APP
    JOB -->|"Batch · задания, оценки"| LMS
    JOB -->|"Batch · посещения"| ATT
    APP -->|"Async · предложение"| N
    N -->|Async| S
```

## Суточный расчёт предупреждения · лист 6 PDF

```mermaid
sequenceDiagram
    participant LMS as LMS
    participant ATT as Посещаемость
    participant APP as Приложение
    participant DB as БД модуля
    APP->>APP: 1.1 Batch · суточный запуск (programId, period)
    APP->>LMS: 1.2 Batch · запрос заданий, оценок и сроков
    LMS-->>APP: 1.3 studentId, courseId, assignmentId, dueAt,<br/>status, submittedAt, оценки
    APP->>ATT: 1.4 Batch · запрос посещаемости (programId, period)
    alt Данные доступны
        ATT-->>APP: 1.5 studentId, courseId, дата занятия, отметка
    else Источник посещаемости недоступен
        ATT-->>APP: 1.6 Ошибка либо тайм-аут
        APP->>APP: 1.7 Отметить неполноту и сохранить<br/>дату последних данных
    end
    APP->>DB: 1.8 Sync · получить открытый случай и историю<br/>сигналов по студенту и курсу
    DB-->>APP: 1.9 warningId, status, ruleCode,<br/>обработанные assignmentId
    APP->>APP: 1.10 Две просрочки по R-02.<br/>Сопоставить сигналы с историей
    APP->>DB: 1.11 Sync · опубликовать карточку, сигналы, уровень, дату и<br/>полноту данных одной транзакцией
    DB-->>APP: 1.12 Результат пересчёта сохранён
```

## От предупреждения до результата контакта · лист 7 PDF

```mermaid
sequenceDiagram
    actor T as Тьютор
    actor S as Студент
    participant CAB as Кабинет
    participant APP as Приложение
    participant DB as БД модуля
    T->>CAB: 2.1 Manual · открыть список предупреждений
    CAB->>APP: 2.2 Sync · запрос списка по сеансу тьютора
    APP->>DB: 2.3 Sync · прочитать риски закреплённых<br/>студентов и записать аудит
    DB-->>APP: 2.4 warningId, причины, уровень, дата, полнота
    APP-->>CAB: 2.5 Список рисков закреплённых студентов
    CAB-->>T: 2.6 Показать причины риска и дату обновления
    alt Предупреждение актуально
        T->>S: 2.7 Manual · личный звонок или сообщение<br/>с предложением помощи
        T->>CAB: 2.8 Manual · внести способ связи и результат
        CAB->>APP: 2.9 Sync · сохранить (warningId, канал, результат)
        APP->>DB: 2.10 Sync · проверить доступ,<br/>записать действие и аудит
        DB-->>APP: 2.11 Действие сохранено
        APP-->>CAB: 2.12 Подтверждение для истории сопровождения
    else Тьютор считает предупреждение неактуальным
        T->>CAB: 2.13 Manual · закрыть карточку и ввести причину
        CAB->>APP: 2.14 Sync · передать warningId и причину закрытия
        APP->>DB: 2.15 Sync · проверить доступ, сохранить статус,<br/>тьютора, время, причину и аудит
        DB-->>APP: 2.16 Закрытие сохранено
        APP-->>CAB: 2.17 Подтверждение и новый статус для тьютора
    end
```

## Сущности и связи ключевого процесса · лист 9 PDF

```mermaid
erDiagram
    direction LR
    COURSE ||--o{ ASSIGNMENT : ""
    COURSE ||--o{ ENROLLMENT : ""
    STUDENT ||--o{ ENROLLMENT : ""
    TUTOR ||--o{ ENROLLMENT : ""
    ASSIGNMENT ||--o{ ASSIGNMENT_PROGRESS : ""
    ENROLLMENT ||--o{ ASSIGNMENT_PROGRESS : ""
    ENROLLMENT ||--o{ WARNING : ""
    TUTOR o|--o{ WARNING : ""
    ASSIGNMENT_PROGRESS ||--o{ WARNING_SIGNAL : ""
    WARNING ||--|{ WARNING_SIGNAL : ""
    WARNING ||--o{ TUTOR_ACTION : ""
    TUTOR ||--o{ TUTOR_ACTION : ""
    WARNING ||--o{ AUDIT_EVENT : ""
    TUTOR ||--o{ AUDIT_EVENT : ""
```
