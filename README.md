# Monitor — скилл java-release-robot

Скилл для GigaCode (и других агентов, понимающих формат `SKILL.md`) для
разработки Java-робота на Playwright for Java.

Робот — Java-приложение со сборкой Maven, которое оператор запускает
вручную и выбирает пункты проверки: статусы и состояние сервисов,
фоновые процессы, работу фильтров и другие проверки через веб-интерфейс
после релиза. Расписания нет, отчётность — по умолчанию.

## Состав

- `.gigacode/skills/java-release-robot/SKILL.md` — сам скилл.
- `.gigacode/skills/java-release-robot/references/` — справочники:
  - `project-structure.md` — каркас робота: зависимости Maven, интерфейс
    проверки, реестр, меню выбора, запуск;
  - `playwright-java.md` — Playwright for Java: локаторы, ожидания,
    контексты, trace, API-запросы, типичные ошибки;
  - `checks.md` — сценарии проверок: сервисы, фоновые процессы, фильтры;
  - `reporting.md` — HTML-отчёт и артефакты по умолчанию.
- `GIGACODE.md` — краткий контекст проекта для GigaCode.

## Подключение в GigaCode

**В проект** (рекомендуется): скопируйте папку `.gigacode` из этого
репозитория в корень проекта Monitor — GigaCode увидит
`.gigacode/skills/java-release-robot/SKILL.md`.

**Лично для всех проектов**:

```powershell
# Windows
Copy-Item -Recurse -Force .\.gigacode\skills\java-release-robot "$env:USERPROFILE\.gigacode\skills\java-release-robot"
```

```bash
# Linux / macOS
mkdir -p ~/.gigacode/skills
cp -r .gigacode/skills/java-release-robot ~/.gigacode/skills/
```

После копирования перезапустите GigaCode, чтобы скилл появился в списке.

## Использование

Пишите агенту обычными фразами, например:

- «Добавь в робота проверку статусов сервисов по шагам из ТЗ».
- «Добавь проверку фильтра по статусу в разделе Заявки».
- «Проверь, что новая проверка появилась в меню выбора».

## Статус

Кода робота в этом репозитории пока нет — только скилл и справочники с
примерами. Java и Maven на машине, где собирался репозиторий, не
установлены, поэтому примеры кода не компилировались: их нужно сверять
с версией Playwright for Java из `pom.xml` проекта.
