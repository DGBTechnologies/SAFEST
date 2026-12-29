# DFT Service UI

## Pull
```
docker pull --platform linux/amd64 node:lts-buster-slim
```

## Build
```
docker build --platform linux/amd64 -t dgbtechnologies/dft-service-ui:offline . --no-cache

```

## Push
```
docker push dgbtechnologies/dft-service-ui:offline
```