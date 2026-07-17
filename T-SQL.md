# Стандарт оформления T-SQL-скриптов

Этот стандарт предназначен для миграций, исправлений данных и административных скриптов SQL Server. Комментарии и сообщения конкретного скрипта пишутся на английском языке и используют ASCII-символы.

### Обязательные правила

1. В начале скрипта укажите назначение, автора, дату, версию, зависимости и план отката.
2. Все настраиваемые значения объявляйте в одном блоке в начале скрипта.
3. Квалифицируйте объекты схемой: `dbo.Users`, а не `Users`.
4. Для изменяющих данные операций используйте `TRY...CATCH`, явную транзакцию и `SET XACT_ABORT ON`.
5. В `CATCH` выполняйте откат только при `@@TRANCOUNT > 0`, затем повторно выбрасывайте исходную ошибку через `THROW`.
6. Проверяйте предусловия до открытия транзакции: версию сервера, права, существование объектов и ожидаемое состояние данных.
7. Не записывайте секреты и персональные данные в `PRINT`, таблицы логов или сообщения ошибок.

### Каркас скрипта

```sql
-- =============================================================================
-- SCRIPT: Archive inactive users
-- PURPOSE: Move inactive users to the archive table.
-- REQUIREMENTS: SQL Server 2016+, backup completed, dbo.Users exists.
-- ROLLBACK: Restore the backup or move rows from dbo.UserArchive.
-- AUTHOR: Team
-- VERSION: 1.0
-- =============================================================================

SET NOCOUNT ON;
SET XACT_ABORT ON;

-- =============================================================================
-- CONFIGURATION
-- =============================================================================
DECLARE @ArchiveBefore date = '2024-01-01';
DECLARE @BatchSize int = 1000;
DECLARE @DebugMode bit = 0;

-- =============================================================================
-- VARIABLES AND PRECONDITIONS
-- =============================================================================
DECLARE @StartTime datetime2(0) = SYSDATETIME();
DECLARE @RowsAffected int = 0;

IF @BatchSize <= 0
    THROW 50000, 'BatchSize must be greater than zero.', 1;

IF OBJECT_ID(N'dbo.Users', N'U') IS NULL
    THROW 50000, 'Required table dbo.Users does not exist.', 1;

IF OBJECT_ID(N'dbo.UserArchive', N'U') IS NULL
    THROW 50000, 'Required table dbo.UserArchive does not exist.', 1;

-- =============================================================================
-- MAIN OPERATION
-- =============================================================================
BEGIN TRY
    BEGIN TRANSACTION;

    INSERT INTO dbo.UserArchive (UserId, UserName, ArchivedAt)
    SELECT TOP (@BatchSize) u.UserId, u.UserName, SYSDATETIME()
    FROM dbo.Users AS u
    WHERE u.LastLoginDate < @ArchiveBefore
      AND NOT EXISTS (
          SELECT 1
          FROM dbo.UserArchive AS a
          WHERE a.UserId = u.UserId
      )
    ORDER BY u.UserId;

    SET @RowsAffected = @@ROWCOUNT;

    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0
        ROLLBACK TRANSACTION;

    THROW;
END CATCH;

IF @DebugMode = 1
    PRINT CONCAT('Completed. Rows affected: ', @RowsAffected,
                 '. Duration seconds: ', DATEDIFF(SECOND, @StartTime, SYSDATETIME()), '.');
```

### Идемпотентность и конкуренция

Повторный запуск должен приводить к предсказуемому результату. Не используйте `MERGE` как шаблон по умолчанию: у него есть известные проблемы в SQL Server. Предпочитайте явные `UPDATE` и `INSERT` в одной транзакции. Для защиты от параллельных запусков обеспечьте уникальный индекс на бизнес-ключе и при необходимости используйте подходящий уровень изоляции или блокировки.

```sql
BEGIN TRANSACTION;

UPDATE t
SET t.DisplayName = s.DisplayName
FROM dbo.Target AS t
INNER JOIN dbo.Source AS s ON s.BusinessKey = t.BusinessKey;

INSERT INTO dbo.Target (BusinessKey, DisplayName)
SELECT s.BusinessKey, s.DisplayName
FROM dbo.Source AS s
WHERE NOT EXISTS (
    SELECT 1
    FROM dbo.Target AS t WITH (UPDLOCK, HOLDLOCK)
    WHERE t.BusinessKey = s.BusinessKey
);

COMMIT TRANSACTION;
```

Проверяйте этот сценарий на параллельных запусках. Блокировки выбирайте осознанно с учетом нагрузки и существующих индексов.

### Логирование выполнения

Таблицу и процедуру логирования размещайте в отдельных batch. Время начала передавайте явно: процедура не имеет доступа к локальным переменным вызывающего скрипта.

```sql
IF OBJECT_ID(N'dbo.ScriptExecutionLog', N'U') IS NULL
BEGIN
    CREATE TABLE dbo.ScriptExecutionLog (
        LogId bigint IDENTITY(1, 1) NOT NULL PRIMARY KEY,
        ScriptName nvarchar(255) NOT NULL,
        StartTime datetime2(0) NOT NULL,
        EndTime datetime2(0) NOT NULL,
        RowsAffected int NULL,
        Status varchar(16) NOT NULL,
        ErrorMessage nvarchar(2048) NULL
    );
END;
GO

CREATE OR ALTER PROCEDURE dbo.WriteScriptExecutionLog
    @ScriptName nvarchar(255),
    @StartTime datetime2(0),
    @Status varchar(16),
    @RowsAffected int = NULL,
    @ErrorMessage nvarchar(2048) = NULL
AS
BEGIN
    SET NOCOUNT ON;

    INSERT INTO dbo.ScriptExecutionLog
        (ScriptName, StartTime, EndTime, RowsAffected, Status, ErrorMessage)
    VALUES
        (@ScriptName, @StartTime, SYSDATETIME(), @RowsAffected, @Status, @ErrorMessage);
END;
GO
```

Для одноразовых миграций не создавайте таблицу логов без необходимости: достаточно вывода числа обработанных строк и фиксации запуска в системе развёртывания.

### Перед запуском

- Проверьте backup и план отката на тестовой базе.
- Выполните `SELECT` с тем же условием и зафиксируйте ожидаемое число строк.
- Для больших наборов обрабатывайте данные пакетами с детерминированным порядком.
- Не оставляйте тестовые `DELETE`, `UPDATE` или `DROP` без явного условия и проверки результата.
