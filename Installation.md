# Installation

## Installer repository

The cross-platform installer scripts are maintained in <https://github.com/efenow/get-tourbine>.

The Tourbine repository itself also documents these commands in `README.md`.

## Linux and macOS installer

```bash
curl -fsSL https://get.tourbine.efenow.xyz/install.sh | bash
```

The shell installer asks for one of two methods:

1. Docker, recommended by the script for servers and production.
2. npm, recommended by the script for local development.

The script downloads the `main` branch archive from `https://github.com/efenow/tourbine` by default. A version argument selects a `v<version>` tag.

## Windows PowerShell installer

```powershell
irm https://get.tourbine.efenow.xyz/install.ps1 | iex
```

The PowerShell installer offers the same Docker and npm choices. Its Docker path checks Docker Desktop and can offer installation through `winget`.

## Docker method

The Docker method uses the repository's `docker-compose.yml` and runs:

```bash
docker compose up -d --build
```

The Compose service builds the image from the repository `Dockerfile`.

The Docker image uses Node 22 Alpine in both build and runtime stages. The build stage installs `python3`, `make`, and `g++` before running `npm ci --omit=dev`; this supports the native `better-sqlite3` dependency.

## npm method

The npm method requires `node` and `npm`. It runs:

```bash
npm ci --omit=dev
npm start
```

The shell installer starts npm in the background and writes `tourbine.log` and `tourbine.pid` in the installation directory. The PowerShell installer starts `npm.cmd` and writes `tourbine.log`, `tourbine-error.log`, and `tourbine.pid`.

## Existing installations

If the installer finds an existing `docker-compose.yml` or `package.json`, it asks whether to update the Tourbine source before building. A failed Docker build or npm dependency installation also offers a fresh source download and retry.

## Source evidence

- Installer repository: `efenow/get-tourbine/install.sh`, `install.ps1`
- Application scripts: `package.json`
- Docker build: `Dockerfile`
- Compose setup: `docker-compose.yml`
- Repository installation section: `README.md`
