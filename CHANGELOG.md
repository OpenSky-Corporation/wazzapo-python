# Изменения

## 0.3.1 (23.12.2026)

Дополнено:

- Событие вебхука `message.deleted`: клиент или менеджер удалил сообщение (только по явной подписке).
- Событие `message.edited` приходит и из Instagram: клиент изменил сообщение в Direct.
- `message.story_reply` в событии `message.incoming` и `story_reply` у сообщений истории диалога: клиент ответил на историю Instagram (id и ссылка, ссылка Meta живёт около суток).
- `deleted_at` у сообщений истории диалога.

## 0.3.0 (23.12.2026)

Новые методы:

- `client.conversations.send_message()`: ответить в диалог текстом или файлом, можно цитатой (`POST /conversations/{conversation_id}/messages`).
- `client.conversations.update_message()`: изменить своё отправленное сообщение (`PATCH /conversations/{conversation_id}/messages/{message_id}`).
- `client.conversations.delete_message()`: удалить своё сообщение (`DELETE /conversations/{conversation_id}/messages/{message_id}`).

Дополнено:

- Событие вебхука `message.edited`: клиент или менеджер изменил сообщение (только по явной подписке).
- `message.reply_to` в событиях `message.incoming` и `message.outgoing`: на какое сообщение ответили цитатой.
- `reply_to`, `is_edited` и `edited_at` у сообщений в истории диалога.
- Коды ошибок `message_not_found` и `not_editable`.

## 0.2.0 (21.12.2026)

Новые методы:

- `client.embed.create_link()`: ссылка на окно чата Wazzapo для сотрудника вашей CRM (`POST /embed/links`).
- `client.embed.list_users()` и `list_users_all()`: сотрудники CRM с доступом к окну (`GET /embed/users`).
- `client.embed.delete_user()`: убрать сотрудника CRM и освободить место тарифа (`DELETE /embed/users/{crm_user_id}`).
- `client.contacts.upsert()`: создать или изменить контакт по номеру (`POST /contacts/upsert`).
- `client.messages.list()` и `list_all()`: сообщения всех диалогов аккаунта (`GET /messages`).
- `client.account.get()`: чей ключ, тариф и среда, для проверки подключения (`GET /account`).

Дополнено:

- `body_parameters` у шаблона в `messages.send`: короткая запись значений переменных текста.
- Канал `messenger` в фильтрах `channel` у номеров и диалогов.
- `crm_user` у отправителя в событиях вебхуков: сотрудник CRM, написавший из окна.
- Коды ошибок `embed_sites_not_set`, `seats_exhausted`, `crm_user_not_found`.
- README: раздел «Окно чата в CRM».

Прежние методы и их аргументы не изменились.

## 0.1.1 (19.10.2026)

- README: первый пример берёт номера WhatsApp фильтром `channel="whatsapp"`. Раньше он искал `provider_type` «meta_cloud», а у номеров там «whatsapp_business», и пример падал.
- Примеры: бот с кнопками, заявка с сайта в сделку, приём вебхуков (папка examples, в пакет не входит).

## 0.1.0 (2026-10-19)

Первый выпуск для API v2.

- Все 49 методов API v2: номера, сообщения, шаблоны, файлы, контакты, воронки, сделки, задачи, переписки, сотрудники, вебхуки.
- Синхронный `Wazzapo` и асинхронный `AsyncWazzapo` на httpx.
- Повторы на 429, 5xx и сбоях сети с учётом `Retry-After`, `Idempotency-Key` на каждый POST.
- Ошибки по классам: `OutsideWindowError`, `RateLimitError`, `UsageLimitError` и другие.
- Итераторы по всем страницам списков: `list_all`, `list_messages_all`, `list_deliveries_all`.
- Проверка подписи вебхуков `webhooks.verify` и типы всех событий.
- Типы всех запросов и ответов с описаниями по-русски.
- Вебхук без секрета не проверяется: `verify` и `sign` с пустым секретом бросают `WebhookVerificationError` (старое имя `WebhookSignatureError` оставлено), константа `DELIVERY_ID_HEADER` для отсева повторов.
- Тело запроса первым аргументом после id или `body=`, у каждого вызова `headers=` и `max_retries=`.
- `BadRequestError`, `ValidationError.fields`, `PaginationError` при повторе курсора, `Retry-After` датой HTTP, код ошибки по статусу для ответов не от API, `CONNECTION_ERROR` и `TIMEOUT`.
- Ключ скрыт в `repr` настроек; `client.api_key` заменён на `client.api_key_hint`.
