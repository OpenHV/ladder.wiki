The entire architecture can be set up in a containerized environment using [Docker](https://github.com/docker/) images.

The following instructions only cover the Ladder and tournament website services. If you want to run an OpenHV game server with additional convenience features, check out the [game server docs](https://github.com/OpenHV/ladder/wiki/Game-Server).

### Build
```sh
docker build -t openhv/ladder:latest -f Dockerfile .
```

### Run

Run the ladder web service with the following commands:

```sh
docker run --name ladder -dit -p 8001:8000 -v $HOME/.config/openra/Replays/:/replays/:ro openhv/ladder:latest
```

Requires
```sh
docker restart ladder
```

Starts at http://127.0.0.1:8001

### Database
To update the database files, you can use `docker exec` as follows for the
`ladder` container:

```sh
docker exec -it ladder venv/bin/openhv-ladder -d instance/db-hv-all.sqlite3 /replays
docker exec -it ladder venv/bin/openhv-ladder -d instance/db-hv-2m.sqlite3 -p 2m /replays
```
