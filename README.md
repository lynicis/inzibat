# ![Inzibat — Mock HTTP APIs. Proxy live routes. One Go binary.](.github/inzibat.png)

[![Release Version](https://img.shields.io/github/v/release/Lynicis/inzibat?label=version)](https://github.com/Lynicis/inzibat/releases)
[![Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=lynicis_inzibat&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=lynicis_inzibat)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=lynicis_inzibat&metric=coverage)](https://sonarcloud.io/summary/new_code?id=lynicis_inzibat)
[![License](https://img.shields.io/github/license/Lynicis/inzibat)](LICENSE)

**Record a real API response once. Run your tests without the live service.**

Inzibat is an HTTP mock and proxy server in a single Go binary. Define a fixed response for one route and forward another to staging, all in the same JSON, YAML, or TOML file.

## Quickstart

[Install with a package manager](#installation) or [download the archive for your platform](https://github.com/Lynicis/inzibat/releases/latest). If you use the archive, extract it and put the executable in a directory on your `PATH`.

In a new directory, save this as `inzibat.json`:

```json
{
  "serverPort": 8080,
  "routes": [
    {
      "method": "GET",
      "path": "/api/hello",
      "fakeResponse": {
        "statusCode": 200,
        "headers": { "Content-Type": "application/json" },
        "body": { "message": "Hello, World!" }
      }
    }
  ]
}
```

Run `inzibat start` in that directory. In a second terminal:

```console
$ curl http://localhost:8080/api/hello
{"message":"Hello, World!"}
```

Already cloned the repo? Run `inzibat start -c examples/quickstart.json` to use the [included config](examples/quickstart.json).

<details>
<summary>Turn a live API response into a local mock</summary>

Suppose your inventory service exposes `GET /stock/42` on port 8081. Stop the quickstart server and save this as `proxy.yaml`:

```yaml
serverPort: 8080
routes:
  - method: GET
    path: /stock/42
    requestTo:
      host: http://localhost:8081
      method: GET
      path: /stock/42
```

Run `inzibat start -c proxy.yaml --record`. In a second terminal, fetch the stock level and export the response while the proxy is running:

```sh
curl http://localhost:8080/stock/42
inzibat record export --format inzibat -o mocks.json
```

Stop the proxy, then run `inzibat start -c mocks.json`. Repeat the same `curl` command. You'll get the recorded stock level even if the inventory service is offline.

The export keeps the last response for each method and path. Record only test traffic and check the exported paths, headers, and bodies for secrets before sharing.

</details>

## Why Inzibat

Run the same config on your laptop and in CI. The binary needs no JVM, Node.js runtime, or desktop app.

Beyond static mocks, one config file gives you:

- **Proxying with a circuit breaker** — routes with `requestTo` forward to a real upstream. The breaker trips on network errors and 5xx (not 4xx), configurable globally and per route.
- **Traffic recording** — start with `--record` and Inzibat captures requests passing through, then exports them as a new Inzibat config. Record once against the real service, replay it as mocks.
- **Interactive route builder** — `inzibat create` is a terminal form that writes routes into your config file.
- **Schema-validated config** — set `$schema` to [examples/inzibat.schema.json](examples/inzibat.schema.json) for editor completion and validation, in JSON, TOML, or YAML.

What it deliberately does not do: responses are static — fixed status, headers, and body, no templating or scripted behaviour — and there is no web UI. If you need stateful request matching or response templating, WireMock is the better tool. If you want mocks inline in Go tests, use [`httptest`](https://pkg.go.dev/net/http/httptest).

## Installation

**Homebrew** (macOS, Linux — builds from source):

```bash
brew tap lynicis/tap
brew install inzibat
```

**Chocolatey** (Windows):

```powershell
choco install inzibat
```

**Scoop** (Windows):

```powershell
scoop bucket add inzibat https://github.com/lynicis/scoop-bucket.git
scoop install inzibat
```

**Binaries and Linux packages** — `tar.gz`/`zip` archives and `.deb`/`.rpm` packages for each release are on the [releases page](https://github.com/Lynicis/inzibat/releases). Asset names carry the version and platform, e.g. `inzibat_0.4.0_linux_amd64.deb`.

**From source** — needs Go 1.27+:

```bash
go install github.com/lynicis/inzibat@latest
```

## Usage

```bash
inzibat start                # serve ./inzibat.json
inzibat start -c api.yml     # any JSON, TOML, or YAML file
inzibat start -g             # use ~/.inzibat.config.json
inzibat start --record       # also capture passing traffic
inzibat create               # add a route interactively
inzibat list                 # print the routes a config defines
inzibat record list          # show captured requests
inzibat record export --format inzibat -o mocks.json   # traffic → mock config
inzibat record clear         # drop the capture
```

Commands resolve the config file in this order: `--config`/`-c`, then the `INZIBAT_CONFIG_FILE` environment variable, then `./inzibat.json`. The `-g`/`--global` flag uses `~/.inzibat.config.json` instead. Aliases: `start` = `s` `server` `start-server`, `create` = `c` `create-route`, `list` = `l` `ls` `list-routes`.

While recording, the server exposes an admin API: `GET /_inzibat/recorder/entries`, `GET /_inzibat/recorder/session`, and `POST /_inzibat/recorder/clear`.

## Configuration

The full shape is defined by [examples/inzibat.schema.json](examples/inzibat.schema.json); working configs in all three formats are under [examples/](examples/). The keys most people touch:

| Key | What it does |
|---|---|
| `serverPort` | Port to listen on (required) |
| `healthCheckRoute` | `true` adds `GET /health` returning 200 |
| `routes[].method` | One of `GET`, `POST`, `PUT`, `PATCH`, `DELETE` |
| `routes[].fakeResponse` | Static mock: `statusCode`, `headers`, `body` (object) or `bodyString` (raw string) |
| `routes[].requestTo` | Proxy: `host`, `path`, `method`, `passWithRequestBody`, `passWithRequestHeaders`, `inErrorReturn500` |
| `circuitBreaker` | Global breaker defaults; override per route with `requestTo.circuitBreaker` |

A route takes either `fakeResponse` or `requestTo`. If both are present, `requestTo` is served and the mock is dropped with a warning.

## Project status

Inzibat (Turkish for "military police") is under active, single-maintainer development. Releases follow [Semantic Versioning](https://semver.org/); until 1.0 the config format may change between minor versions. See [CHANGELOG.md](CHANGELOG.md) for release history and [ROADMAP.md](ROADMAP.md) for what is planned.

Support: [open an issue](https://github.com/Lynicis/inzibat/issues). Security reports follow [SECURITY.md](SECURITY.md). Contributions: [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
