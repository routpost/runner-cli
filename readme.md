# routpost runner

On first start the runner registers itself against the gateway using a one-time registration key; the credentials it receives are saved to disk, and every start after that reuses
them.

## Running in Docker

### . register the runner (one time)

```sh
docker compose run --rm runner <registration-key>
```

Registration writes `<tenant>.<runner>.creds` and `.reg` files into
`./runner_data` on the host, then exits. 

### Start the runner

```sh
docker compose up -d
```

Credentials and the local database live in `./runner_data` on the host, so they
survive container removal. To re-register (e.g. with a new key), delete the
files in `./runner_data` and run the registration command again.

## Running outside Docker

For remote runners, set `GATEWAY_NATS_ADDR` to the gateway's `wss://` edge
endpoint. The gateway's edge proxy must terminate TLS and forward WebSocket
traffic to the NATS WebSocket listener.

For Docker Compose, export that variable or add it to Compose's `.env` file.

Build the binary from the repository root:

```sh
go build -o runner ./runner
```

Register (one time), with the gateway URL set:

```sh
./runner <registration-key>
```

This writes `runner_data/` under the current working directory and exits.
Start the runner from the same directory afterwards:

```sh
./runner
```

Note: when run outside Docker the data directory is `./runner_data` relative to
the working directory, so always start the runner from the same place it was
registered.
