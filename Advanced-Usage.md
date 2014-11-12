## Directory based hook

Commonly hook is an executable file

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

