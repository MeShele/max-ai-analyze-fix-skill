# max-ai-analyze-fix — слепое QA пользовательских путей (Claude Code skill)

Тестируйте любое веб-приложение так, как его видит **живой пользователь**. ИИ-тестер
**не знает ваших роутов и селекторов** — он находит и проходит фичи, кликая только по тому,
что реально видно на экране, и репортит, что сломано или что пользователь просто не может
найти.

Набор сценариев не зашит: второй агент **изучает ваше приложение и генерирует его сам**, так
что инструмент работает для любого продукта на любом языке интерфейса.

> 🇬🇧 [English version — README.md](./README.md)

## Зачем «слепой»?

Обычные E2E пишут люди, знающие роуты и кликающие по `data-testid`. Они доказывают, что код
делает то, что задумал автор, — но не скажут, что фичу **невозможно найти**, что ошибка на
неправильном языке, или что основной флоу запутанный. Слепой тестер скажет: если он не нашёл
фичу глядя на UI — ваши пользователи тоже не найдут.

## Что внутри

| Компонент | Роль |
|-----------|------|
| Агент **`journey-architect`** | Изучает живое приложение (и опц. его репо) → генерит `journeys.json` + фикстуры + config под него |
| Агент **`journey-tester`** | Проходит ОДИН сценарий вслепую через Playwright MCP, репортит PASS / FAIL / BLOCKED с шагами, скриншотом и suggested fix |
| **`SKILL.md`** | Оркестрирует цикл: сгенерировать → прогнать → свести → (опц.) починить |
| **`runner/`** | Headless Playwright-раннер без MCP для быстрых пакетных прогонов / CI |
| **`schema/` · `examples/` · `templates/` · `config/`** | Схема journey, пример набора, шаблоны отчётов, скелет конфига |

## Установка

### Вариант A — как Claude Code skill
```bash
npx skills add MeShele/max-ai-analyze-fix-skill
```
Ставит скилл `journey-qa`. Агенты скилл не ставит автоматически — скопируйте их в проект:
```bash
mkdir -p .claude/agents && cp agents/*.md .claude/agents/
```

### Вариант B — clone и копирование
```bash
git clone https://github.com/MeShele/max-ai-analyze-fix-skill
cp max-ai-analyze-fix-skill/agents/*.md   .claude/agents/
mkdir -p .claude/skills/journey-qa
cp max-ai-analyze-fix-skill/SKILL.md      .claude/skills/journey-qa/
cp -r max-ai-analyze-fix-skill/{runner,schema,templates,config,examples} .claude/skills/journey-qa/
```

### Предусловие — Playwright MCP
```bash
claude mcp add playwright npx '@playwright/mcp@latest'
```
(Перезапустите Claude Code, чтобы появились тулзы `mcp__playwright__*`.) Headless `runner/`
работает без MCP, но требует Node + `npm install` в `runner/`.

## Быстрый старт

```bash
# 1. настройка
cp config/journey-qa.config.example.json journey-qa.config.json   # base_url, lang, labels
cp env.example .env                                               # TEST_PASSWORD
#    фикстуры → одноразовые аккаунты на STAGING (см. templates/fixtures.template.md)

# 2. в Claude Code сгенерировать набор под ваше приложение
"Сгенерируй набор сценариев для https://staging.my-app.com"

# 3. прогнать вслепую (по очереди)
"Прогони сценарии через journey-tester и сведи баги"

# 4. читаем BUGS.md + SUMMARY.md, чиним, перепрогоняем только упавшие
```

Или пакетный capture без MCP:
```bash
cd runner && npm install
JOURNEY_BASE=https://staging.my-app.com TEST_PASSWORD=… node capture.mjs
node show.mjs --category B_user
```

## Как выглядит сценарий

```json
{
  "id": "J004",
  "category": "B_user",
  "title": "Пользователь логинится и попадает на дашборд",
  "actor": "verified_user",
  "starting_url": "/",
  "intent": "Я логинюсь и ожидаю попасть на свой дашборд.",
  "expected_observations": [
    "Логин успешен (URL уже не экран логина)",
    "В шапке видно залогиненное состояние",
    "Виден персональный дашборд с моим контентом"
  ],
  "negative": false
}
```
`actor` — это **архетип** (маппится на тестовый аккаунт в конфиге), не сырой email.
`expected_observations` проверяются по **видимому состоянию**, не по селекторам. Схема:
[`schema/journey.schema.json`](./schema/journey.schema.json). Полный пример:
[`examples/journeys.example.json`](./examples/journeys.example.json).

## Безопасность

- Всё указывайте на **staging** с **одноразовыми** QA-аккаунтами. Никогда не зашивайте
  реальные пользовательские креды.
- Разведка и headless-раннер — **read-only**. Полные сценарии, создающие данные, должны
  использовать одноразовые фикстуры (напр. домен `@example.test`) и чиститься; не пускайте
  тест-данные в продовые/бизнес-отчёты.
- Тестер **никогда не правит код**, только предлагает направление фикса. Починка — отдельный
  явный шаг, который ведёте вы.

## Лицензия

MIT — см. [LICENSE](./LICENSE). Делитесь свободно.
