# Отчёт по Практике 7.1: ассистент для код-ревью в n8n

## Ссылки и артефакты

- **Тестовый PR с точечными комментариями:** https://github.com/Zhenka07/sample-python-project/pull/5
- **Экспорт доработанного сценария n8n:** [`My workflow.json`](./My%20workflow.json)

## Что реализовано

1. **Фильтрация событий и команды в PR (`Filter PR Open`, `Route PR Comments`):**
   - `PR Trigger1` (`pull_request`) проходит `Is PR Opened?` (`body.action == "opened"`), чтобы закрытие, добавление лейблов и прочие события не запускали ревью.
   - `Comment Trigger` (`issue_comment`) + `Is PR Comment Created?` проверяют `body.action == "created"` и наличие `body.issue.pull_request`, после чего `Route Command` (`Switch`) маршрутизирует `/make_ai_review` и `/make_other_ai_review`.
   - Оба потока нормализуются (`Normalize PR`, `Normalize Comment`) и объединяются в `PR Context`.

2. **Вторая модель по `/make_other_ai_review`:**
   - К `Code Review Agent1` подключён `Model Selector` с двумя моделями на VseLLM:
     - `OpenAI Chat Model1`: `deepseek/deepseek-v4.1-flash-1017` (для открытия PR и `/make_ai_review`);
     - `OpenAI Chat Model2`: `anthropic/claude-haiku-4.5` (для `/make_other_ai_review`).
   - Имя сработавшей модели добавляется в заголовок и тело каждого комментария в PR.

3. **Data Table `reviewed_prs` и дедупликация (`Check Review Deduplication`):**
   - В n8n создана Data Table `reviewed_prs` (`pr_id`, `pr_number`, `repo`, `last_model`, `reviewed_at`).
   - `Get PR Metadata` запрашивает `GET /repos/.../pulls/{number}` для получения единого `pull_request.id` и `head.sha`.
   - `Check Command For Dedup` направляет `/make_ai_review` (и открытие PR) в `Skip Already Reviewed PR` (`Data table → rowNotExists` по `pr_id`): при повторном `/make_ai_review` нода возвращает `0` элементов и сценарий останавливается до скачивания diff и вызова LLM.
   - После публикации ревью `Save Reviewed PR` (`Data table → upsert`) записывает/обновляет запись о PR в `reviewed_prs`.

4. **Точечные комментарии по блокам кода (`Run Inline Review`):**
   - `Get file's PR info` скачивает unified diff (`Accept: application/vnd.github.v3.diff`).
   - `Parse Diff Hunks` (`Code`) разбивает diff на отдельные блоки (`@@ ... @@`), размечает строки (`L<номер>`) и сохраняет список допустимых строк блока (`valid_lines`, `default_line`).
   - `Code Review Agent1` выполняется отдельно для каждого блока и предлагает строку `LINE: <число>`.
   - `Build Inline Review` (`Code`) валидирует строку по `valid_lines` (с откатом на `default_line`) и формирует массив `comments`.
   - `Post Inline Review` публикует точечные комментарии одним вызовом `POST /repos/.../pulls/{number}/reviews` с `commit_id = head.sha`, затем `Add Label to PR1` добавляет лейбл `ReviewedByAI`.

## Подтверждения запусков (Executions)

- Полный прогон `/make_other_ai_review` с разбиением diff на 5 блоков и публикацией точечных комментариев:
  ![Full execution](./image.png)
- Маршрутизация команды `/make_other_ai_review` в `Route Command`:
  ![Route command](./image%20copy.png)
- Остановка повторного `/make_ai_review` на ноде `Skip Already Reviewed PR` (дедупликация через Data Table):
  ![Deduplication stop](./image%20copy%202.png)
- Содержимое Data Table `reviewed_prs` с сохранённым `pr_id` для PR #5:
  ![Data Table reviewed_prs](./image%20copy%203.png)
