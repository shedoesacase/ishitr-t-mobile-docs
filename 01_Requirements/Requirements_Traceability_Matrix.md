## 1. Источники

| Код     | Источник                               | Версия / состав                          |
| ------- | -------------------------------------- | ---------------------------------------- |
| **BR**  | `Business_Requirements.md`             | BR-01 … BR-23 (23 правила)               |
| **UC**  | `Use_Cases.md`                         | UC-01 … UC-17 + **UC-24** (18 сценариев) |
| **MA**  | `Mobile_App_API.yaml`                  | Mobile App API  — **29 операций**        |
| **BC**  | `Backend_Core_API.yaml`                | Backend Core API  — **28 операций**      |
| **GEN** | `Generator_Service_API.yaml`           | Generator Service API  — **15 операций** |
| **—**   | Notification Service, брокер сообщений | спецификаций нет (R-02, R-03)            |

Зафиксированная архитектура : MA — клиентский контракт с ролевой фильтрацией; BC — внутренний контракт, возвращает данные без ролевой фильтрации (это явно указано в описаниях BC и не считается дефектом).

## 2. Легенда

- Пути сокращены: префикс `/api/v1` опущен, `{g}` = `group_id`, `{u}` = `user_id`, `{t}` = `transfer_id`, `{p}` = `package_id`.
- Идентификаторы операций `MA-xx / BC-xx / GEN-xx` — сквозные, определены в разд. 4.
- Статусы: ✅ покрыто · ⚠️ покрыто частично / есть остаточное расхождение · ❌ не покрыто · ➖ неприменимо · **(т)** — сервис участвует только как тестовый драйвер.
- `R-xx` — остаточные замечания (разд. 6).

## 3. Основная матрица: BR → UC → API

