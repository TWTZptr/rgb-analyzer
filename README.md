# Packmate

### [[EN](README_EN.md) | RU]

Стартер для быстрого запуска Packmate.

### Запуск
1. `git clone https://gitlab.com/packmate/starter.git packmate-starter && cd packmate-starter`
2. Изменить настройки в файле `.env` по [инструкции](https://gitlab.com/packmate/Packmate/-/blob/master/docs/SETUP.md)
3. `sudo docker compose up -d`
4. Начать пользоваться Packmate по [инструкции](https://gitlab.com/packmate/Packmate/-/blob/master/docs/USAGE.md)

### Возможные проблемы
* `ERROR: Invalid interpolation format for "packmate" option in ...` - убедитесь, что вы используете `docker compose` (Docker Compose V2), а не `docker-compose` (Docker Compose V1)
* `docker: 'compose' is not a docker command` - установите последнюю версию Docker

![Скриншот интерфейса](https://gitlab.com/packmate/Packmate/-/raw/master/screenshots/Screenshot.png)