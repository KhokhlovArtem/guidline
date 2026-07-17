# Стандарт оформления Python-скриптов

Стандарт применяется к скриптам автоматизации, интеграциям и пакетной обработке данных. Код, комментарии, имена и сообщения в `.py` пишутся на английском языке. Файлы сохраняются в UTF-8.

## Обязательные правила

1. Поддерживайте Python 3.11 или более новую явно указанную версию проекта.
2. Начинайте исполняемый скрипт с docstring: назначение, требования, побочные эффекты и способ отката.
3. Используйте `pathlib.Path`, аннотации типов и `logging` вместо строковых путей, неявных типов и `print`.
4. Разделяйте получение входных параметров, проверку, бизнес-логику и точку входа `main()`.
5. Обрабатывайте ожидаемые ошибки явно; не используйте `except Exception: pass` и не скрывайте исключения.
6. Скрипт должен возвращать код `0` при успехе и ненулевой код при ошибке.
7. Не включайте секреты, токены, пароли, строки подключения или персональные данные в исходный код, лог и текст исключений.

## Структура проекта

Для поддерживаемого скрипта используйте минимальную структуру:

```text
project/
  pyproject.toml
  src/
    project_name/
      __init__.py
      cli.py
  tests/
    test_cli.py
  .env.example
  README.md
```

Зависимости, настройки линтера и тестов хранятся в `pyproject.toml`. Для новых проектов используйте `ruff` для форматирования и статического анализа, а `pytest` для тестов. Перед изменением общей конфигурации следуйте уже принятому в проекте инструментарию.

## Конфигурация и секреты

Не читайте `.env` напрямую из кода и не добавляйте его в Git. Среда выполнения должна загрузить локальную конфигурацию до старта процесса; приложение получает значения только через `os.getenv`. Файл `.env.example` содержит имена переменных и безопасные примеры, но не реальные секреты.

```python
import os


def require_environment_variable(name: str) -> str:
    value = os.getenv(name)
    if not value:
        raise RuntimeError(f"Required environment variable is not set: {name}")
    return value


api_url = os.getenv("SERVICE_API_URL", "https://example.invalid")
api_token = require_environment_variable("SERVICE_API_TOKEN")
```

Не выводите `api_token` и не добавляйте его в объект исключения. Для не секретных параметров используйте аргументы командной строки с понятными значениями по умолчанию; секреты не должны быть аргументами командной строки, так как они видны в списке процессов.

## Логирование и ошибки

Настраивайте логирование один раз в точке входа. Сообщения должны описывать операцию и ее результат, но не содержать конфигурацию целиком. Используйте `logger.exception` только в верхнем обработчике ошибок, чтобы сохранить traceback для диагностики.

```python
import logging
from pathlib import Path


def configure_logging(log_file: Path, verbose: bool) -> None:
    log_file.parent.mkdir(parents=True, exist_ok=True)
    logging.basicConfig(
        level=logging.DEBUG if verbose else logging.INFO,
        format="%(asctime)s %(levelname)s %(name)s: %(message)s",
        handlers=[logging.FileHandler(log_file, encoding="utf-8"), logging.StreamHandler()],
    )
```

Не перехватывайте `KeyboardInterrupt`: пользователь должен иметь возможность остановить процесс. При обработке ожидаемой ошибки добавляйте контекст через `raise ... from error`, чтобы сохранить исходную причину.

```python
try:
    payload = response.json()
except ValueError as error:
    raise RuntimeError("Service returned invalid JSON.") from error
```

## Каркас скрипта

```python
"""Synchronize approved records with a remote service.

Requires SERVICE_API_TOKEN in the process environment.
The operation is idempotent: an existing record is updated by its external ID.
"""

from __future__ import annotations

import argparse
import logging
import sys
from pathlib import Path

LOGGER = logging.getLogger(__name__)


def configure_logging(log_file: Path, verbose: bool) -> None:
    log_file.parent.mkdir(parents=True, exist_ok=True)
    logging.basicConfig(
        level=logging.DEBUG if verbose else logging.INFO,
        format="%(asctime)s %(levelname)s %(name)s: %(message)s",
        handlers=[logging.FileHandler(log_file, encoding="utf-8"), logging.StreamHandler()],
    )


def parse_arguments() -> argparse.Namespace:
    parser = argparse.ArgumentParser(description="Synchronize approved records.")
    parser.add_argument("--input", type=Path, required=True, help="Path to the input file.")
    parser.add_argument("--dry-run", action="store_true", help="Validate without changing data.")
    parser.add_argument("--verbose", action="store_true", help="Enable debug logging.")
    return parser.parse_args()


def validate_input(input_path: Path) -> None:
    if not input_path.is_file():
        raise FileNotFoundError(f"Input file does not exist: {input_path}")


def synchronize(input_path: Path, dry_run: bool) -> int:
    # Validate records before changing external state.
    records_processed = 0
    if dry_run:
        LOGGER.info("Dry run completed; no records were changed.")
        return records_processed

    # Perform idempotent create-or-update operations here.
    return records_processed


def main() -> int:
    arguments = parse_arguments()
    configure_logging(Path("logs") / "synchronize.log", arguments.verbose)
    validate_input(arguments.input)
    processed = synchronize(arguments.input, arguments.dry_run)
    LOGGER.info("Operation completed. Records processed: %d", processed)
    return 0


if __name__ == "__main__":
    try:
        raise SystemExit(main())
    except (FileNotFoundError, RuntimeError, ValueError) as error:
        LOGGER.error("Operation failed: %s", error)
        raise SystemExit(1) from error
    except Exception:
        LOGGER.exception("Unexpected operation failure.")
        raise SystemExit(1)
```

## Идемпотентность и безопасность

- Используйте стабильный внешний идентификатор для операций create-or-update и защищайте его уникальным ограничением на стороне хранилища.
- Для файлов сначала создавайте результат во временном файле в том же каталоге, затем атомарно заменяйте целевой через `Path.replace()`.
- Для сетевых вызовов задавайте явный timeout, ограничивайте повторы только временными ошибками и применяйте экспоненциальную задержку.
- Перед массовым или разрушающим действием добавляйте `--dry-run`, ограничение области обработки и явное подтверждение, если операция не предназначена для автоматического запуска.
- Проверяйте повторный запуск, пустой ввод, некорректные данные, недоступность сети и частичный сбой.

## Перед запуском

- Выполните `ruff check .`, `ruff format --check .` и `pytest` согласно настройкам проекта.
- Запустите сначала на тестовых данных и с `--dry-run`, если сценарий это поддерживает.
- Проверьте код возврата, содержимое логов и отсутствие секретов в выводе.