| BR        | Требование (кратко)                                                                       | UC                                        | Mobile App (MA)                                                                                         | Backend Core (BC)                                                      | Generator (GEN)                                                           | Статус                              |
| --------- | ----------------------------------------------------------------------------------------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------------- | ----------------------------------- |
| **BR-01** | Участие только в одной группе                                                             | UC-01, UC-03 (освобождение: UC-09, UC-12) | `GET /contacts`; `GET /users/search`; `POST /groups`; `POST /groups/{g}/members`                        | `POST /groups`; `POST …/members`; `GET /users/search`; `GET /users`    | ➖                                                                         | ✅                                   |
| **BR-02** | Один владелец в группе                                                                    | UC-01, UC-10, UC-11                       | `POST /groups`; `POST …/transfer-ownership`; `…/{t}/accept`; `owner_id`                                 | `POST /groups`; `POST …/transfer-ownership`; `…/{t}/accept`            | ➖                                                                         | ✅                                   |
| **BR-03** | Мгновенное применение лимита, блокировка при `limit < used`                               | UC-02 (5a), UC-05 (3a), UC-24 (5)         | `PUT …/members/{u}/limits`; `PUT /groups/{g}/limits`; `PUT /groups/{g}/subscription` → `status=BLOCKED` | `PUT /groups/{g}/limits`; `PUT /groups/{g}/subscription`               | `POST /events/instant-deduct` (т)                                         | ✅                                   |
| **BR-04** | Идемпотентность по `event_id`                                                             | UC-04 (2a), UC-05 (2a)                    | ➖                                                                                                       | обработчик брокера                                                     | `POST /events/instant-deduct`; `POST /events/delayed` (`event_id`)        | ✅                                   |
| **BR-05** | Пользовательские пороги + порог общего пакета; исчерпание — всегда                        | UC-07                                     | **нет**                                                                                                 | **нет**                                                                | `POST /events/instant-deduct` (т)                                         | ❌ Не реализован сервис уведомлений  |
| **BR-06** | Прогноз = остаток / Σ среднесуточного, независимо по ресурсам                             | UC-06                                     | `GET /groups/{g}/forecast` (`members[]`, `is_reliable`)                                                 | `GET /groups/{g}/forecast`                                             | `…/background/user/start`; `…/all/start`; `time/accelerate` (т)           | ✅                                   |
| **BR-07** | Календарный месяц, сброс счётчиков, сгорание остатка, нумерация с 01.2026                 | UC-13, UC-14, UC-06                       | `GET /groups/{g}/periods`; `GET …/statistics?period_id`; `PackageInfo.period_*`                         | `GET /groups/{g}/periods`; `GET …/statistics`; `GET …/subscription`    | `GET /time`; `POST /time/accelerate`; `/reset` (т)                        | ✅                                   |
| **BR-08** | Выход: лимит аннулируется, израсходованное не возвращается, история сохраняется           | UC-09, UC-12                              | `POST /groups/{g}/leave`; `POST …/members/{u}/exclude`                                                  | `POST /groups/{g}/leave`; `POST …/members/{u}/exclude`                 | ➖                                                                         | ✅                                   |
| **BR-09** | Аудит действий с участниками, лимитами, ролями, тарифом                                   | UC-01, 02, 03, 09, 10, 11, 12, 15, 24     | `GET /groups/{g}/history` (`AuditLogEntry`, `PACKAGE_CHANGED`)                                          | `GET /groups/{g}/history`                                              | ➖                                                                         | ✅                                   |
| **BR-10** | Владелец — вся история; участник — только свои лимиты                                     | UC-15                                     | `GET /groups/{g}/history`                                                                               | `GET …/history`                                                        | ➖                                                                         | ✅                                   |
| **BR-11** | Группа **1–4** человека включая владельца                                                 | UC-01 (2a), UC-03 (1a)                    | `POST /groups` (`member_ids` 1..3); `GROUP_FULL`; `member_count` **2..4**                               | `POST /groups` (1..3); `FamilyGroup.members_count` **2..4**            | ➖                                                                         | ✅                                   |
| **BR-12** | Владелец видит всех по дням + общую; участник — только себя                               | UC-14, UC-06                              | `GET …/statistics`; `GET …/forecast`; `GET /groups/{g}/limits` (OWNER/MEMBER)                           | админские аналоги без фильтрации                                       | `…/background/user/start` (т)                                             | ✅                                   |
| **BR-13** | Лимит 5 %–100 %; до установки — `NOT_SET` (=100 %)                                        | UC-01, UC-02, UC-03                       | `PUT …/limits` `UserLimitDetail.status=NOT_SET`; `min_allowed`/`max_allowed`                            | `PUT /groups/{g}/limits`; `NOT_SET` при создании/добавлении            | ➖                                                                         | ✅                                   |
| **BR-14** | Минуты и трафик независимы                                                                | UC-02, 04, 05, 06, 13, 14                 | `resource_type: [TRAFFIC, MINUTES]` везде; ГБ/минуты                                                    | то же (`total_traffic_gb`, `total_minutes`)                            | `resource_type` во всех запросах                                          | ✅                                   |
| **BR-15** | Аномалия: ≥15 % личного или ≥10 % общего за 6 ч                                           | UC-08                                     | **нет API наблюдения**                                                                                  | детектор внутренний, API нет                                           | `POST /events/anomaly/user/start` (`user_limits`, 15–50 %, 6 ч); `…/stop` | ⚠️ Не реализован сервис уведомлений |
| **BR-16** | Запоздалое событие → текущая дата; баланс в 0, `BLOCKED`                                  | UC-05                                     | эффект через `GET /groups/me`, `GET …/limits` (`BLOCKED`)                                               | обработчик брокера                                                     | `POST /events/delayed` (`hours_ago`)                                      | ✅                                   |
| **BR-17** | Передача прав: PENDING → ACCEPTED / DECLINED / CANCELLED / EXPIRED (24 ч), одна на группу | UC-10 (4a–4e)                             | `POST …/transfer-ownership`; `…/{t}/accept`; `…/{t}/decline`; `DELETE …/{t}`; `GET …/pending`           | полный аналогичный набор                                               | ➖                                                                         | ✅                                   |
| **BR-18** | Расформирование только владельцем, лимиты аннулируются, остаток сгорает                   | UC-11                                     | `POST /groups/{g}/disband` (soft delete → `DISBANDED`)                                                  | `POST /groups/{g}/disband`                                             | ➖                                                                         | ✅                                   |
| **BR-19** | Добавление через контакты или по номеру                                                   | UC-03 (2a)                                | `GET /contacts`; `GET /users/search?phone`; `POST …/members` (`user_id` \| `phone_number`)              | `GET /users/search`; `POST …/members` (`user_id`)                      | ➖                                                                         | ✅                                   |
| **BR-20** | Код «0000», TTL 3 мин, кулдаун 60 с, 3 попытки → 5 мин                                    | UC-16                                     | `POST /auth/request-code`; `POST /auth/verify-code`; `PATCH /users/me`; `POST /auth/refresh`            | `POST /users`                                                          | ➖                                                                         | ✅                                   |
| **BR-21** | Выход из аккаунта                                                                         | UC-17                                     | `POST /auth/logout`                                                                                     | ➖                                                                      | ➖                                                                         | ✅                                   |
| **BR-22** | Исключение владельцем; себя — нельзя                                                      | UC-12                                     | `POST …/members/{u}/exclude` → 409 `CANNOT_EXCLUDE_SELF`                                                | `POST …/members/{u}/exclude` → 409                                     | ➖                                                                         | ✅                                   |
| **BR-23** | Немедленная смена тарифа, пересчёт остатка, лимиты ≤100 % нового объёма                   | **UC-24**                                 | `GET /packages`; `GET/PUT /groups/{g}/subscription`; `PACKAGE_CHANGED`                                  | `GET /tariffs`; `GET /tariffs/{p}`; `GET/PUT /groups/{g}/subscription` | ➖                                                                         | ✅                                   |

