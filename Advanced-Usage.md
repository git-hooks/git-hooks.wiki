## Directory based hook

Normally hook is an executable file

```
githooks
├── _pre-commit
│   ├── test
│   └── whitespace
└── pre-commit
    └── whitespace
```

It's also possible to group hook with support libraries with directory,

```
githooks
├── _pre-commit
│   ├── test
│   └── whitespace
└── pre-commit
    ├── bash_syntax
    |   └── library
    │   └── pre-commit.js
    └── whitespace

```

git-hooks will scan for executable file name with trigger name,
in the above example, `pre-commit.js`

## Excludes
git-hooks allow `user` and `global` scope exclude particular user or project.

For example, exclude a particular project `git-hooks` from using `pre-commit` hook `is_late` in `user` scope, because I work afterwork to support `git-hooks`,

Put `excludes.json` file in `~/.githooks`,

```
.githooks
├── excludes.json
└── pre-commit
    ├── is_late
    └── test
```

And here is the `excludes.json`

```json
{
    "553ec650fd4f90003774e2ff00b10bc9aa9ec802": {
        "pre-commit": ["is_late"]
    }
}
```

To identify a repo, git-hooks use the first SHA of the repo, you can get it by execute `git hooks id`.

To exclude all `pre-commit` hooks,

```json
{
    "553ec650fd4f90003774e2ff00b10bc9aa9ec802": {
        "pre-commit": "*"
    }
}
```

To exclude all `user` scope hooks,

```json
{
    "553ec650fd4f90003774e2ff00b10bc9aa9ec802": "*"
}
```

The same format for `global` scope exclude,

```json
{
    "cattail": {
        "553ec650fd4f90003774e2ff00b10bc9aa9ec802": {
            "pre-commit": ["test"]
        }
    }
}
```

```json
{
    "cattail": {
        "553ec650fd4f90003774e2ff00b10bc9aa9ec802": {
            "pre-commit": "*"
        }
    }
}
```

```json
{
    "cattail": {
        "553ec650fd4f90003774e2ff00b10bc9aa9ec802": "*"
    }
}
```

```json
{
    "cattail": "*"
}
```

```json
{
    "*": {
        "553ec650fd4f90003774e2ff00b10bc9aa9ec802": {
            "pre-commit": ["test"]
        }
    }
}
```