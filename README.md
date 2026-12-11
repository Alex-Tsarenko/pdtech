# Руководство по разработке программного продукта

1. Это **репозиторий документации**, а не кода: только Markdown.

2. Репозиторий подключается к основному проекту как git-сабмодуль.

2. В инструкциях агента основного проекта добавьте строку:

   - `AGENTS.md` — строка `Следуй правилам из pdtech/AGENTS.md.`
   - `CLAUDE.md` (Claude Code) — импорт `@pdtech/AGENTS.md`.

2. Не пишите правила, специфичные для основного проекта, в `pdtech/AGENTS.md`, `pdtech/agents/*`.

3. Документы отражающие текущее состояние основного проекта создаются в superproject:
   `docs/reqs.md`, `docs/specs.md`.

4. Документы текущей задачи создаются в папке `docs/current_tasks`:
   `docs/current_tasks/reqs.md` и `docs/tasks/<task>/specs.md`. 

5. После принятия текущей задачи происходит обновление `docs/reqs.md`, `docs/specs.md`
   и очистка `docs/current_tasks/reqs.md` и `docs/tasks/<task>/specs.md`. 
