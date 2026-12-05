# docker-pg-grafana

[English](#english) | [Русский](#русский)

---

> **Статус проекта:** legacy-стенд. Его сценарий PostgreSQL + Grafana заменён более полной инфраструктурой в [`infra-lab`](https://github.com/danarieel/infra-lab). Дальнейшее развитие мониторинга, баз данных и self-hosted сервисов ведётся там. Этот репозиторий сохранён для истории; приведённые ниже команды и demo-учётные данные относятся к старому учебному стенду и не предназначены для развёртывания новых систем.
>
> **Project status:** legacy lab. Its PostgreSQL + Grafana use case is superseded by the more complete infrastructure in [`infra-lab`](https://github.com/danarieel/infra-lab). Further work on monitoring, databases, and self-hosted services takes place there. This repository is retained for project history; the commands and demo credentials below describe the old learning setup and must not be used for new deployments.


## Русский

Инфраструктурный пет-проект: локальный стек PostgreSQL + Grafana в Docker Compose для визуализации данных.

### Что делает
Разворачивает базу данных PostgreSQL, автоматически заполняет её сгенерированными данными (50 000 строк) и поднимает Grafana с готовым дашбордом для визуализации.

![Dashboard](docs/dashboards.png)

### Стек
Docker, Docker Compose, PostgreSQL 16, Grafana, SQL.

### Быстрый старт
```bash
docker compose up -d
```
* Grafana: `http://localhost:3001` (admin/admin)
* PostgreSQL: `localhost:5433` (user: demo, password: demo, db: demo)

**Внимание:** Учётные данные (admin/admin и demo/demo) предназначены только для локального запуска. В production их нужно менять.

### Что ломалось и как починил
1. Ошибка `Are you trying to mount a directory onto a file` при монтировании `seed.sql`. Docker Desktop на Windows иногда создаёт папку вместо отсутствующего файла при монтировании. Удалил папку, создал файл заново и запустил `docker compose down -v`.
2. Ошибка синтаксиса в `seed.sql` (случайно попали строки `cat <<EOF`). Очистил файл, оставил только чистый SQL.
3. Grafana не видела базу по `localhost:5432`. Внутри Docker-сети Grafana должна обращаться к базе по имени сервиса: `db:5432`.

### Ограничения
- Данные генерируются случайно при первом старте (seed).
- Нет авторизации в Grafana (стандартная admin/admin).

### Лицензия
MIT

---

## English

Infrastructure pet project: local PostgreSQL + Grafana stack in Docker Compose for data visualization.

### What it does
Deploys a PostgreSQL database, automatically seeds it with generated data (50,000 rows), and starts Grafana with a pre-provisioned dashboard.

![Dashboard](docs/dashboards.png)

### Stack
Docker, Docker Compose, PostgreSQL 16, Grafana, SQL.

### Usage
```bash
docker compose up -d
```
* Grafana: `http://localhost:3001` (admin/admin)
* PostgreSQL: `localhost:5433` (user: demo, password: demo, db: demo)

**Warning:** Credentials (admin/admin and demo/demo) are for local use only. Change them in production.

### What broke and how I fixed it
1. `Are you trying to mount a directory onto a file` error when mounting `seed.sql`. Docker Desktop on Windows sometimes creates a folder instead of a missing file during mounting. Removed the folder, recreated the file, and ran `docker compose down -v`.
2. Syntax error in `seed.sql` (accidentally included `cat <<EOF` lines). Cleaned the file, left only pure SQL.
3. Grafana couldn't reach the database via `localhost:5432`. Inside the Docker network, Grafana must use the service name: `db:5432`.

### Limitations
- Data is randomly generated on first start (seed).
- No Grafana auth (default admin/admin).

### License
MIT