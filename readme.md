# routpost runner

On first start the runner registers itself against the gateway using a one-time registration key; the credentials it receives are saved to disk, and every start after that reuses
them.

## Required environment variables

| Variable | Description |
|---|---|
| `GATEWAY_NATS_ADDR` | Gateway NATS address (always required) |
| `GATEWAY_TOKEN_URL` | Gateway token endpoint (only required during registration) |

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

Build the binary from the repository root:

```sh
go build -o runner ./runner
```

Register (one time), with the gateway URL set:

```sh
GATEWAY_NATS_ADDR=http://localhost:8030 \
GATEWAY_TOKEN_URL=http://localhost:7423 \
./runner <registration-key>
```

This writes `runner_data/` under the current working directory and exits.
Start the runner from the same directory afterwards:

```sh
GATEWAY_NATS_ADDR=http://localhost:8030 ./runner
```

Note: when run outside Docker the data directory is `./runner_data` relative to
the working directory, so always start the runner from the same place it was
registered.
