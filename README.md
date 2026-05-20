# Final Hour

Final Hour is an open-source audio game inspired by the Zombies mode in the Call of Duty series. This repository is organized as a monorepo with a Node.js/TypeScript server and a Python client.

## Repository Structure

```text
Final-Hour/
  server/   Node.js and TypeScript game server
  client/   Python game client, assets, and build scripts
```

## Requirements

### Server

* Node.js 24 LTS or newer
* npm 11 or newer
* A bash-compatible shell for `bootstrap.sh`

### Client

* Python 3.13.x
* Pipenv

Install Pipenv if needed:

```sh
python -m pip install --upgrade pip pipenv
```

## Setup

### Server

```sh
cd server
npm install
```

### Client

```sh
cd client
pipenv sync --dev
```

## Development

### Run the server

```sh
cd server
npm run dev
```

### Run the client

```sh
cd client
pipenv run python final_hour.py
```

## Production

Build and start the server:

```sh
cd server
npm run build
npm start
```

## Building the client

Before building, update `client/libs/version.py` with the new semantic version.

Then:

```sh
cd client
git tag -a X.Y.Z -m "Release X.Y.Z"
pipenv run build.bat
```

## Notes

To give your account contributor privileges in the game, add the account name in `server/contributors.txt`, commit, push, and update the server.

## License

This project is licensed under the GNU General Public License v3.0. See the license files in the project directories for details.
