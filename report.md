# Отчёт по лабораторной работе 3 (вариант 4)

**Предметная область (сквозной кейс ЛР № 1–2):** Фармацевтика и клинические исследования
**Дата прогона:** 2026-12-14 20:50

## 1–3. Модель, версия, авторизация
- Провайдер: `ollama`, модель: `qwen3.5:9b`, версия/сборка: `56671c2ab938`
- Параметры: temperature=0.0, seed=42, max_tokens=800
- Параметры Ollama: think=False, num_ctx=8192, presence_penalty=0.0; версия: ollama version is 0.40.22; GPU: Tesla T4, 15360 MiB
- Авторизация: локальная модель, ключи не нужны


## 4–5. Системный промпт и JSON Schema
Версия промптов v1.1; тексты — `prompts/`, хэши — `prompt_versions.md`.
Схема: `prompts/translation_schema.json` (segment_id, translation, used_terms, warnings);
проверка: синтаксис JSON → Pydantic → segment_id, непустой перевод, доля кириллицы ≥ 50 %.

## 6. Режимы zero / controlled / few-shot (12 сегментов) и сравнение с NMT
Доля валидных JSON-ответов, %: {'controlled': 100.0, 'fewshot': 100.0, 'zero': 100.0}

Соблюдение глоссария (22 вхождений терминов; ручных решений 35 из 35):

| system | occurrences | violations_auto | compliance_auto_% | false_positives | undecided | violations_checked | compliance_checked_% |
|---|---|---|---|---|---|---|---|
| zero | 22 | 7 | 68.2 | 2 | 0 | 5 | 77.3 |
| controlled | 22 | 1 | 95.5 | 1 | 0 | 0 | 100.0 |
| fewshot | 22 | 1 | 95.5 | 1 | 0 | 0 | 100.0 |
| MarianMT | 22 | 18 | 18.2 | 2 | 0 | 16 | 27.3 |
| NLLB | 22 | 8 | 63.6 | 1 | 0 | 7 | 68.2 |

Сводная таблица систем (задание Г):

| system | type | json_valid_% | mean_latency_s | violations_checked | compliance_checked_% | mixed_words | latin_words | length_ratio | same_as_reference |
|---|---|---|---|---|---|---|---|---|---|
| zero | LLM | 100.0 | 5.58 | 5 | 77.3 | 0 | 5 | 1.008 | 1 |
| controlled | LLM | 100.0 | 4.79 | 0 | 100.0 | 0 | 9 | 1.014 | 1 |
| fewshot | LLM | 100.0 | 3.7 | 0 | 100.0 | 0 | 6 | 1.006 | 1 |
| MarianMT | NMT | — | — | 16 | 27.3 | 0 | 9 | 1.026 | 0 |
| NLLB | NMT | — | — | 7 | 68.2 | 0 | 5 | 1.005 | 0 |

Разметка (controlled): bold: сохранена, list: сохранена, code: сохранена.
Модальность: модальных сегментов нет.
Смешанный алфавит / латиница (смешанные/латинские слова): zero: 0/5, controlled: 0/9, fewshot: 0/6, MarianMT: 0/9, NLLB: 0/5.

Рисунки:
- `figures/repair_effect.png`
- `figures/style_markers.png`
- `figures/terminology_compliance.png`

## 7. Анализ ошибок
Экспертных решений: 9

- **s001** → controlled: MarianMT искажает термин («Саркопания»), NLLB сливает числа («1027%» и «3037%»). LLM сохраняет «саркопению» и диапазоны 10–27% / 30–37%.
- **s002** → controlled: MarianMT даёт ложного друга «Скриншотный скрининг» (искажение screening). LLM и NLLB передают «Скрининг саркопении», controlled сохраняет глоссарный термин.
- **s004** → controlled: zero и NLLB нарушают глоссарий: «физическая производительность» вместо «физическая работоспособность». MarianMT даёт кальку «физической результативности»; controlled исправляет термин.
- **s005** → controlled: zero пишет «Динамометрия хвата», MarianMT — «ручной работы», NLLB — «за руку». Только controlled/fewshot дают нормативную «Кистевую динамометрию».
- **s007** → controlled: zero — «Биоэлектрический импедансный анализ», MarianMT — «анализ импульса», NLLB — «импидентности». controlled/fewshot строго передают «Биоимпедансный анализ (БИА)».
- **s008** → NLLB: zero и fewshot искажают аббревиатуру DXA («ДПХ», «ДВХ»), controlled оставляет непереведённое «whole-body». NLLB сохраняет DXA и даёт естественное «в режиме всего тела».
- **s009** → controlled: zero — «динамометрии хвата», MarianMT — «ручной работы», NLLB — бессмыслица «отключения динамиметрии ручной похват». controlled/fewshot сохраняют «кистевой динамометрии».
- **s010** → controlled: zero — «фенотип хрупкости», NLLB — «силу рукопожатия», MarianMT оставляет «et al.» и «хрупкий фенотип». controlled/fewshot дают «фенотип старческой астении».
- **s011** → fewshot: zero заменяет ASMI на русскую аббревиатуру ИМСКМ, MarianMT искажает термин («саркопсии»), NLLB теряет «конечностей». fewshot/controlled сохраняют ASMI и близки к эталону.

## 8. Terminology repair
Случаев: 5; нарушений до/после: 5 / 0; средний unchanged_ratio: 0.92. Подробно — `results/repair_cases.csv`.

## 9. Стиль A / B
Сегментов: 6; нарушений глоссария A/B: 1 / 0; см. `results/style_comparison.csv`.

## 10. Ограничения и вывод
Ограничения: 12 сегментов, одна модель, temperature=0.0; терминологическая QA — эвристика с ручным подтверждением.

Вывод: см. блок 14 ноутбука.
