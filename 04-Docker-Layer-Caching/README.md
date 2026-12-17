# 04 - Docker layer caching and build optimisation
Docker builds images in layers, and each instruction (RUN, COPY, ENV, etc.) becomes a separate layer.

When you re-run:
```
docker build -t retail-ui:9.0.0 .
```

Docker skips redundant steps by reusing cached layers. You can see it in logs as the image has been built:
```
=> CACHED [build-env 2/9] RUN dnf install ...
=> CACHED [build-env 3/9] COPY .mvn .mvn
=> CACHED [build-env 8/9] RUN ./mvnw package ...
=> CACHED [stage-1 7/7] COPY --from=build-env /app.jar .
```

## Why caching matters?

| Benefit                 | Description                                     |
| ----------------------- | ----------------------------------------------- |
| Faster builds         | Only changed layers are rebuilt                 |
| Quicker dev feedback | Recompile only what changes (e.g., source code) |
| Smaller image pushes | Only new layers are pushed to the registry      |
| Clean structure       | Enforces logical, cacheable Dockerfile layout   |

## The `--no-cache` option
If you want to build the image from scratch without reusing the cached layers then you can specify the `--no-cache` option in the docker build command.
```
docker build --no-cache -t retail-ui:10.0.0 .
```

## Removal of Docker build cache
🔥🔥🔥 Be Careful: These commands will **remove unused containers/images**, so only run them when you're sure it's safe.

The following command will clear all cached layers, including those from old builds or untagged images. It prompts for confirmation.
```
docker builder prune
```

Add -f to skip prompt.
```
docker builder prune -f
```

To clean everything unused including stopped containers, volumes, networks, cache and images.
```
docker system prune
```

To clean everything unused including the volumes.
```
docker system prune --volumes
```

Add -f for no prompts.
```
# List Images
docker images

# Full Clean-Up (DISASTER OPTION)
docker system prune -a --volumes -f

# List Images
docker images
```