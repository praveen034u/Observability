# Local Observability (Jaeger)

A standalone, app-agnostic tracing backend using the Jaeger all-in-one image. Point any
application's OTLP exporter at this stack — no code or config changes to this repo are needed.

## Start

```
docker compose up -d
```

## Stop

```
docker compose down
```

## Ports

| Port  | Protocol | Purpose                                      |
|-------|----------|-----------------------------------------------|
| 16686 | HTTP     | Jaeger UI — http://localhost:16686            |
| 4317  | gRPC     | OTLP gRPC receiver                            |
| 4318  | HTTP     | OTLP HTTP receiver                            |
| 14268 | HTTP     | Jaeger Thrift collector (legacy SDKs)         |
| 6831  | UDP      | Jaeger agent compact thrift (legacy SDKs)     |

## Usage from any app

Configure your OpenTelemetry SDK/exporter to send traces to:

- gRPC: `http://localhost:4317`
- HTTP: `http://localhost:4318`

Then view traces in the Jaeger UI at http://localhost:16686.
