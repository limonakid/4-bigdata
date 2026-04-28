# Лаба 4 — готовый локальный запуск

Этот комплект собран по исходному ноутбуку:
- создаётся БД `test`
- создаётся таблица `logs`
- загружается `datasets/aggrigation_logs_per_week.csv`
- решаются задания 1–9

## Что нужно
- Docker Desktop
- VS Code
- Python
- файл `aggrigation_logs_per_week.csv` в папке `datasets`

## Структура папки
```text
lab4_rebuilt
  docker-compose.yml
  .env
  Task_4_PostGre_portal_logs_solved_local.ipynb
  datasets
    aggrigation_logs_per_week.csv
```

## docker-compose.yml
```yaml
services:
  postgres:
    image: postgres:16
    container_name: lab4-postgres
    environment:
      POSTGRES_DB: test
      POSTGRES_USER: student
      POSTGRES_PASSWORD: student
    ports:
      - "5433:5432"
    volumes:
      - pg_lab4_data:/var/lib/postgresql/data

volumes:
  pg_lab4_data:
```

## .env
```env
POSTGRESQL_HOST=localhost
POSTGRESQL_PORT=5433
POSTGRESQL_DB=test
POSTGRESQL_USER=student
POSTGRESQL_PASSWORD=student
CSV_PATH=datasets/aggrigation_logs_per_week.csv
```

## Как запускать
1. Открыть Docker Desktop
2. В терминале из папки проекта:
```powershell
docker compose up -d
```
3. Создать `.venv`:
```powershell
py -m venv .venv
Set-ExecutionPolicy -Scope Process Bypass
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install pandas==2.0.3 python-dotenv psycopg2-binary==2.9.9 ipykernel==6.29.5
python -m ipykernel install --user --name lab4_pg --display-name "Python (lab4_pg)"
```
4. Открыть ноутбук в VS Code
5. Выбрать kernel `Python (lab4_pg)`
6. Нажать `Run All`

## Важно
Если порт `5433` занят третьей лабой:
- либо останови старый контейнер:
```powershell
docker stop postgre-lab-demo-db
```
- либо смени в `docker-compose.yml` и `.env` порт на `5434`.
