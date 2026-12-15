# ДЗ 10: плагіни, навички, DeepSeek Harness

Домашнє завдання за [умовою](https://gist.github.com/sunmeat/d15f8cd4f0c85659ae7cc5a23660baa1). Моя сфера — дизайн інтер'єру (креслення в AutoCAD).

## Завдання 1. Музичний трек

Новорічний поп-трек «Мандариновий Новий рік», згенерований в Suno.

🎧 **Послухати:**
- [Версія 1 (2:12)](https://suno.com/song/0c021193-832f-4859-b9ed-7af0b2ffd173)
- [Версія 2 (2:39)](https://suno.com/song/ea023750-88e5-49aa-b8ec-16f9aa293431)

- Текст, жанр, настрій і промпт стилю: [track/lyrics.md](track/lyrics.md)
- Стиль: `upbeat Russian New Year pop, festive, happy, sleigh bells, bright synths, claps, catchy chorus, female vocal, 120 bpm, major key`

## Завдання 2. ТОП-20 AI-плагінів

Задача: **робота дизайнера інтер'єру** (планування, рендер, матеріали, підбір меблів, презентація клієнту).

Дослідження: [plugins-research.md](plugins-research.md) — таблиця з 20 плагінів, ТОП-3 і висновок.

## Завдання 3. Власна AI-навичка

Навичка **`warm-floor-plan`** для Claude Code: план теплої підлоги для креслення AutoCAD (опитування, правила оформлення, відомість теплих підлог із підсумками).

- Опис: [skill/README.md](skill/README.md)
- Навичка: [skill/warm-floor-plan/SKILL.md](skill/warm-floor-plan/SKILL.md)
- Тести (3 запити): [skill/warm-floor-plan/tests/](skill/warm-floor-plan/tests/)

## Завдання 4. DeepSeek Harness + GitHub

DeepSeek Harness встановлено, провайдер — OpenRouter (OpenAI-сумісний API, `https://openrouter.ai/api/v1`), модель — `openrouter/free`. Авторизація GitHub — через GitHub CLI.

**1. Модель відповідає, агент просить дозвіл на клонування репозиторію:**

![Відповідь моделі](screenshots/1-model-reply-and-clone-approval.png)

**2. Агент клонував цей репозиторій, прочитав README.md і пояснив призначення проєкту:**

![Робота з GitHub](screenshots/2-github-readme-explained.png)

> Ключі API та токени в репозиторій не потрапляють.
