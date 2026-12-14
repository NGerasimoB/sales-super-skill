# Sales Super Skill

**Подготовка к звонкам, разбор переписки и выбор следующего шага по сделке.**

Codex · 2026.12.14 · [English](README.en.md)

[Возможности](#features) · [Установка](#install) · [Команды](#commands) · [FAQ](#faq)

<a name="features"></a>

## Что делает навык

```text
$sales-super-skill Разбери диалог с покупателем. На какой вопрос менеджер так и не ответил?
```

Конкретная реплика, пропущенный вопрос и вариант ответа.

## Зачем это нужно

Если покупатель спросил про срок поставки, повторная презентация продукта не устраняет его сомнение. Разбор показывает, где разговор ушёл от задачи клиента.

## Как это работает

1. Передай контекст сделки и переписку.
2. Отдели слова покупателя от предположений менеджера.
3. Выбери следующий шаг и подготовь черновик.

<a name="install"></a>

## Установка

Скопируй в Codex:

```text
Установи в Codex навык из https://github.com/NGerasimoB/sales-super-skill, ветка main.
Перенеси содержимое корня с ресурсами, без .git, в $CODEX_HOME/skills/sales-super-skill/
(обычно ~/.codex/skills/sales-super-skill/). Сохрани локальные правки.
Проверь зависимости и доступность навыка. Не запускай рабочие задачи.
```

<details>
<summary><strong>Системные требования</strong></summary>

Codex · Windows / macOS / Linux

Достаточно Codex и исходных материалов. Для чтения CRM нужен отдельный разрешённый доступ.

</details>

<details>
<summary><strong>Ручная установка</strong></summary>

Скачай и распакуй [ZIP](https://github.com/NGerasimoB/sales-super-skill/archive/refs/heads/main.zip) или выполни:

```sh
git clone --depth 1 https://github.com/NGerasimoB/sales-super-skill.git
```

Скопируй содержимое распакованной папки без `.git` в `$CODEX_HOME/skills/sales-super-skill/`. Обычный каталог Codex: `~/.codex`, на Windows `%USERPROFILE%\.codex`. Проверь путь: `skills/sales-super-skill/SKILL.md`.

</details>

<details>
<summary><strong>Проверка, обновление и удаление</strong></summary>

В новом чате набери `$sales-super-skill` и проверь, что навык появился в списке. Для обновления сохрани свои изменения и замени только папку навыка свежей копией. Для удаления убери эту папку и открой новый чат.

</details>

<a name="commands"></a>

## Готовые команды

| Запрос | Результат |
| :--- | :--- |
| `$sales-super-skill Подготовь вопросы к первому звонку` | План разговора |
| `$sales-super-skill Сравни открытые сделки по готовности клиента` | Приоритеты с обоснованием |
| `$sales-super-skill Сократи предложение до одного абзаца` | Краткое объяснение ценности |

<a name="faq"></a>

## FAQ

<details>
<summary><strong>Нужна ли CRM?</strong></summary>

Для работы с переданным диалогом нет.

</details>

<details>
<summary><strong>Ответ отправится клиенту?</strong></summary>

Нет. Черновик и отправка разделены.

</details>

<details>
<summary><strong>История изменений</strong></summary>

2026.12.14 · Первая самостоятельная публикация этой сборки.

</details>

<details>
<summary><strong>Техническая документация</strong></summary>

- [SKILL.md](SKILL.md)
- [references/positioning-and-content-path.md](references/positioning-and-content-path.md)
- [references/buyer-value-and-sales-dialogue.md](references/buyer-value-and-sales-dialogue.md)

</details>

<details>
<summary><strong>Лицензия и источники</strong></summary>

[get-zeked/sales-super-skill](https://github.com/get-zeked/sales-super-skill) · [MIT](LICENSE)

</details>

---

Автор сборки: [NGerasimoB](https://github.com/NGerasimoB) · [Каталог навыков](https://github.com/NGerasimoB#readme)
