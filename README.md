# Overseer Plugin Registry

This is the registry of plugins available for Overseer.

## Submitting Your Plugin

To submit your plugin for review:

- Clone this repository.
- Create a new branch.
- Add information about your plugin to the end of the [Plugins JSON File](./plugins.json).
- Create a pull request for your change.

Your plugin will be reviewed for safety and stability. If accepted, your PR will be merged.

```json
[
    ...
    {
        ...
    },
    {
        "id": "The plugin id, exactly as it appears in the plugin's plugin.json",
        "name": "Plugin's Name",
        "author": "Plugin's authors name",
        "description": "A description of the plugins functionality",
        "license": "The license of the plugin",
        "githubRepository": "The github repository url",
        "contract": "The plugin contract major version the plugin targets"
    }
]
```

Overseer installs the latest GitHub release of `githubRepository`. That release must have exactly one `.zip` asset with `plugin.json` at its root, and the manifest's `id` must match the registry `id` or the install is refused. Overseer verifies the download against the SHA-256 digest GitHub records for the release asset, so no separate checksum file is needed.

## Plugin Development

Plugins can be developed using the Overseer Plugin SDK available in the [overseer.integration](https://github.com/OverseerApp/overseer.integration) repository
