---
title: FLOWPIPE_ALLOWED_HOSTS
sidebar_label: FLOWPIPE_ALLOWED_HOSTS
---

# FLOWPIPE_ALLOWED_HOSTS
Sets the host names of `flowpipe server` besides `localhost`, as a comma-separated list. A name that starts with a dot, such as `.example.com`, also matches its subdomains. This value can only be set when the server is started. It is the same as the `--allowed-hosts` argument of [flowpipe server](/docs/reference/cli/server).

Set it to use the Flowpipe API through a reverse proxy, or by another name than `localhost`. You do not need it for webhooks, forms, Slack or Teams.

The API has no authentication, so the proxy must require a login. Without one, anyone who can reach the proxy can run pipelines and read variables. See [Run Flowpipe as a shared server](/docs/run/server#run-flowpipe-as-a-shared-server).

- It applies with `--listen local` (the default).
- `localhost` and loopback IP addresses are always allowed.

## Usage

Use the API through a proxy that requires a login, at `https://flowpipe.example.com`:

```bash
export FLOWPIPE_ALLOWED_HOSTS=flowpipe.example.com
```

Allow a domain and all of its subdomains:

```bash
export FLOWPIPE_ALLOWED_HOSTS=.example.com
```
