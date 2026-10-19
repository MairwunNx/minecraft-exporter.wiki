The [minecraft-grafana](https://github.com/MairwunNx/minecraft-grafana) dashboard draws every metric the exporter serves, plus live chat and event tables read straight from WorldAPI. It's on grafana.com as [25941](https://grafana.com/grafana/dashboards/25941).

## Import it

1. Make sure Prometheus scrapes the exporter, as [Prometheus](Prometheus) shows, and Grafana has that Prometheus as a data source.
2. In Grafana, open Dashboards → New → Import.
3. Enter `25941`, or upload [`minecraft.json`](https://github.com/MairwunNx/minecraft-grafana/releases/latest/download/minecraft.json) from the latest release.
4. Pick your Prometheus and import.
5. Pick a server in the “Server” variable at the top.

The dashboard picks its data sources through variables, so a provisioned copy needs no editing. [`examples/`](https://github.com/MairwunNx/minecraft-exporter/tree/master/examples) in this repository shows a provisioned setup, and [Installation](Installation#the-whole-stack-from-examples) starts it.

## Chat and event tables

These tables ask WorldAPI directly through Grafana's Infinity data source, with a WorldAPI token that has `events:read`, and `chat:read` for chat. minecraft-grafana's README says how to set it up.

## Panels with a token

Panels for the host, the console, plugins, crowded worlds, positions, and chat stay empty until the exporter reads with a [token](WorldAPI-token) that has their permission. The dashboard's “Exporter” row shows which endpoints the token opens.

> [!WARNING]
> Every viewer of a Grafana can send any query to its data sources. Keep a Grafana with these metrics private: turn anonymous access off and keep it behind a login.

Next: [Metrics](Metrics).
