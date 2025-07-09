The entire architecture can be set up in a containerized environment using [Docker](https://github.com/docker/) images.

The following instructions only cover the Ladder and tournament website services. If you want to run an OpenHV game server with additional convenience features, check out the [game server docs](https://github.com/OpenHV/ladder/wiki/Game-Server).

### Run

Export the path to your replay directory into the environment variable
`REPLAY_DIRECTORY`. Then run the RAGL or Ladder web service with the following
commands:

```sh
export REPLAY_DIRECTORY=$HOME/.config/openra/Replays/
docker run --name ladder -dit -p 8001:8000 -v $REPLAY_DIRECTORY:/replays/:ro openhv/ladder:latest
```

Starts at http://127.0.0.1:8001

### Update database

To update the database files, you can use `docker exec` as follows for the
`ladder` container:

```sh
docker exec -it ladder venv/bin/openhv-ladder -d instance/db-hv-all.sqlite3 /replays
```
