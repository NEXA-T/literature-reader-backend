# literature-reader-backend

Бэкенд читалки с ИИ-помощником: анализ выделенных фрагментов текста через GigaChat
(перевод, контекстный смысл, этимология/сленг, промпт для иллюстрации) и генерация
книжных иллюстраций с кэшированием ответов и изображений.

## Быстрый запуск

### Docker (рекомендуется)

```bash
cp .env.example .env
docker compose up --build
```

Сервис доступен на https://john-fiber-reuse.ngrok-free.dev

## Локально без Docker
bash
python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate   # Linux/macOS
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000

## Демо-стенд одной командой (Windows)
cmd
run_demo.bat
Скрипт проверяет Docker и ngrok, поднимает контейнеры, ждёт запуска бэкенда,
открывает ngrok-туннель и выводит публичные ссылки на Swagger и health check.

## Конфигурация
Скопируйте .env.example в .env и заполните:

## Переменная	Назначение
GIGACHAT_AUTH_KEY	Authorization Key из личного кабинета GigaChat
GIGACHAT_CLIENT_ID / GIGACHAT_CLIENT_SECRET	Альтернатива Authorization Key
GIGACHAT_SCOPE	GIGACHAT_API_PERS (физлица), GIGACHAT_API_B2B, GIGACHAT_API_CORP
GIGACHAT_MODEL	Модель для анализа текста (по умолчанию GigaChat-2-Max)
GIGACHAT_IMAGE_MODEL	Модель для генерации изображений (по умолчанию GigaChat-2)
GIGACHAT_CA_BUNDLE	Путь к PEM-сертификату НУЦ Минцифры
GIGACHAT_TIMEOUT_SECONDS	Общий таймаут LLM (по умолчанию 8 с)
GIGACHAT_CACHE_TTL_SECONDS	TTL кэша результатов анализа (по умолчанию 300 с; 0 отключает)

Ключи и токены не коммитятся. .env добавлен в .gitignore.

## API
Метод	Путь	Назначение
GET	/api/v1/health	Проверка доступности сервиса
POST	/api/v1/explain	Анализ выделенного фрагмента: перевод, смысл, этимология, промпт для картинки
POST	/api/v1/generate-image	Генерация иллюстрации по промпту
Пример запроса к /explain:

json
{
  "selected_text": "bite the bullet",
  "context": "At breakfast she decided to bite the bullet and confess.",
  "book_title": "Учебный пример"
}
Поля ответа: translation, context_meaning, slang_or_etymology, image_prompt.
slang_or_etymology и image_prompt могут быть null.

## Надёжность LLM и кэширование
Общий дедлайн 8 секунд на OAuth, генерацию и повторы; при превышении — 504.

TTL-кэш валидированных результатов (process-local, до 256 записей).
Ключ включает проект/модель/промпт; коллизии хэша защищены проверкой полного контекста.

Повтор только при некорректном JSON (до 2 попыток), с сохранением исходного ввода.

Ошибки провайдера возвращаются как 502/503 без утечки сырого ответа модели.

Подробности и замеры: docs/llm-reliability-and-cache.md,
docs/llm-cache-measurement.json.

## Генерация иллюстраций
ImageGenerationClient: submit → polling с интервалом 1.5 с → готовые байты или
помеченный fallback (SVG-обложка).

Рабочее ожидание ограничено 50 секундами; при таймауте возвращается заглушка.

Кэш изображений привязан к модели и промпту; fallback-результаты не кэшируются.

Демонстрационные арты подготовлены офлайн с ожиданием до 90 с и явно помечены
в docs/demo-assets/README.md.

## Литературный анализ: контракт задачи №11
Актуальный системный промпт: prompts/literary-analysis-task11.txt.

Реальные ответы и оценка

Пять JSON-тестов

Передача для валидации

Старые материалы в calibration/archive/pre-task11 сохранены для истории и больше
не задают контракт. Схемы mock в app/ согласуются с отдельной реализацией.

## Изолированный GigaChatClient (#25)
Настройка, пример вызова, валидация и повтор.
Лог реального успешного вызова.

Сервис возвращает строгий Pydantic-объект с полями контракта №11; подключение к
FastAPI выполняется отдельно.

## iOS и запасной сценарий PWA (#65, #69)
Технический аудит iOS, требования к подписи и план адаптации.

У команды нет macOS. Нативная сборка iOS и тестирование на Mac сейчас не выполняются.
Оценка работ из аудита предварительная и требует проверки на Mac с Xcode и физическом
iPhone после получения доступа.

Запасной вариант — веб-версия PWA, открываемая в Safari и добавляемая на экран iPhone.
Её можно собирать на Windows/Linux и распространять по HTTPS без Mac и платной подписки
Apple Developer Program. Сценарий требует адаптации хранения EPUB и проверки
веб-совместимости; готовая PWA пока не подтверждена.
План PWA, ограничения и проверка на iPhone.