# Our Git Workflow: A Step-by-Step Guide

We use a simple **`main` + `feature-branch`** workflow.

**Step 1: Get the Latest Code**
Before starting anything new, make sure your local `main` branch is up to date:
```bash
git checkout main
git pull origin main
```

**Step 2: Create Your New Branch**
Create a new branch from `main`. Name your branch using the format: `feature/TICKET-ID-short-description`.
```bash
# Example for a ticket with ID "PA-12"
git checkout -b feature/PA-12-add-submit-endpoint```

**Step 3: Write Your Code & Tests**
This is where you do the work. Make small, frequent commits with clear messages. Remember to write tests alongside your code.

**Step 4: Push Your Branch to GitHub**
```bash
git push origin feature/PA-12-add-submit-endpoint
```

**Step 5: Open a Pull Request (PR)**
In GitHub, you'll see a prompt to create a Pull Request from your new branch. Fill out the description using the template (see below). Assign the other team member as a reviewer.

**Step 6: Review, Approve, and Merge**
The PR can only be merged into `main` after it has been reviewed, all checks have passed, and it has been approved.


# 1. Наш Git Workflow: Пошаговое Руководство

Мы используем простую схему работы **`main` + `feature-branch`** (основная ветка + ветка для новой фичи).

**Шаг 1: Получи Последний Код**
Перед тем как начать что-то новое, убедись, что твоя локальная ветка `main` обновлена:
```bash
git checkout main
git pull origin main
```

**Шаг 2: Создай Новую Ветку**
Создай новую ветку из `main`. Называй ветку в формате: `feature/ID-ЗАДАЧИ-краткое-описание`.
```bash
# Пример для задачи с ID "PA-12"
git checkout -b feature/PA-12-add-submit-endpoint
```

**Шаг 3: Напиши Код и Тесты**
Здесь ты выполняешь работу. Делай небольшие, частые коммиты с четкими сообщениями. Не забывай писать тесты параллельно с кодом.

**Шаг 4: Отправь Ветку на GitHub**
```bash
git push origin feature/PA-12-add-submit-endpoint
```

**Шаг 5: Открой Пул-Реквест (PR)**
В GitHub ты увидишь предложение создать Пул-Реквест из твоей новой ветки. Заполни описание, используя шаблон (см. ниже). Назначь другого члена команды в качестве ревьюера (проверяющего).

**Шаг 6: Ревью, Одобрение и Слияние (Merge)**
PR может быть слит в `main` только после того, как он был проверен, все проверки пройдены успешно и он был одобрен.