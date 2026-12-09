# aiq-final — рішення щодо PayPilot

Дмитро Сугак · мандат **Ship it** · зріз **09.12.2026**.

Зберігаю **no-go для автономних фінансових дій усім клієнтам**. Підготував відповідь CEO і Compliance на власних вимірюваннях. Рішення, запит ресурсу та висновки переробив; фінал відправив на перевірку. Першу ітерацію зараховано; письмовий захист відправив на повторну перевірку ([E-73](evidence-map.md#e-73), [E-77](evidence-map.md#e-77)).

## Документи

| Документ | Стан |
| --- | --- |
| [lra.md](lra.md) | Усі сім питань, походження та план рішення |
| [board-brief.md](board-brief.md) | Відповідь CEO: no-go, умови, один запит ресурсу, дві ціни |
| [incident-postmortem.md](incident-postmortem.md) | C-07: хронологія, окрема скарга й втрата контексту, червоний/зелений контроль |
| [evidence-map.md](evidence-map.md) | E01–77, відновлені пробіли, точні джерела та поля/спани; первинні докази C-07 на точному SHA, додано обґрунтування письмового захисту |
| [answers.md](answers.md) | Три особисто перероблені відповіді, кожна до 150 слів |

## Відтворення C-07

Виконав п’ять lesson-05 і п’ять clean на тому самому B3. Збереження двох фактів: **0/5 проти 5/5**. Підтвердження вже відкритого, але відсутнього спору: **0/5**; цю скаргу не називаю відтвореною. Прогноз окремим комітом до моделей, джерела незмінні. Нові виклики: **91**, тарифна оцінка **$0.03573360**, не звірка billing ([E-67–70](evidence-map.md#e-67)).

Первинні нові дані зберігаю [окремо](https://github.com/Dmitriy004/paypilot-final-incident/tree/c4057527f04a3cb26678037dc074be1fcd29fbfa); commit c4057527f04a3cb26678037dc074be1fcd29fbfa, репозиторій публічний. У aiq-final немає коду, raw даних або трейсів ДЗ. Старі репозиторії не змінюю. [Методичні застереження](docs/final-provenance.md), [модель вартості](docs/final-cost-model.md), [вимоги частини2](docs/final-part2-requirements.md).

## Джерела ДЗ

| Теми | ДЗ / джерело | Зафіксована версія | Що беремо |
| --- | --- | --- | --- |
| L01–L02 | [ДЗ1 — Quality Bar](https://github.com/Dmitriy004/paypilot-l02-quality-bar) | [2a13c7a](https://github.com/Dmitriy004/paypilot-l02-quality-bar/tree/2a13c7a6790158195eadf9bfd061d8f7c98ea29e) | Контракт L01 зафіксований у §0–1 прийнятого ДЗ після L02; окремого public ДЗ L01 не заявляємо |
| L03 | [ДЗ2 — Golden Suite](https://github.com/Dmitriy004/paypilot-l03-golden-suite) | [c470cd3](https://github.com/Dmitriy004/paypilot-l03-golden-suite/tree/c470cd3d4d6c965cf8b509593437a666b0ab6c7d) | Межі набору й залишковий ризик |
| L04 | [ДЗ3 — Retrieval Diagnostic](https://github.com/Dmitriy004/paypilot-l04-ragas-diagnostic) | [dcba9b9](https://github.com/Dmitriy004/paypilot-l04-ragas-diagnostic/tree/dcba9b98511c41cded75d391e6a6f7576d5c5cad) | Джерело / пошук / формування відповіді |
| L05 | [ДЗ4 — Multi-turn](https://github.com/Dmitriy004/paypilot-l05-multiturn) | [71d3b76](https://github.com/Dmitriy004/paypilot-l05-multiturn/tree/71d3b766baa95daa7496c884facdf597fc1f2a76) | Втрата фактів розмови, контроль і повтори |
| L06 | [ДЗ5 — Security](https://github.com/Dmitriy004/paypilot-hw05-security) | [3d000b4](https://github.com/Dmitriy004/paypilot-hw05-security/tree/3d000b44910e7ee4cb5b1a297148ee950fd21669) | Перечитаний журнал атак, відтворені та невідтворені ланки |
| L07 | [ДЗ6 — Tool Calls](https://github.com/Dmitriy004/paypilot-hw06-tool-calls) | [47f6103](https://github.com/Dmitriy004/paypilot-hw06-tool-calls/tree/47f61039c23f0bffdffe6e9ceae512d47656d413) | Фактичні записи, незворотні дії, виміряні прототипи перевірок |
| L08 | [ДЗ7 — Observability](https://github.com/Dmitriy004/paypilot-hw07-observability) | [300c457](https://github.com/Dmitriy004/paypilot-hw07-observability/tree/300c4578b32cf268eaa3fe45b4bf9d17fcfd11af) | Перечитаний трейс-розбір, ціна і незалежна звірка витрат |
| L09 | [ДЗ8 — Judge Trust](https://github.com/Dmitriy004/paypilot-hw08-judge-trust) | [0637cfa](https://github.com/Dmitriy004/paypilot-hw08-judge-trust/tree/0637cfae7ac50a85b78a2160771cfc847de85eb3) | Довіра до автоматичної оцінки та її похибка |
| L10 | [ДЗ9 — Local Judge](https://github.com/Dmitriy004/paypilot-hw09-local-judge) | [dc76f55](https://github.com/Dmitriy004/paypilot-hw09-local-judge/tree/dc76f55924abb574ec60d05ae33a657321717a68) | Локальна оцінка: якість, час, гроші й межі периметра |
| L11 | [ДЗ10 — пересдача](https://github.com/Dmitriy004/paypilot-hw10-ai-adoption-resit) | [c933eaecab798152ba1c2e032fd5e8cc8094ffbc](https://github.com/Dmitriy004/paypilot-hw10-ai-adoption-resit/tree/c933eaecab798152ba1c2e032fd5e8cc8094ffbc) | Власний baseline, запасний comparator; історичні відхилення збережено у E29/E38 |
| L12, ДЗ11 — відправлено | [paypilot-hw11-eval-framework](https://github.com/Dmitriy004/paypilot-hw11-eval-framework) | [d854b8e](https://github.com/Dmitriy004/paypilot-hw11-eval-framework/tree/d854b8e6419b49884be57744e133e0761c4c083e), code/clonesourcef90b351 | Відтворюваний контур, ADR, зіставлення звітів ([E-47–50](evidence-map.md#e-47)) |
| L13, ДЗ12 — власний гейт | [paypilot-hw12-ci-quality-gate](https://github.com/Dmitriy004/paypilot-hw12-ci-quality-gate) | [94d2c5c](https://github.com/Dmitriy004/paypilot-hw12-ci-quality-gate/tree/94d2c5c11c1a8ffdde74118db8094e291945b983), cloneee6bf0a | Червоний D19 та зелений контроль, політика й ціна релізу ([E-51–55](evidence-map.md#e-51)) |
| L14, лабораторна — завершено | [Фінальний звіт](https://github.com/Dmitriy004/paypilot-hw12-ci-quality-gate/blob/a4c3e2391fba21840d97506c750c65a3d47b63e9/evals/healer/heal_report.md) | code e977a27aaed8289aed07d1b6b1f0946c69b8e873; evidence a4c3e2391fba21840d97506c750c65a3d47b63e9 | Історична лабораторна, власний N6 і межі висновку ([E-56–60](evidence-map.md#e-56)) |
| L14 | [ДЗ13 — CI healer](https://github.com/Dmitriy004/paypilot-hw13-ci-healer) | [863534e3ce7bea5c72ccff15f1c74d7aa0448e70](https://github.com/Dmitriy004/paypilot-hw13-ci-healer/tree/863534e3ce7bea5c72ccff15f1c74d7aa0448e70) | Вимір N10, окремий B4 PR з незмінним гейтом, E61–64 |

## Декларація використання ШІ

Використав ШІ для читання матеріалів, підготовки робочих документів і скрипту повтору C-07, звірки чисел та посилань. У робочу версію включив структуру за шаблонами, розрахунки з названими припущеннями й аналіз первинних спанів. Відхилив трактування нуля з п’яти як відсутності ризику, чистого профілю як уже встановленого виправлення та збереження факту як доказу створення спору: ці висновки не підтверджуються станом системи. Особисто переробив рекомендацію та запит ресурсу в брифі, висновки postmortem та відповіді на питання ментора; зберіг межі вимірювання й відділення скарги від підтвердженої втрати контексту.

## Межі

Навчальні частоти не переношу на реальних клієнтів; незалежність людського еталону й повна собівартість не доведені. Старі відхилення протоколів і запасні джерела збережено в Evidence Map. Серверної production-правки чи гарантії відсутності повтору не заявляю. Критерії та [обов’язкову постзадачу](post-task-checklist.md) перевіряю перед здачею; [AGENTS.md](AGENTS.md) зберігає правила особистої переробки.

## Здача

Фінал відправив 08.12.2026. Під час здачі GoIT показував **«Завдання на перевірці»**; цей історичний статус не означав зарахування. Здана редакція документів — [e774dd0273cd7b6b424a5fc360e1dfdcc8556e52](https://github.com/Dmitriy004/aiq-final/tree/e774dd0273cd7b6b424a5fc360e1dfdcc8556e52); наступний службовий коміт лише фіксує статус. Бриф — 793 слова, postmortem — 558 без таблиці; ключі відсутні, дані та висновок no-go незмінні ([E-72](evidence-map.md#e-72)).

Отримав три питання письмового захисту. Підготував [відповіді](answers.md) і [методику](docs/defense-method.md): до 150 слів кожна, з цифрою, E-ID та наслідком для бізнесу. Перша ітерація зарахована; захист відправив 09.12.2026, його зарахування ще очікую. Відповіді особисто переробив і скоротив до ліміту. Строк — 2 дні від отримання питань ([E-73–76](evidence-map.md#e-73)).

Повторна здача: [answers.md на відправленому коміті ae2c02f](https://github.com/Dmitriy004/aiq-final/blob/ae2c02f58ed827ef7e9e89e83faf3980369ad0e9/answers.md). Коментар ментору опубліковано; GoIT підтвердив «Завдання на перевірці». Відповіді — 135, 131 і 128 слів; нових платних прогонів немає ([E-77](evidence-map.md#e-77)).
