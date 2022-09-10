You can use custom configuration for SNPM.

## Edit global config
To edit the global config you can do it with commands.
```bash
snpm set registry https://snpm-edge.snpm.workers.dev/package/
```
```bash
snpm set cache /home/user/.custom-cache
```

## Custom workspace config
You can create a config file inside your project.

`.snpmrc`
```json
{
  "registry": "https://registry.npmjs.org/",
  "cache": "/home/user/.snpm-cache"
}
```