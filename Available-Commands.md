## help
Will return a link to this page.

## list builds
Will return most recent 5 builds.

## run build {project name}
Will start a new project build. Project name can be found using `list envs` command.

## list envs
List all environments.

Will return something like the following.
```
wolfbeacon-core-api wolfbeaconCoreApi-qa-env | Functional ✓
wolfbeacon-core-api wolfbeaconCoreApi-env | Functional ✓
wolfbeacon-nginx-router-qa wolfbeaconNginxRouterQa-env | Functional ✓
wolfbeacon-hackalist-api wolfbeaconHackalist-qa-env | Functional ✓
wolfbeacon-hackalist-api wolfbeaconHackalist-env | Functional ✓
wolfbeacon-apidoc-gen wolfbeaconApidocGen-qa-env | Functional ✓
wolfbeacon-apidoc-gen wolfbeaconApidocGen-env | Functional ✓
```

The format is: `[project name] [env name] | [status]`

## rebuild env {project name} {env name}
Rebuild a environment.