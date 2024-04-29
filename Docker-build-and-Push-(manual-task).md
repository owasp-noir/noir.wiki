Login

```bash
echo "TOKEN" | docker login ghcr.io -u hahwul --password-stdin
```

Build and Push

```bash
docker buildx build --platform linux/amd64,linux/arm64 -t ghcr.io/noir-cr/noir:v0.15.0 --push .
```