## 4. Обратная трассировка: API → UC → BR

### 4.1 Mobile App API (MA), 29 операций

| ID    | Метод и путь                            | UC                                        | BR                    |
| ----- | --------------------------------------- | ----------------------------------------- | --------------------- |
| MA-01 | `POST /auth/request-code`               | UC-16 (1–5, 3a)                           | BR-20                 |
| MA-02 | `POST /auth/verify-code`                | UC-16 (6–7, 6a–6c, 4a)                    | BR-20                 |
| MA-03 | `POST /auth/refresh`                    | **нет UC**                                | BR-20 (косв.)         |
| MA-04 | `POST /auth/logout`                     | UC-17 (4–7, 5a)                           | BR-21                 |
| MA-05 | `GET /users/me`                         | UC-16 (постусловие), UC-17 (меню профиля) | BR-20 (косв.)         |
| MA-06 | `PATCH /users/me`                       | UC-16 (4a)                                | BR-20 (косв.)         |
| MA-07 | `GET /packages`                         | UC-24 (2)                                 | BR-23                 |
| MA-08 | `GET /groups/me`                        | UC-01/02/03/09/12/24 (главный экран)      | BR-01, 03, 11, 12     |
| MA-09 | `POST /groups`                          | UC-01 (1–7, 2a, 4a)                       | BR-01, 02, 09, 11, 13 |
| MA-10 | `GET /contacts`                         | UC-03 (2–4)                               | BR-01, 19             |
| MA-11 | `GET /users/search?phone`               | UC-03 (2a)                                | BR-01, 19             |
| MA-12 | `POST /groups/{g}/members`              | UC-03 (5–7, 1a)                           | BR-01, 09, 11, 13, 19 |
| MA-13 | `PUT /groups/{g}/members/{u}/limits`    | UC-02 (1–7, 5a)                           | BR-03, 09, 13, 14     |
| MA-14 | `POST /groups/{g}/members/{u}/exclude`  | UC-12                                     | BR-08, 09, 22         |
| MA-15 | `POST /groups/{g}/leave`                | UC-09 (1–6, 2a)                           | BR-08, 09             |
| MA-16 | `POST /groups/{g}/transfer-ownership`   | UC-10 (1–3, 4e)                           | BR-02, 17             |
| MA-17 | `POST …/transfer-ownership/{t}/accept`  | UC-10 (4–7, 4b)                           | BR-02, 09, 17         |
| MA-18 | `POST …/transfer-ownership/{t}/decline` | UC-10 (4a)                                | BR-17                 |
| MA-19 | `DELETE …/transfer-ownership/{t}`       | UC-10 (4c)                                | BR-17                 |
| MA-20 | `GET …/transfer-ownership/pending`      | UC-10 (4)                                 | BR-17                 |
| MA-21 | `POST /groups/{g}/disband`              | UC-11 (1–7, 4a)                           | BR-09, 18             |
| MA-22 | `GET /groups/{g}/limits`                | UC-02 (1), UC-14                          | BR-12, 13, 14         |
| MA-23 | `PUT /groups/{g}/limits`                | UC-02                                     | BR-03, 09, 13, 14     |
| MA-24 | `GET /groups/{g}/subscription`          | UC-24 (2, 7)                              | BR-23, 07             |
| MA-25 | `PUT /groups/{g}/subscription`          | UC-24 (3–7, 4a–4d)                        | BR-23, 03, 09, 13     |
| MA-26 | `GET /groups/{g}/periods`               | UC-13 (8), UC-14 (выбор периода)          | BR-07                 |
| MA-27 | `GET /groups/{g}/statistics`            | UC-14 (1–5, 3a)                           | BR-07, 12, 14         |
| MA-28 | `GET /groups/{g}/forecast`              | UC-06 (1–5, 2a)                           | BR-06, 07, 12, 14     |
| MA-29 | `GET /groups/{g}/history`               | UC-15 (1–5, 3a)                           | BR-09, 10             |

