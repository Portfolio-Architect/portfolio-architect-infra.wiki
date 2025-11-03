# The API Contract (V1)

This document is the single source of truth for the API between the **Orchestrator (Java)** and the **AI Agent (Python)**. This contract is sacred. Any changes must be discussed and agreed upon by both developers.

## The Guiding Principle: Asynchronous Workflow

A full code analysis can take a long time and will cause a standard HTTP request to time out. Therefore, our workflow is **asynchronous** and consists of two separate API calls:

1.  The Orchestrator **POSTs** a new job to the AI Agent. The Agent accepts the job and immediately returns a unique `jobId`.
2.  The Orchestrator then **GETs** the status of that job using the `jobId` until the status is `COMPLETED` or `FAILED`.

---

## Endpoint 1: Submit an Analysis Job

This endpoint starts a new analysis process.

*   **Method:** `POST`
*   **URL:** `/api/v1/analyze`

### Request Body (from Orchestrator to AI Agent)

A simple JSON object containing the URL of the public repository to analyze.

```json
{
  "repoUrl": "https://github.com/some-user/their-portfolio.git"
}
```

### Responses

#### ✅ Success Response (`HTTP 202 Accepted`)

This code means "I have received your request and have started processing it." The body contains the unique ID for the job, which the Orchestrator **must** save.

```json
{
  "jobId": "a7d9b1e0-c3f5-4a8e-9d1b-2c6f7a8b9c0d"
}
```

#### ❌ Error Response (`HTTP 400 Bad Request`)

This is returned if the request body is malformed or the `repoUrl` is invalid.

```json
{
  "error": "Invalid or missing 'repoUrl' in request body."
}
```

---

## Endpoint 2: Retrieve Analysis Results

This endpoint checks the status and retrieves the results of a previously submitted job.

*   **Method:** `GET`
*   **URL:** `/api/v1/results/{jobId}` (e.g., `/api/v1/results/a7d9b1e0-...`)

### Responses

#### ✅ Success Response (`HTTP 200 OK`)

This is returned if the `jobId` is valid. The `status` field in the response body determines the state of the job.

**Status: `PROCESSING`**
The job is still running. The Orchestrator should wait and poll this endpoint again in a few seconds.

```json
{
  "jobId": "a7d9b1e0-c3f5-4a8e-9d1b-2c6f7a8b9c0d",
  "status": "PROCESSING"
}
```

**Status: `COMPLETED`**
The job finished successfully. The body now contains the full analysis report.

```json
{
  "jobId": "a7d9b1e0-c3f5-4a8e-9d1b-2c6f7a8b9c0d",
  "status": "COMPLETED",
  "analysis": {
    "seoScore": 85,
    "codeQualityScore": 72,
    "suggestions": [
      "Add alt tags to all <img> elements.",
      "Your main CSS file could be minified to improve load times.",
      "Consider adding meta descriptions to your HTML head for better SEO."
    ]
  }
}
```

**Status: `FAILED`**
The job failed during processing (e.g., the Git repo was private, or the LLM call failed). The `error` field contains details.

```json
{
  "jobId": "a7d9b1e0-c3f5-4a8e-9d1b-2c6f7a8b9c0d",
  "status": "FAILED",
  "error": "Failed to clone repository. Please ensure it is public and the URL is correct."
}
```

#### ❌ Error Response (`HTTP 404 Not Found`)

This is returned if the provided `jobId` does not exist.

```json
{
  "error": "No analysis job found with the provided ID."
}
```


# API Контракт (V1)

Этот документ является единственным источником правды об API между **Оркестратором (Java)** и **AI Агентом (Python)**. Этот контракт священен. Любые изменения должны быть обсуждены и согласованы обоими разработчиками.

## Главный Принцип: Асинхронный Процесс

Полный анализ кода может занять много времени, что приведет к тайм-ауту стандартного HTTP-запроса. Поэтому наш процесс **асинхронный** и состоит из двух отдельных вызовов API:

1.  Оркестратор отправляет **POST**-запрос на создание новой задачи для AI Агента. Агент принимает задачу и немедленно возвращает уникальный `jobId`.
2.  Затем Оркестратор запрашивает **GET**-запросом статус этой задачи, используя `jobId`, до тех пор, пока статус не станет `COMPLETED` или `FAILED`.

---

## Эндпоинт 1: Отправить Задачу на Анализ

Этот эндпоинт запускает новый процесс анализа.

*   **Метод:** `POST`
*   **URL:** `/api/v1/analyze`

### Тело Запроса (от Оркестратора к AI Агенту)

Простой JSON-объект, содержащий URL публичного репозитория для анализа.

```json
{
  "repoUrl": "https://github.com/some-user/their-portfolio.git"
}
```

### Ответы

#### ✅ Успешный Ответ (`HTTP 202 Accepted`)

Этот код означает: "Я получил ваш запрос и начал его обработку". Тело ответа содержит уникальный ID для задачи, который Оркестратор **обязан** сохранить.

```json
{
  "jobId": "a7d9b1e0-c3f5-4a8e-9d1b-2c6f7a8b9c0d"
}
```

#### ❌ Ответ с Ошибкой (`HTTP 400 Bad Request`)

Возвращается, если тело запроса некорректно или `repoUrl` недействителен.

```json
{
  "error": "Неверный или отсутствующий 'repoUrl' в теле запроса."
}
```

---

## Эндпоинт 2: Получить Результаты Анализа

Этот эндпоинт проверяет статус и получает результаты ранее отправленной задачи.

*   **Метод:** `GET`
*   **URL:** `/api/v1/results/{jobId}` (например, `/api/v1/results/a7d9b1e0-...`)

### Ответы

#### ✅ Успешный Ответ (`HTTP 200 OK`)

Возвращается, если `jobId` действителен. Поле `status` в теле ответа определяет состояние задачи.

**Статус: `PROCESSING`**
Задача все еще выполняется. Оркестратор должен подождать и повторить запрос к этому эндпоинту через несколько секунд.

```json
{
  "jobId": "a7d9b1e0-c3f5-4a8e-9d1b-2c6f7a8b9c0d",
  "status": "PROCESSING"
}
```

**Статус: `COMPLETED`**
Задача успешно завершена. Тело ответа теперь содержит полный отчет об анализе.

```json
{
  "jobId": "a7d9b1e0-c3f5-4a8e-9d1b-2c6f7a8b9c0d",
  "status": "COMPLETED",
  "analysis": {
    "seoScore": 85,
    "codeQualityScore": 72,
    "suggestions": [
      "Добавьте alt-теги ко всем элементам <img>.",
      "Ваш основной CSS-файл можно минимизировать для улучшения времени загрузки.",
      "Подумайте о добавлении мета-описаний в <head> вашего HTML для лучшего SEO."
    ]
  }
}
```

**Статус: `FAILED`**
Задача завершилась с ошибкой во время обработки (например, Git-репозиторий был приватным или вызов LLM не удался). Поле `error` содержит детали.

```json
{
  "jobId": "a7d9b1e0-c3f5-4a8e-9d1b-2c6f7a8b9c0d",
  "status": "FAILED",
  "error": "Не удалось клонировать репозиторий. Убедитесь, что он публичный и URL указан верно."
}
```

#### ❌ Ответ с Ошибкой (`HTTP 404 Not Found`)

Возвращается, если предоставленный `jobId` не существует.

```json
{
  "error": "Задача на анализ с предоставленным ID не найдена."
}
```