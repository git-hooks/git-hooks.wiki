git-hooks is currently at the stage of managing client-side hooks. It will support server-side hooks future.

git-hooks is a fork of [icefox/git-hooks][]. The article “[Managing Project, User, and Global git hooks][]” explains much of the purpose of using git-hooks. 

Below, I will explain git-hooks as well as the new features in this fork.


[icefox/git-hooks]: https://github.com/icefox/git-hooks
[Managing Project, User, and Global git hooks]: http://benjamin-meyer.blogspot.jp/2010/06/managing-project-user-and-global-git.html


## Terminology

* __git-hooks:__ The tool created by this repo
* __trigger:__ Hook type (such as `pre-commit` and `commit-msg`)
* __hook:__ Specific hook
* __community hook:__ a commonly used hook. Also referred to as `contrib` hooks in the source code.

## Usage

Run `git hooks install` to tell a git repo to use git-hooks.

Stop using git-hooks by `git hooks uninstall`.

List all scope of hooks by execute `git hooks` directly. See below for what scope is.


## Scope
git-hooks try to reduce hooks copy and symbolic link by properly manage them.

Take `pre-commit` hook as an example. When git triggers `pre-commit`, git-hooks routes the execution to `githooks` directory under the repo directory, `~/.githooks` directory under home directory, and directory configured by `git config --set --system hooks.global`.

These three directories are called `project` scope, `user` scope, and `global` scope.

`project` scope hooks reside under repo directory. Here’s an example layout:

```
some-project
└── githooks
    ├── commit-msg
    │   └── check
    │   └── check2
    └── pre-commit
        └── check
        └── check2
```

When triggers pre-commit, all hooks under `githooks/pre-commit` will be executed.

By `project` scope, we can add project related hooks into version control and separate them into multi files.

`user` scope hooks reside under home directory with the name of `.githooks`, the same directory structure as `project` scope hooks. It allow you to setup personal hooks for all your projects.

```
home
└── someuser
    └── .githooks
        ├── commit-msg
        │   └── check
        │   └── check2
        └── pre-commit
            └── check
            └── check2
```

`global` scope hooks is configured via `hooks.global` entry in git system wide configuration file. When configured, it is possible for multi user in the same machine share the same hooks.

```
usr
└── local
    └── share
        └── githooks
            ├── commit-msg
            │   └── check
            │   └── check2
            └── pre-commit
                └── check
                └── check2
```

And in git system configuration file (maybe /etc/gitconfig or /usr/local/etc/gitconfig, use `git config --system --set hooks.global` to setup)

```
[hooks]
	global = /usr/local/share/githooks
```

Wait a minute, what if I want to have a hook for a particular project and particular user. It can't be added in version control and can't be added into `user` scope directory. The solution is `semi` scope.

`semi` scope actually reside inside `project` scope,

```
some-project
└── githooks
    ├── .gitignore
    ├── _pre-commit
    │   └── check
    │   └── check2
    ├── commit-msg
    │   └── check
    │   └── check2
    └── pre-commit
        └── check
        └── check2
```

Actually when git triggers pre-commit, all hooks under `githooks/pre-commit` **and** `git-hooks/_pre-commit` will be executed.

In order to setup hook as user related, `.gitignore` should be written as

    _*

## Community hook
git-hooks differ from [icefox/git-hooks](https://github.com/icefox/git-hooks) by enabling community hooks.

Take pre-commit and `project` scope hooks as an example, when git triggers pre-commit, besides from scanning `githooks`, git-hooks also read `githooks.json`, example `githooks.json` is

```javascript
{
    "pre-commit": {
        "github.com/git-hooks/contrib": [
            "bashlint",
            "jshint"
        ]
    }
}
```

Hooks under `"pre-commit"` field will be executed, it is organized as git repo, the repo will be clone into `~/.githooks-contrib` directory under your home directory if it's not yet exists.

See [Community hooks](https://github.com/git-hooks/git-hooks/wiki/Community-hooks) for more info.

![xmind](assets/xmind.png)