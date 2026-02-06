# atk-test-plugin

Test fixture repo for [ATK](https://github.com/Svtoo/atk) git source support.

Provides a lightweight `.atk/` plugin ("Echo Tool") that uses only shell echo commands — no Docker, no real resources. Used to test `atk add github.com/Svtoo/atk-test-plugin` and the git clone → `.atk/` discovery → plugin install flow.

## Structure

```
.atk/
├── plugin.yaml   # Plugin manifest (service: script)
├── install.sh    # echo-based install
├── start.sh      # echo-based start
├── stop.sh       # echo-based stop
└── status.sh     # always returns exit 0
```

## Links

- [ATK](https://github.com/Svtoo/atk) — the CLI tool this plugin is designed for
- [ATK Registry](https://github.com/Svtoo/atk-registry) — the official plugin registry

