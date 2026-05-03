# nest-server-template

### Install and run

```bash
npm install
npm run build
node dist/main.js --host 127.0.0.1 --port 9567
```

For local development without a prior build:

```bash
npm install
npm run dev
```

### Configuration

- `DATA_DIR` can point at a custom CID 4 data directory.
- `NEST_HOST` and `NEST_PORT` override the bind address and port.
- `NESTJS_HOST` and `NESTJS_PORT` are also accepted.
- `SERVER_HOST`, `SERVER_PORT`, and `PORT` are used as generic fallbacks.
- `TLS_CERT_FILE`, `TLS_KEY_FILE`, and optional `TLS_KEY_PASSWORD` can be set explicitly.
- If explicit TLS env vars are not provided, the backend falls back to `data/out/crypto/cid4_crypto.summary.json` and its PEM paths.

## API
```bash
curl -k https://127.0.0.1:9567/api/health
curl -k "https://127.0.0.1:9567/api/health?mode=error"
curl -k https://127.0.0.1:9567/api/cid4/conformer/1
curl -k https://127.0.0.1:9567/api/cid4/structure/2d
curl -k https://127.0.0.1:9567/api/cid4/compound
curl -k https://127.0.0.1:9567/api/algorithms/pathway
```
