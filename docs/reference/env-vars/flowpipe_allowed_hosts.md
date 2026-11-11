---
title: FLOWPIPE_ALLOWED_HOSTS
sidebar_label: FLOWPIPE_ALLOWED_HOSTS
---

# FLOWPIPE_ALLOWED_HOSTS
Sets the host names of `flowpipe server` besides `localhost`, as a comma-separated list. A name that starts with a dot, such as `.example.com`, also matches its subdomains. This value can only be set when the server is started. It is the same as the `--allowed-hosts` argument of [flowpipe server](/docs/reference/cli/server).

You do not need it to reach the server at `http://localhost:7103`. Set it when you reach the server by another name, for example through a reverse proxy.

- It applies with `--listen local` (the default).
- `localhost` and loopback IP addresses are always allowed.
- The server rejects control API requests from web pages on other sites.

## Usage

Serve Flowpipe through a proxy at `https://flowpipe.example.com`:

```bash
export FLOWPIPE_ALLOWED_HOSTS=flowpipe.example.com
```

Allow a domain and all of its subdomains:

```bash
export FLOWPIPE_ALLOWED_HOSTS=.example.com
```
