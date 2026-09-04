# Server-side setup needed before RUN_A_NODE.md works

These three things can only be done on the production server itself —
I don't have access to it, only to this GitHub repo. Do these once,
then anyone can follow `RUN_A_NODE.md`.

## 1. Publish the Docker image so others don't rebuild the legacy toolchain

Building `pts_client` from a 2014-era C++ codebase (Boost 1.54, OpenSSL
1.0.1) is fragile and slow for outsiders. Push the already-working
`pts-genesis-ubuntu1404` image to a public registry instead:

```bash
docker tag pts-genesis-ubuntu1404 ghcr.io/artablok/pts-genesis-ubuntu1404:latest
echo "$GITHUB_PAT" | docker login ghcr.io -u artablok --password-stdin
docker push ghcr.io/artablok/pts-genesis-ubuntu1404:latest
```

Then update `docs/RUN_A_NODE.md` to `docker pull` this instead of
`docker build`.

## 2. Expose the P2P port so external nodes can actually connect

Right now node1/node2 only publish RPC ports to `127.0.0.1` — the P2P
ports (39011/39012) aren't reachable from outside the server at all.
Pick one node to act as the public seed and add a port mapping:

```bash
# on next recreation of e.g. pts-production-node2:
docker run -d \
  ... \
  -p 39012:39012 \
  ...
```

Also open the port in whatever firewall/security-group the VPS provider
uses (ufw, cloud firewall, etc.) — check with:

```bash
ufw status
# or check your cloud provider's firewall rules for port 39012/tcp
```

## 3. Add the actual production genesis file to the repo

`evidence/genesis.json` in this repo doesn't match the production
genesis hash. Copy the real one over and record its checksum so external
nodes can verify it before trusting it:

```bash
cp /opt/pts-production/genesis/production-genesis-v1.json \
   /path/to/pts-historical-restoration/genesis/production-genesis-v1.json

sha256sum genesis/production-genesis-v1.json >> evidence/CHECKSUMS.txt
git add genesis/production-genesis-v1.json evidence/CHECKSUMS.txt
git commit -m "Add production genesis file for external node operators"
git push
```

## 4. Fill in the real endpoint

Once step 2 is done, fill in `docs/NETWORK_ENDPOINTS.md` with the real
`your-server-ip:39012` (or a domain if you set one up), so
`RUN_A_NODE.md` isn't a placeholder.

---

Once these four are done, `RUN_A_NODE.md` is a real, working path for
anyone to independently join and verify the network — not just
documentation.
