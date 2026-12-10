# API-WebAPI-Template
A template of communication between API and Web server in GoLang.

It contains two separate Go programs. `WorkerService` is a backend API that
hands out data, and `WebServer` serves a dashboard whose pages fetch that data
straight from the browser. Between them they demonstrate two ways of getting
live data onto a page: polling a JSON endpoint and listening to a server-sent
event stream. The data itself is hard-coded sample data.

## How it works

```mermaid
flowchart LR
    B[Browser]
    W["WebServer :8081<br/>HTML templates + static files"]
    A["WorkerService :8080<br/>JSON API"]
    S["WorkerService localhost:3000<br/>event stream"]
    B -- "GET /, /tables, ..." --> W
    B -- "GET /startPolling every second" --> A
    B -- "GET /startStream, /stopStream" --> A
    S -- "server-sent events" --> B
```

The web server only renders pages; it never calls the API itself. The
JavaScript in `WebServer/static/js/api/` does that from the browser, which is
why both servers enable CORS.

### WorkerService

| Address | Path | Behaviour |
| --- | --- | --- |
| `:8080` | `/startPolling` | Returns a fixed JSON list of tasks (`task`, `status`) |
| `:8080` | `/startStream` | Turns the event stream on. `200` if it was off, `201` if it was already on |
| `:8080` | `/stopStream` | Turns the event stream off. `200` if it was on, `202` if it was already off |
| `localhost:3000` | any | Server-sent event stream. While the stream is on, one sample employee record is broadcast to every connected client each second |

### WebServer

| Path | Page |
| --- | --- |
| `/` | Dashboard: a task list refreshed by polling, and an employee table and chart fed by the event stream |
| `/notifications`, `/tables`, `/typography` | Sample pages from the dashboard theme |
| `/static/` | CSS, JavaScript and fonts |

Pages are built with Go's `text/template` from the files in
`WebServer/templates/`. The front end is the Now UI Dashboard theme by
Creative Tim, with Bootstrap, jQuery, DataTables and Chart.js.

`WebServer` accepts these flags:

| Flag | Default | Meaning |
| --- | --- | --- |
| `-title` | `TemplateApplication` | Name shown in the page title and sidebar |
| `-web-port` | `8081` | Port the web server listens on |
| `-web-ip` | `localhost` | Stored but not currently used |
| `-api-ip`, `-api-port` | `localhost`, `8080` | Stored but not currently used; see limitations |

`WorkerService` takes no flags; its ports are fixed in the code.

## Windows
You'll need GoLang, to install it for Windows follow the article here:

https://golang.org/doc/install

> :warning: **Assuming you're in the root folder of the repository.**
```
cd WorkerService
go build -o WorkerService.exe .
.\WorkerService.exe
```
Open another terminal and navigate back to the root of the repository.
```
cd WebServer
go build -o WebServer.exe .
.\WebServer.exe
```

## Linux
As per windows you will need GoLang, to install it follow the guide here and select the Linux variation:

https://golang.org/doc/install

> :warning: **Assuming you're in the root folder of the repository.**
```
cd WorkerService && go build -o WorkerService . && ./WorkerService
```
Open another terminal and navigate back to the root of the repository.
```
cd WebServer && go build -o WebServer . && ./WebServer
```

Then open http://localhost:8081 in a browser. The web server must be started
from inside the `WebServer` directory because it loads `templates/` and
`static/` by relative path.

## Project layout

```
WorkerService/
  main.go               starts the API on port 8080
  worker/api.go         routes, server start/stop, the sample event generator
  worker/endpoints.go   handlers and the server-sent event broker
  worker/worker.go      Worker struct and logger
WebServer/
  main.go               flags and start-up
  routing/api.go        routes and server start/stop
  routing/endpoints.go  one handler per page
  routing/router.go     Router struct and logger
  templates/            base layout, sidebar, modal and page templates
  static/               theme CSS, fonts and JavaScript
  static/js/api/        polling and event stream client code
```

## Status and limitations

A template to copy from, not a finished application. Both programs compile
with a current Go toolchain.

- The browser scripts have the API addresses `http://localhost:8080` and
  `http://localhost:3000` written into them, so the `-api-ip` and `-api-port`
  flags have no effect and both services must run on the machine the browser
  is on.
- Known issue noted in `worker/api.go`: a disconnected stream client is only
  unregistered once the stream is active again.
- While the stream is switched off, the generator goroutine spins without
  sleeping and uses a full CPU core.
- `.travis.yml` builds and then starts each server, so the CI job would never
  finish as written.
