# ci-workflows

Wiederverwendbare GitHub-Actions-Workflows (`workflow_call`) fuer Build, Lint, Test und Deploy. Dieses Repo ist oeffentlich und enthaelt bewusst **keine** Server-Informationen, Zugangsdaten oder Secrets. Alle Werte kommen als Inputs, Secrets und Variablen des aufrufenden Repos.

Aufruf per Tag, nie `@main`:

```yaml
jobs:
  deploy:
    uses: winSC1ENCE/ci-workflows/.github/workflows/deploy-ssh.yml@v1
    with:
      app: myapp
      environment: production
      compose-file: compose.yml
      health-path: /health
```

Alle Actions sind auf Commit-SHA gepinnt (Kommentar mit Version). Geprueft mit `actionlint` (Docker-Image `rhysd/actionlint`, enthaelt shellcheck). Werte aus Inputs, Secrets und Variablen gehen immer ueber `env:` an die Schritte, nie direkt in `run:`.

## build-push.yml
Buildx-Build und Push nach `ghcr.io/<owner>/<name>` (Name kleingeschrieben). Tags: `<git-sha>` (40 Zeichen), `main` (nur Default-Branch), `vX.Y.Z` bei Release-Tag. `packages: write` nur in diesem Workflow, Login mit `GITHUB_TOKEN`. Check-Name pro Image fest `build (<name>)` (ohne Build-Args), geeignet als Pflicht-Check in Rulesets.

| Input | Pflicht | Standard | Bedeutung |
|---|---|---|---|
| `images` | ja | | JSON-Array, je Eintrag `name`, `context`, optional `dockerfile`, `target`, `build-args` (Zeilen `KEY=VALUE`). Beispiel `[{"name":"app-backend","context":"./backend","target":"runtime"}]` |
| `push` | nein | `true` | `false` baut nur (Pull Requests) |

## deploy-ssh.yml
SSH an einen forced command auf dem Zielserver, uebertraegt die Compose-Datei per stdin, danach externer Smoke-Test (12 Versuche im Abstand von 10 s). Ein Deploy pro App gleichzeitig. Tag = `github.sha`.

| Input | Pflicht | Standard | Bedeutung |
|---|---|---|---|
| `app` | ja | | App-Name, den der Zielserver erlaubt |
| `environment` | ja | | GitHub Environment des aufrufenden Repos, z. B. `production` |
| `compose-file` | ja | | Pfad der `compose.yml` im aufrufenden Repo |
| `health-path` | ja | | z. B. `/health` |
| `ready-path` | nein | leer | zweiter Pfad |

Secrets `DEPLOY_SSH_KEY` und `DEPLOY_KNOWN_HOSTS` legt das aufrufende Repo als **Repository-Secrets** an und uebergibt sie im Aufruf (`secrets:`). Variablen `DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_URL` kommen aus dem Environment des aufrufenden Repos. Environment-Secrets sind in einem wiederverwendeten Workflow nicht nutzbar (im Selbsttest kamen sie leer an, auch mit Deklaration in `workflow_call`): Der Aufruf-Job darf kein `environment` haben und kann sie deshalb nicht lesen.

## lint-test-python.yml
uv (`uv sync --locked`), `ruff check`, optional `black --check`, `mypy`, optional `bandit`, `pytest`.

| Input | Standard | Bedeutung |
|---|---|---|
| `working-directory` | `.` | Verzeichnis mit `pyproject.toml` und `uv.lock` |
| `python-version` | `3.13` | |
| `black` | `false` | `black --check .` ausfuehren |
| `mypy-args` | `--strict .` | Argumente fuer `mypy` |
| `bandit-args` | leer | Argumente fuer `bandit -q`, leer ueberspringt |
| `pytest-args` | leer | zusaetzliche Argumente fuer `pytest` |
| `coverage-min` | leer | Mindest-Coverage in Prozent (`--cov --cov-fail-under`), leer = kein Gate |

## lint-test-node.yml
`npm ci`, danach jedes Skript aus `scripts` per `npm run`, optional Playwright.

| Input | Standard | Bedeutung |
|---|---|---|
| `working-directory` | `.` | Verzeichnis mit `package.json` und `package-lock.json` |
| `node-version` | `22` | |
| `scripts` | `lint test` | Leerzeichen-getrennte npm-Skripte, z. B. `lint typecheck test build` |
| `playwright` | `false` | Chromium installieren und E2E-Skript ausfuehren |
| `e2e-script` | `test:e2e` | npm-Skript fuer E2E |

## Selbsttest
`.github/workflows/selftest.yml` (manuell starten) deployt eine Dummy-App (`templates/selftest/compose.yml`, nginx) ueber `deploy-ssh.yml` ins Environment `production` dieses Repos. Variante `fail` nutzt `templates/selftest/compose-fail.yml` mit absichtlich fehlschlagendem Healthcheck und muss rot enden (Rollback-Test). Die Secrets und Variablen des Environments gehoeren nur fuer die Dauer des Tests hierher und werden danach geloescht.
