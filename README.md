# Руководство по разработке программного продукта

Это **репозиторий документации**, а не кода: только Markdown, без сборки,
зависимостей и тестов.

## Подключение к проекту

Репозиторий подключается к основному проекту как git-сабмодуль.

1. Добавьте сабмодуль:

   ```sh
   git submodule add https://github.com/Alex-Tsarenko/pdtech.git pdtech
   git commit -m "added pdtech submodule" .gitmodules pdtech
   ```
   
2. Подключите правила в инструкциях агента основного проекта:

   - `AGENTS.md` — строка `Следуй правилам из pdtech/AGENTS.md.`
   - `CLAUDE.md` (Claude Code) — импорт `@pdtech/AGENTS.md`.

   Правила, специфичные для проекта (задачи, стек, API), пишите в `AGENTS.md`
   или `CLAUDE.md` в корне основного проекта, а не в `pdtech/AGENTS.md`.

3. Документы отражающие текущее состояние основного проекта (`docs/reqs.md`, `docs/specs.md`) создаются в superproject.

4. Документы текущей задачи создаются по каталогу на задачу:
   `docs/tasks/<task>/reqs.md` и `docs/tasks/<task>/specs.md`. 
   
Клонирование проекта вместе с сабмодулем:

```sh
git clone --recurse-submodules <url>
# или в уже клонированном проекте:
git submodule update --init
```

Обновление правил до последней версии:

```sh
git submodule update --remote pdtech
git commit -m "updated pdtech" pdtech
```

## Стадии разработки

| # | Стадия                                          | Результат                                              |
|---|-------------------------------------------------|--------------------------------------------------------|
| 1 | [Требования](agents/01-requirements.md)           | Согласованный документ требований                      |
| 2 | [Прототипирование](agents/02-prototyping.md)      | Проверенный прототип / proof of concept                |
| 3 | [Проектирование](agents/03-design.md)             | Архитектура, модель данных, интерфейсы                 |
| 4 | [Реализация](agents/04-implementation.md)         | Работающий, отревьюенный код с тестами                 |
| 5 | [Тестирование](agents/05-testing.md)              | Подтверждённое качество, список известных дефектов     |
| 6 | [Развёртывание](agents/06-deployment.md)          | Релиз в целевом окружении                              |
| 7 | [Сопровождение](agents/07-maintenance.md)         | Стабильная работа, доработки, вывод из эксплуатации    |


### 2. Прототипирование

- Прототип одноразовый: не превращайте его в production-код.

### 3. Проектирование


### 4. Реализация


### 5. Тестирование

### 6. Развёртывание

## Методологии


## Структура репозитория

```
.
├── README.md
├── agents/
│   ├── 01-requirements.md
│   ├── 02-prototyping.md
│   ├── 03-design.md
│   ├── 04-implementation.md
│   ├── 05-testing.md
│   ├── 06-deployment.md
│   └── 07-maintenance.md
├── templates/        # шаблоны: требования, ADR, постмортем, чек-листы
├── CONTRIBUTING.md
└── LICENSE
```

