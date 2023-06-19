## Exclude
Allow user or global scope directory to exclude particular project

Problem

1. how to identify a particular repo? the remote of the __same__ repo maybe different

Solution

1. Identify by the [SHA of first commit](http://stackoverflow.com/questions/5188914/how-to-show-first-commit-by-git-log)

## Support additional argument with community hook
Example `githooks.json` file

```json
{
    "pre-commit": {
        "github.com/git-hooks/contrib": [
            ["golint", "--verbose"],
            "whitespace",
            "bashlint"
        ]
    }
}

```

## Server side hook
Check [whether current directory is bare repo](http://stackoverflow.com/questions/1830701/how-do-i-check-if-a-repository-is-bare).