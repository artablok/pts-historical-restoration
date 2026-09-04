# Run a node — join the restored PTS network

This lets you sync a full copy of the restored PTS chain and verify it
yourself. **No delegate keys required** — this is a read-only participant
node. You'll be independently downloading and validating every block,
not trusting our word for it.

## What this does

- Downloads and builds the same historical `pts_client` binary used by
  the network
- Syncs the full chain from genesis by connecting to a known peer
- Lets you run any read query yourself (`blockchain_get_info`,
  `blockchain_get_balance`, etc.) against **your own copy** of the chain,
  not ours

## Requirements

- Docker
- ~2GB disk space
- A few minutes for initial sync

## Quick start

```bash
git clone https://github.com/artablok/pts-historical-restoration.git
cd pts-historical-restoration

docker build -t pts-node-join -f docker/Dockerfile.join .

docker run -d \
  --name pts-my-node \
  --restart unless-stopped \
  -v pts-my-node-data:/pts-data \
  -p 127.0.0.1:19990:19990 \
  pts-node-join \
  /pts-build/programs/client/pts_client \
    --data-dir /pts-data \
    --genesis-config /pts-genesis/production-genesis-v1.json \
    --disable-default-peers \
    --connect-to PTS_NETWORK_HOST:PTS_NETWORK_P2P_PORT \
    --accept-incoming-connections=0 \
    --server \
    --rpcuser localuser \
    --rpcpassword "$(openssl rand -hex 16)" \
    --rpcport 19990
```

Replace `PTS_NETWORK_HOST:PTS_NETWORK_P2P_PORT` with the current public
seed endpoint — see [`NETWORK_ENDPOINTS.md`](./NETWORK_ENDPOINTS.md) for
the current address (kept separate so it can be updated without editing
this guide).

## Verify you're actually syncing independently

```bash
docker logs -f pts-my-node
```

You should see `Successfully pushed block N` messages advancing. Once
synced, check the head block matches the public explorer
(explorer.ptscrypto.com) **using your own node**, not by trusting us:

```bash
docker exec pts-my-node curl -s -u localuser:YOUR_PASSWORD \
  -d '{"method":"blockchain_get_block_count","params":[],"id":1}' \
  http://127.0.0.1:19990/rpc
```

## Why run a node

- You get independent verification that the restored genesis and chain
  state match what's claimed — no need to trust the explorer or us
- More independent nodes means less centralization risk for the network
- If you want to go further and help produce blocks (delegate role,
  requires a delegate key we can discuss allocating), open an issue —
  see the main [README](../README.md#roadmap-toward-decentralization)
