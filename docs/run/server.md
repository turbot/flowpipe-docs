---
title: Flowpipe Server
sidebar_label: Flowpipe Server
---

# Flowpipe Server

By default, most Flowpipe commands run in client-only mode.  For example, `flowpipe pipeline run` will parse and load a mod from the current directory (or `--mod-location`), run the pipeline, print the results, and then exit. This makes it easy to run pipelines on an ad hoc basis - just run the command.

But what if you want to run a pipeline at regular intervals, or in response to an event?  Flowpipe [triggers](/docs/flowpipe-hcl/trigger) provide that capability.  To use triggers, you must run Flowpipe in server mode.  The `flowpipe server` command runs Flowpipe in server mode in the foreground: 

```bash
flowpipe server
```

Once it is running you can connect to from another terminal with the `--host` argument:
```bash
flowpipe pipeline list --host local
flowpipe pipeline run my_pipeline --host local
flowpipe trigger list --host local

```

Like all Flowpipe commands, `flowpipe server` will load the mod from the current directory by default, but you can specify a different directory with `--mod-location`:
```bash
flowpipe server --mod-location ~/my_flowpipe_mod
```

By default, Flowpipe listens on `localhost` only. You can pass `--listen network` to listen on all network interfaces instead. See [Run Flowpipe as a shared server](#run-flowpipe-as-a-shared-server) first:
```bash
flowpipe server --listen network
```

Flowpipe listens on port 7103 by default, but you can use the `--port` argument to use a different one:
```bash
flowpipe server --port 7104
```

While the server is running, Flowpipe will watch your mod files for changes and automatically update the server.  You can disable this with the `--watch` argument if you prefer not to update the server instance as the files change:
```bash
flowpipe server --watch=false
```

Often it is simpler to manage all of these settings with a [workspace](/docs/run/workspaces) instead. For example, you can add a `workspace` to your workspaces file (`~/.flowpipe/config/workspaces.fpc`):

```hcl
workspace "my_server" {
  listen = local
  port   = 7104
  host   = http://localhost:7104
  watch  = false
}
```

And then use the `--workspace` flag when you start the server:
```bash
flowpipe server --workspace my_server
```

and when you run other Flowpipe commands against that server:
```bash
flowpipe trigger list --workspace my_server
```

## Run Flowpipe as a shared server

The Flowpipe API has no authentication. Anyone who can reach the server can run pipelines and read variables. This is why the server listens on `localhost` only by default.

To let other machines reach the server, set `--listen network` (or `FLOWPIPE_LISTEN=network`). Flowpipe prints a warning when you do. Restrict access with a firewall or a proxy.

```bash
flowpipe server --listen network
```

### Run behind a proxy

If a reverse proxy serves Flowpipe under its own name, add that name with `--allowed-hosts` (or `FLOWPIPE_ALLOWED_HOSTS`). It applies with `--listen local`. `localhost` and loopback IP addresses are always allowed. A name that starts with a dot, such as `.example.com`, also matches its subdomains.

```bash
flowpipe server --allowed-hosts flowpipe.example.com
```

Flowpipe rejects control API requests from web pages on other sites.

### Expose only the public paths

Some Flowpipe features need to be reachable from outside, such as webhooks, forms and Slack. These paths are public. They are under `/api/latest/` and `/api/v0/`:

| Path | Used for
|-|-
| `hook/*` | HTTP triggers
| `form/*` | Input forms
| `integration/slack/*` | Slack integration
| `integration/msteams/*` | Microsoft Teams integration
| `service` | Health check

A hash in the URL guards each `hook`, `form`, `integration/slack` and `integration/msteams` path. The `service` path only reports that the server is up. The static `/form/*` UI is also public.

Keep every other `/api/` path private. Those paths run pipelines and return variables, and they have no authentication.

### Use a tunnel

A tunnel such as [ngrok](https://ngrok.com/) works with the default settings. Point the tunnel at `http://localhost:7103`, and set `--base-url` to the tunnel URL:

```bash
ngrok http 7103
flowpipe server --base-url https://0000-1111-2222.ngrok-free.app
```
