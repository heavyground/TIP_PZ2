# myapp

Учебный Go-проект со структурой cmd/internal/utils.

## Запуск

go run ./cmd/myapp

Сервер слушает :8080.

## Маршруты

- `/` — текст
- `/ping` — JSON `{"status":"ok","time":"..."}`
- `/fail` — JSON-ошибка 400

## Структура

- `cmd/myapp/main.go` — вход
- `internal/app/` — приложение и хендлеры
- `utils/` — логгер и JSON-утилиты
