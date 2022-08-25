Deploying
```shell
docker buildx build --platform linux/amd64,linux/arm64/v8 --tag agoric/pingpub:20220825 --file Dockerfile --push .
```