# Hand-off: фреймворк DCL Agents (`c:\git\dcl-agents`)

## Источники истины
- Архитектура, формализация DCL и создание бандлов: [README.md](./README.md), [.workspace/PROJECT_ARCHITECTURE.md](./.workspace/PROJECT_ARCHITECTURE.md)
- Формат промпт-модулей и компиляция `service-view`: [dcl-compile-service-view-spec](./.agents/skills/dcl-compile-service-view-spec/SKILL.md)

## Окружение и проверки
- Python venv: `C:\git\dcl-agents\.venv\Scripts\python.exe` (`pytest` запускается из корня репозитория: `& C:\git\dcl-agents\.venv\Scripts\python.exe -m pytest`).
- Проверка произвольного доменного бандла (например `adpilot-core`):
  `C:\git\dcl-agents\.venv\Scripts\python.exe -m dcl_agent.cli registry --bundles "c:\git\dcl\dcl-core,c:\git\dcl-adpilot\adpilot-core"`

## Текущая особенность компиляции (`GeminiNativeStrategy`)
- `GeminiNativeStrategy.assemble` разворачивает модули `OPERATOR`, `MODIFIER`/`KNOWLEDGE` и `FROM`-источники (`Entity`), но **оставляет целевой `operand` (`Entity('...')`) символьной строкой** в отдельном фрейме (`Frame 3`). Поддержка раскрытия целевой сущности без конфликта с `output.response_schema` относится к бэклогу (`ADPS-5.2`).
