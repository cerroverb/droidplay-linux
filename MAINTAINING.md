This fork keeps a Linux arm64 build of enjoyerofslop/droidplay-core on the branch linux-arm64. Upstream considers Linux out of scope (enjoyerofslop/droidplay-core#503), so it stays a fork. Its main follows upstream's main unchanged.

The job .github/workflows/upstream-sync.yml ("upstream sync" in the Actions tab) runs every hour. When upstream's main has commits linux-arm64 lacks, it merges them, runs linux.yml (build, unit tests and a self test on an arm64 runner) on the merge, and only then moves linux-arm64 to it. A merge that fails its tests leaves linux-arm64 where it was.

Secrets it needs.

- SYNC_DEPLOY_KEY, a deploy key with write access to this repository. Pushes use it because the job's own token may not push upstream's changes to .github/workflows.

Merging a conflict by hand. When the job fails with "Merge conflict", clone this repository, check out the release branch named above, run `git fetch https://github.com/enjoyerofslop/droidplay-core.git main`, then `git merge FETCH_HEAD` after fetching upstream's main. Resolve the files git lists, keeping both upstream's changes and this fork's platform changes, commit, push the branch, and start the workflow again from the Actions tab (Run workflow). The job sees the tag is already merged and goes on to test and move linux-arm64.

The optional secret CLAUDE_CODE_OAUTH_TOKEN lets the job try that merge,, and one repair of a failed test, automatically with Claude Code. It is not needed. Without it the run simply fails on a conflict and waits for the merge by hand described above. This repository has no such secret at present.

Switching the job off. `gh workflow disable upstream-sync.yml -R cerroverb/droidplay-linux` stops it, and `gh workflow enable` starts it again. Delete the secrets with `gh secret delete NAME -R cerroverb/droidplay-linux` if the job is retired for good.

Maintainers wanted. If you would like to take this fork over, open an issue here.