### 4.2 Backend Core API (BC), 28 операций

| ID    | Метод и путь                            | UC                                | BR                    |
| ----- | --------------------------------------- | --------------------------------- | --------------------- |
| BC-01 | `POST /tariffs`                         | **нет UC** (подготовка стенда)    | BR-23 (справочник)    |
| BC-02 | `GET /tariffs`                          | UC-24 (2, через MA-07)            | BR-23                 |
| BC-03 | `GET /tariffs/{p}`                      | UC-24 (4, проверка существования) | BR-23                 |
| BC-04 | `POST /users`                           | UC-16 (4, авторегистрация)        | BR-20                 |
| BC-05 | `GET /users`                            | **нет UC** (дашборд)              | BR-01 (справочно)     |
| BC-06 | `GET /users/active`                     | **нет UC** (служебный для GEN-12) | —                     |
| BC-07 | `GET /users/{u}`                        | **нет UC** (дашборд)              | —                     |
| BC-08 | `GET /groups`                           | **нет UC** (дашборд)              | BR-11 (справочно)     |
| BC-09 | `POST /groups`                          | UC-01                             | BR-01, 02, 09, 11, 13 |
| BC-10 | `GET /groups/{g}`                       | UC-01, UC-14                      | BR-11, 12             |
| BC-11 | `POST /groups/{g}/members`              | UC-03                             | BR-01, 09, 11, 13, 19 |
| BC-12 | `POST /groups/{g}/members/{u}/exclude`  | UC-12                             | BR-08, 09, 22         |
| BC-13 | `POST /groups/{g}/leave`                | UC-09                             | BR-08, 09             |
| BC-14 | `POST /groups/{g}/transfer-ownership`   | UC-10 (3, 4e)                     | BR-02, 17             |
| BC-15 | `POST …/transfer-ownership/{t}/accept`  | UC-10 (5–7, 4b)                   | BR-02, 09, 17         |
| BC-16 | `POST …/transfer-ownership/{t}/decline` | UC-10 (4a)                        | BR-17                 |
| BC-17 | `DELETE …/transfer-ownership/{t}`       | UC-10 (4c)                        | BR-17                 |
| BC-18 | `GET …/transfer-ownership/pending`      | UC-10 (4)                         | BR-17                 |
| BC-19 | `POST /groups/{g}/disband`              | UC-11                             | BR-09, 18             |
| BC-20 | `GET /users/search`                     | UC-03 (2a, внутренний)            | BR-19                 |
| BC-21 | `GET /groups/{g}/limits`                | UC-02 (1)                         | BR-12, 13, 14         |
| BC-22 | `PUT /groups/{g}/limits`                | UC-02                             | BR-03, 09, 13, 14     |
| BC-23 | `GET /groups/{g}/subscription`          | UC-24                             | BR-23, 07             |
| BC-24 | `PUT /groups/{g}/subscription`          | UC-24                             | BR-23, 03, 09, 13     |
| BC-25 | `GET /groups/{g}/periods`               | UC-13                             | BR-07                 |
| BC-26 | `GET /groups/{g}/statistics`            | UC-14                             | BR-07, 12, 14         |
| BC-27 | `GET /groups/{g}/forecast`              | UC-06                             | BR-06, 12, 14         |
| BC-28 | `GET /groups/{g}/history`               | UC-15                             | BR-09, 10             |

### 4.3 Generator Service API (GEN), 15 операций

