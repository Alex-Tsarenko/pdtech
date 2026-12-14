# Руководство по разработке программного продукта

1. Это **репозиторий документации**, а не кода: только Markdown.

2. Репозиторий подключается к superproject как git-сабмодуль (далее в примерах используется каталог `pdtech`, но имя каталога может быть любым).
   Клонируйте superproject с `--recurse-submodules` или выполните `git submodule update --init`.

3. В инструкциях агента superproject добавьте строку:

   - `AGENTS.md` — `Следуй правилам из pdtech/AGENTS.md.`
   - `CLAUDE.md` (Claude Code) — `@pdtech/AGENTS.md`.

4. Не пишите правила, специфичные для superproject, в `AGENTS.md` и `agents/*` этого сабмодуля.

5. Общие документы, отражающие текущее принятое состояние superproject, создаются в корне superproject:
   `docs/reqs.md`, `docs/specs.md`.

6. Документы текущей задачи создаются в `docs/current_task/`:
   `docs/current_task/reqs.md`, `docs/current_task/specs.md` и вспомогательные артефакты задачи.

7. После приёмки текущей задачи общие документы обновляются по материалам задачи, а содержимое `docs/current_task/` очищается. История задач хранится в git.

8. Подробные правила режимов (`Analyst`, `Architect`, `Developer`), работы с документацией и git заданы в [AGENTS.md](AGENTS.md) и `agents/*`.
