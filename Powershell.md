# Стандарт оформления PowerShell-скриптов

Стандарт применяется к административным и автоматизационным скриптам. Документация может быть русскоязычной; комментарии, идентификаторы и сообщения в `.ps1` должны быть на английском и состоять из ASCII-символов. Файлы скриптов сохраняются в UTF-8 with BOM для совместимости с Windows PowerShell 5.1.

### Обязательные правила

1. В начале файла разместите комментарий с назначением, требованиями, возможными изменениями и способом отката.
2. Используйте `[CmdletBinding(SupportsShouldProcess)]`, параметры и `Set-StrictMode -Version Latest`.
3. После инициализации задайте `$ErrorActionPreference = 'Stop'`; `-ErrorAction SilentlyContinue` допускается только с немедленной явной проверкой результата.
4. Все изменяемые настройки держите в параметрах, `.env` или `config.json`, а не внутри основной логики.
5. Перед изменениями проверяйте права, доступность ресурсов и входные данные. При ошибке пишите понятную запись в лог и завершайтесь с ненулевым кодом.
6. Скрипт должен быть идемпотентным и использовать `ShouldProcess` для разрушающих операций.
7. Никогда не записывайте пароли, токены, строки подключения и персональные данные в лог или консоль.

### Конфигурация и секреты

Репозиторий содержит только `.env.example` без секретов. Локальные `.env` файлы исключаются через `.gitignore`. Приоритет значений: `.env` > `config.json` > значение по умолчанию. Значения из `.env` не выводятся при диагностике.

```powershell
function Import-EnvFile {
    [CmdletBinding()]
    param([Parameter(Mandatory)][string]$Path)

    if (-not (Test-Path -LiteralPath $Path -PathType Leaf)) {
        return @{}
    }

    $values = @{}
    foreach ($line in [System.IO.File]::ReadLines((Resolve-Path -LiteralPath $Path))) {
        $trimmed = $line.Trim()
        if ([string]::IsNullOrWhiteSpace($trimmed) -or $trimmed.StartsWith('#')) {
            continue
        }

        $separator = $trimmed.IndexOf('=')
        if ($separator -lt 1) {
            throw "Invalid .env entry: expected KEY=value."
        }

        $key = $trimmed.Substring(0, $separator).Trim()
        $value = $trimmed.Substring($separator + 1).Trim()
        if ($key -notmatch '^[A-Za-z_][A-Za-z0-9_]*$') {
            throw "Invalid .env key: $key"
        }
        if ($values.ContainsKey($key)) {
            throw "Duplicate .env key: $key"
        }

        if ($value.Length -ge 2 -and (
            ($value.StartsWith('"') -and $value.EndsWith('"')) -or
            ($value.StartsWith("'") -and $value.EndsWith("'")))) {
            $value = $value.Substring(1, $value.Length - 2)
        }
        $values[$key] = $value
    }

    return $values
}

function Get-ConfigValue {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)][hashtable]$EnvironmentValues,
        [Parameter(Mandatory)][pscustomobject]$Config,
        [Parameter(Mandatory)][string]$Name,
        [AllowNull()]$DefaultValue
    )

    if ($EnvironmentValues.ContainsKey($Name)) {
        return $EnvironmentValues[$Name]
    }
    if ($null -ne $Config -and $null -ne $Config.PSObject.Properties[$Name]) {
        return $Config.$Name
    }
    return $DefaultValue
}
```

Пустое значение `KEY=` допустимо. Значения с начальными и конечными пробелами заключайте в одинарные или двойные кавычки. Многострочные значения и подстановки переменных в `.env` не поддерживаются: для них используйте защищенное хранилище секретов.

### Логирование

Лог записывается в `$env:USERPROFILE\powershell-script-logs` с именем `yyyy-MM-dd_HH-mm-ss_operation.log`. Создавайте каталог до первой записи.

```powershell
function Write-Log {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory)][ValidateSet('INFO', 'WARN', 'ERROR', 'SUCCESS')][string]$Level,
        [Parameter(Mandatory)][string]$Message,
        [Parameter(Mandatory)][string]$Path
    )

    $entry = '[{0}] {1}: {2}' -f (Get-Date -Format 'yyyy-MM-dd HH:mm:ss'), $Level, $Message
    Add-Content -LiteralPath $Path -Value $entry -Encoding utf8
    Write-Host $entry
}
```

Передайте в `Write-Log` только безопасные, уже очищенные от секретов сообщения. Для ошибки логируйте контекст операции, а не весь объект исключения, если он может включать конфигурацию.

### Каркас скрипта

```powershell
<#
.SYNOPSIS
    Creates local users from a configured source.
.NOTES
    Requires administrator privileges. Changes can be reverted by removing created users.
#>
[CmdletBinding(SupportsShouldProcess)]
param(
    [string]$EnvFile = (Join-Path $PSScriptRoot '.env'),
    [string]$ConfigFile = (Join-Path $PSScriptRoot 'config.json')
)

Set-StrictMode -Version Latest
$ErrorActionPreference = 'Stop'

$logDirectory = Join-Path $env:USERPROFILE 'powershell-script-logs'
New-Item -ItemType Directory -Path $logDirectory -Force | Out-Null
$logFile = Join-Path $logDirectory ('{0}_create-local-user.log' -f (Get-Date -Format 'yyyy-MM-dd_HH-mm-ss'))

try {
    $environmentValues = Import-EnvFile -Path $EnvFile
    $config = if (Test-Path -LiteralPath $ConfigFile -PathType Leaf) {
        Get-Content -LiteralPath $ConfigFile -Raw | ConvertFrom-Json
    } else {
        [pscustomobject]@{}
    }

    # Validate prerequisites and input before changing system state.
    # Use $PSCmdlet.ShouldProcess() for every destructive operation.
    Write-Log -Level 'SUCCESS' -Message 'Operation completed.' -Path $logFile
}
catch {
    Write-Log -Level 'ERROR' -Message 'Operation failed. Review the secure error channel for details.' -Path $logFile
    exit 1
}
```

### Перед запуском

- Скопируйте `.env.example` в `.env` и заполните только локальный файл.
- Выполните скрипт сначала с `-WhatIf`, когда это возможно.
- Проверьте, что повторный запуск не создаёт дубликаты и не меняет уже корректное состояние.
- Убедитесь, что лог-файл не содержит конфиденциальных данных.