| ID     | Метод и путь                          | UC                             | BR                |
| ------ | ------------------------------------- | ------------------------------ | ----------------- |
| GEN-01 | `GET /health`                         | **нет UC**                     | —                 |
| GEN-02 | `GET /ready`                          | **нет UC**                     | —                 |
| GEN-03 | `GET /generator/time`                 | UC-13 (1), UC-04, UC-05        | BR-07             |
| GEN-04 | `POST /generator/time/accelerate`     | UC-13, UC-06, UC-07            | BR-07, 06         |
| GEN-05 | `POST /generator/time/reset`          | UC-13                          | BR-07             |
| GEN-06 | `POST /generator/time/pause`          | UC-04, UC-05                   | BR-04, 07         |
| GEN-07 | `POST /generator/time/resume`         | UC-04, UC-05                   | BR-04, 07         |
| GEN-08 | `POST …/events/background/user/start` | UC-04, UC-06, UC-14            | BR-06, 07, 12, 14 |
| GEN-09 | `POST …/events/background/user/stop`  | UC-04 (завершение)             | —                 |
| GEN-10 | `POST …/events/anomaly/user/start`    | UC-08                          | BR-15             |
| GEN-11 | `POST …/events/anomaly/user/stop`     | UC-08                          | BR-15             |
| GEN-12 | `POST …/events/background/all/start`  | UC-04, UC-06                   | BR-06, 12         |
| GEN-13 | `POST …/events/instant-deduct`        | UC-04, UC-02 (5a), UC-07       | BR-03, 04, 05, 14 |
| GEN-14 | `POST …/events/delayed`               | UC-05                          | BR-04, 16         |
| GEN-15 | `GET …/events/background/status`      | **нет UC** (мониторинг стенда) | —                 |

## 5. Матрица покрытия Use Cases

| UC        | Название                          | BR                    | API                                    | Статус                              |
| --------- | --------------------------------- | --------------------- | -------------------------------------- | ----------------------------------- |
| UC-01     | Создание семейной группы          | BR-01, 02, 09, 11, 13 | MA-09, BC-09                           | ✅                                   |
| UC-02     | Установка индивидуального лимита  | BR-03, 09, 13, 14     | MA-13, MA-22, MA-23, BC-21, BC-22      | ✅                                   |
| UC-03     | Приглашение участника             | BR-01, 09, 11, 13, 19 | MA-10, MA-11, MA-12, BC-11, BC-20      | ✅                                   |
| UC-04     | Обработка входящего события       | BR-04, 14             | GEN-08/12/13 → брокер                  | ✅                                   |
| UC-05     | Обработка запоздалого события     | BR-04, 16             | GEN-14 → брокер                        | ✅                                   |
| UC-06     | Прогноз даты исчерпания           | BR-06, 07, 12, 14     | MA-28, BC-27                           | ✅                                   |
| UC-07     | Уведомление о достижении порога   | BR-05                 | **нет**                                | ❌                                   |
| UC-08     | Детекция аномалии + уведомление   | BR-15                 | GEN-10/11 (т); детекция и push без API | ⚠️ Не реализован сервис уведомлений |
| UC-09     | Выход участника                   | BR-08, 09             | MA-15, BC-13                           | ✅                                   |
| UC-10     | Передача прав владельца           | BR-02, 09, 17         | MA-16…20, BC-14…18                     | ✅                                   |
| UC-11     | Расформирование группы            | BR-09, 18             | MA-21, BC-19                           | ✅                                   |
| UC-12     | Исключение участника              | BR-08, 09, 22         | MA-14, BC-12                           | ✅                                   |
| UC-13     | Сброс счётчиков при смене периода | BR-07, 14             | MA-26, BC-25, GEN-03/04 (т)            | ✅                                   |
| UC-14     | Просмотр статистики               | BR-07, 12, 14         | MA-27, BC-26                           | ✅                                   |
| UC-15     | Просмотр истории изменений        | BR-09, 10             | MA-29, BC-28                           | ✅                                   |
| UC-16     | Авторизация                       | BR-20                 | MA-01, MA-02, MA-06, BC-04             | ✅                                   |
| UC-17     | Выход из аккаунта                 | BR-21                 | MA-04                                  | ✅                                   |
| **UC-24** | **Смена тарифа группы**           | BR-23, 03, 09, 13     | MA-07, MA-24, MA-25, BC-02/03/23/24    | ✅                                   |