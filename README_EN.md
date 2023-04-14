# Packmate

### [EN | [RU](README.md)]

Use this starter to quickly start using Packmate.

### Usage
1. `git clone https://gitlab.com/packmate/starter.git packmate-starter && cd packmate-starter`
2. Change the settings in `.env` file using [instructions](https://gitlab.com/packmate/Packmate/-/blob/master/docs/SETUP_EN.md)
3. `sudo docker compose up -d`
4. Start using Packmate using [instructions](https://gitlab.com/packmate/Packmate/-/blob/master/docs/USAGE_EN.md)

### Troubleshooting
* `ERROR: Invalid interpolation format for "packmate" option in ...` - make sure you're using `docker compose` (Docker Compose V2), not `docker-compose` (Docker Compose V1)
* `docker: 'compose' is not a docker command` - install the latest version of Docker

![Screenshot of the UI](https://gitlab.com/packmate/Packmate/-/raw/master/screenshots/Screenshot.png)