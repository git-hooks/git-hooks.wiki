When you invoke `git hooks install`, it replace all the hooks under .git/hooks with

    #!/usr/bin/env bash
    git-hooks run "$0" "$@"

Hook execution will be routed with `git-hooks`